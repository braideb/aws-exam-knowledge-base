---
title: Lambda — Modelos de invocación
category: concept
tags: [lambda, invocation, async, sync, event-source-mapping, dlq, destinations, sqs, kinesis]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.10 Lambda Resource Policies.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.13 DynamoDB Streams y Triggers.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.06 Lambda — Invocación sincrónica y asincrónica.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.19 SQS Dead-Letter Queues.md"]
updated: 2026-11-16
---

# Lambda — Modelos de invocación

> ⚠️ **Sin contraste con doc oficial.** Los tres modelos, la idempotencia y los permisos del event source mapping **ahora salen también de la clase** (Lambda in-depth, parte 3: [[19.06 Lambda — Invocación sincrónica y asincrónica|19.06]] y [[19.07 Lambda — Event source mappings|19.07]]). Los números finos (batch sizes, escalado de SQS, `ParallelizationFactor`, 6 h) son **agregados DVA**. No hay clippings de Lambda en `raw/doc oficial/`.

## Definición

Hay **tres formas** de que algo invoque una función [[Lambda]], y cada una maneja **errores, reintentos y permisos** distinto. Identificar el modelo es el primer paso para responder casi cualquier pregunta de errores en Lambda.

## Cómo aplica en AWS

| Modelo | Quién lo usa | Errores y reintentos | Permiso para invocar |
|---|---|---|---|
| **Síncrono** (`RequestResponse`) | CLI/SDK (default), [[APIGateway\|API Gateway]], ALB, [[Cognito]], Function URLs | El error **vuelve al que invocó**; reintentar es cosa del **cliente** | Identity policy del caller o resource policy |
| **Asíncrono** (`Event`) | S3, [[SNS]], EventBridge, CloudWatch Logs, [[CodeCommit]], SES | Lambda **encola** y reintenta **2 veces más** (3 intentos), con espera creciente; configurable: reintentos 0–2 y edad máxima hasta **6 h** | **Resource policy** con el servicio como principal |
| **[[event-source-mapping\|Event source mapping]]** (polling) | SQS, Kinesis Data Streams, [[DynamoDB]] Streams ([[dynamodb-streams]]), Amazon MQ, MSK | Lambda **lee en lotes**; el comportamiento ante errores depende del origen | **Execution role** (leer del origen) |

```bash
# Invocación asíncrona desde la CLI
aws lambda invoke --function-name bestanimal \
  --invocation-type Event \
  --cli-binary-format raw-in-base64-out \
  --payload '{"animal": "cat"}' response.json
```

- `--invocation-type`: **`RequestResponse`** (síncrona, devuelve **200**), **`Event`** (asíncrona, **202**) y **`DryRun`** (solo valida parámetros y permisos, **204**).
- La síncrona **se usa cuando una persona espera** (directo o vía API Gateway). La asíncrona, cuando **un servicio de AWS invoca en tu nombre** y se olvida del evento (S3 "no está esperando nada").

### Configuración asíncrona (`put-function-event-invoke-config`)

- **`MaximumRetryAttempts`**: 0–2 (default **2**). **`MaximumEventAgeInSeconds`**: 60 s – 6 h (default **6 h**); vencido, el evento se descarta o va al destino de fallo.
- Sin concurrencia (throttling), Lambda **reintenta solo** hasta esa edad máxima.

### Qué pasa con un evento asíncrono que agotó los reintentos

| | **[[dead-letter-queue\|DLQ]]** | **Lambda Destinations** |
|---|---|---|
| **Casos** | Solo **fallas** | **On-success y on-failure** |
| **Destinos** | SQS o SNS | SQS, SNS, otra Lambda, EventBridge; **S3 solo on-failure** |
| **Qué recibe** | Solo el evento original | El **registro completo**: evento, respuesta o error y contexto |
| **Recomendación** | Opción vieja (si configurás las dos, las dos reciben el fallo) | **La opción moderna** |

> ⚠️ Aunque el payload asíncrono ahora puede ser de **1 MB**, un destino **SNS** sigue limitado a **256 KB**.

### Event source mappings en detalle

Un componente oculto **sondea** la cola o el stream (que no generan eventos), arma **lotes** según el batch size e invoca la función **de forma síncrona** con cada lote. Cuidado con el tamaño del lote: tiene que entrar en los **15 minutos**. Fuentes: SQS, Kinesis Data Streams, DynamoDB Streams, MSK y Kafka, Amazon MQ, DocumentDB.

- **Permisos:** los da el **[[execution-role|execution role]]** (`sqs:ReceiveMessage`, `sqs:DeleteMessage`, `kinesis:GetRecords`…), **no** una resource policy: aunque la función "no lea" de Kinesis, el mapping lee **con su rol**. Es una trampa clásica. Para SQS, la managed policy `AWSLambdaSQSQueueExecutionRole` (más `kms:Decrypt` si la cola está cifrada).
- **SQS** ([[SQS]]):
  - Si la función termina bien, Lambda **borra** el lote; si falla, los mensajes vuelven a la cola al vencer el **[[visibility-timeout|visibility timeout]]**, que tiene que ser **≥ 6× el timeout de la función** (más el batching window). Si el timeout de la función supera al de la cola, Lambda rechaza el mapping.
  - **Batch:** hasta **10.000** en Standard (más de 10 exige `MaximumBatchingWindowInSeconds` ≥ 1) y hasta **10** en FIFO.
  - La DLQ se configura **en la cola** (redrive policy), con **`maxReceiveCount` ≥ 5**, para que un throttling momentáneo no mande mensajes buenos a la DLQ.
  - **`ReportBatchItemFailures`** (partial batch response): la función devuelve `batchItemFailures` con los IDs fallidos y solo esos vuelven a la cola.
  - **Escalado:** arranca con 5 lotes concurrentes, suma hasta 300 invocaciones por minuto y llega a **1.250**. **`ScalingConfig.MaximumConcurrency`** (2–1.000) limita cuánto puede generar esa cola (para proteger una base).
  - FIFO respeta el orden por `MessageGroupId`; un mensaje fallido **bloquea su grupo**.
- **Kinesis / DynamoDB Streams** ([[Kinesis]], [[dynamodb-streams]]):
  - Orden por [[shard]]: **un lote con error bloquea el shard** hasta que pase o los registros expiren ([[poison-pill]]).
  - Para destrabarlo: **`BisectBatchOnFunctionError`**, `MaximumRetryAttempts`, `MaximumRecordAgeInSeconds` y un destino **`OnFailure`** (SQS, SNS, S3 o Kafka), que recibe **solo metadatos** (shard y rango de sequence numbers), no los datos.
  - **Starting position:** `LATEST`, `TRIM_HORIZON` o `AT_TIMESTAMP`. Batch de 100 por defecto (hasta 10.000), batching window de hasta 300 s.
  - **`ParallelizationFactor`** (1–10): varios lotes por shard en paralelo, manteniendo el orden por partition key.
  - `ReportBatchItemFailures` también funciona: se devuelve el sequence number del primer fallido y Lambda hace checkpoint antes. `TumblingWindowInSeconds` (hasta 900) permite agregaciones con estado por ventana.
- **Event filtering:** `FilterCriteria` (sintaxis de patrones de EventBridge) descarta registros **antes** de invocar → no se pagan.

```bash
aws lambda create-event-source-mapping --function-name f \
  --event-source-arn arn:aws:sqs:us-east-1:111122223333:cola \
  --batch-size 10 --function-response-types ReportBatchItemFailures
```

### Idempotencia

Async y polling pueden entregar **más de una vez** ([[at-least-once-delivery]]) → el código tiene que ser **[[idempotency|idempotente]]** (ej. deduplicar por el ID del evento). El ejemplo de la clase: **fijar** el saldo en 20 es idempotente; **sumar** 10 no lo es, porque un reintento después de sumar deja 30. La función tiene que "hacer que algo sea cierto", no sumar ni restar. Sin escribirlo a mano: la utilidad de idempotencia de **Powertools for AWS Lambda** (guarda en DynamoDB qué eventos ya se procesaron).

## Patrones comunes

```
¿Quién invoca?
 ├─ un cliente esperando respuesta (API GW, ALB, SDK) ── síncrono ── reintenta el cliente
 ├─ un servicio que "avisa" (S3, SNS, EventBridge) ───── asíncrono ── 2 reintentos + DLQ/Destinations
 └─ una cola o stream (SQS, Kinesis, DynamoDB Streams) ─ polling ──── execution role + batch
```

## Preguntas de examen frecuentes

- *"Capturar los eventos asíncronos que fallaron"* → **Destinations on-failure** (o DLQ).
- *"Saber también cuándo salió bien, sin código extra"* → **Destinations on-success**.
- *"Mensajes de SQS que se procesan dos veces"* → visibility timeout demasiado corto (≥ 6× el timeout) y código idempotente.
- *"Un mensaje roto hace reintentar todo el lote"* → **ReportBatchItemFailures**.
- *"Un lote fallido traba Kinesis"* → **bisect batch on error**, max retry attempts, on-failure destination.
- *"La función no puede leer de la cola SQS"* → permisos en el **execution role**, no en la resource policy.
- *"S3 no puede invocar la función"* → falta la **resource policy** ([[execution-role-vs-resource-policy]]).
- *"Invocar sin esperar la respuesta desde la CLI"* → `--invocation-type Event`.
- *"Una Lambda que procesa SQS satura la base"* → **`MaximumConcurrency`** en el mapping (o reserved concurrency) + RDS Proxy.
- *"Mensajes buenos terminan en la DLQ cuando hay picos"* → `maxReceiveCount` demasiado bajo: **≥ 5**.
- *"`IteratorAge` crece"* → más `ParallelizationFactor`, batch o memoria; más shards; sacar los registros envenenados.
- *"Que la función no se invoque con registros que no interesan"* → **`FilterCriteria`** en el mapping.

> 📖 Lectura profunda: [[19.06 Lambda — Invocación sincrónica y asincrónica]] · [[19.07 Lambda — Event source mappings]] · [[14.01 Lambda Function Handler]] (sección *Modelos de invocación*) · [[14.11 Extra para el DVA]]

## Ver también

[[Lambda]] · [[lambda-concurrency]] · [[dead-letter-queue]] · [[idempotency]] · [[execution-role-vs-resource-policy]] · [[SQS]] · [[Kinesis]] · [[poison-pill]]
