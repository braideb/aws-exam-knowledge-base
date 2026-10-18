---
title: Lambda — Modelos de invocación
category: concept
tags: [lambda, invocation, async, sync, event-source-mapping, dlq, destinations, sqs, kinesis]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.10 Lambda Resource Policies.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md"]
updated: 2026-10-18
---

# Lambda — Modelos de invocación

> ⚠️ **Material DVA agregado a las notas, no transcripción de la clase.** Es de lo más preguntado del examen, pero no hay clippings de Lambda en `raw/doc oficial/`: conviene verificar números (reintentos, 6 h) con doc oficial.

## Definición

Hay **tres formas** de que algo invoque una función [[Lambda]], y cada una maneja **errores, reintentos y permisos** distinto. Identificar el modelo es el primer paso para responder casi cualquier pregunta de errores en Lambda.

## Cómo aplica en AWS

| Modelo | Quién lo usa | Errores y reintentos | Permiso para invocar |
|---|---|---|---|
| **Síncrono** (`RequestResponse`) | CLI/SDK (default), API Gateway, ALB, Cognito, Function URLs | El error **vuelve al que invocó**; reintentar es cosa del **cliente** | Identity policy del caller o resource policy |
| **Asíncrono** (`Event`) | S3, SNS, EventBridge, CloudWatch Logs, [[CodeCommit]], SES | Lambda **encola** y reintenta **2 veces más** (3 intentos), con espera creciente; configurable: reintentos 0–2 y edad máxima hasta **6 h** | **Resource policy** con el servicio como principal |
| **Event source mapping** (polling) | SQS, Kinesis Data Streams, DynamoDB Streams, Amazon MQ, MSK | Lambda **lee en lotes**; el comportamiento ante errores depende del origen | **Execution role** (leer del origen) |

```bash
# Invocación asíncrona desde la CLI
aws lambda invoke --function-name bestanimal \
  --invocation-type Event \
  --cli-binary-format raw-in-base64-out \
  --payload '{"animal": "cat"}' response.json
```

### Qué pasa con un evento asíncrono que agotó los reintentos

| Mecanismo | Destinos | Qué captura |
|---|---|---|
| **[[dead-letter-queue\|DLQ]]** | SQS o SNS | Solo **fallas** |
| **Lambda Destinations** | SQS, SNS, otra Lambda, EventBridge | **On-success y on-failure**, con más contexto del error → **la opción moderna** |

### Event source mappings en detalle

- **Permisos:** los da el **[[execution-role|execution role]]** (`sqs:ReceiveMessage`, `sqs:DeleteMessage`, `kinesis:GetRecords`…), **no** una resource policy. Es una trampa clásica.
- **SQS:**
  - Si la función termina bien, Lambda **borra** el lote; si falla, los mensajes vuelven a la cola al vencer el **visibility timeout**, que conviene poner en **≥ 6× el timeout de la función**.
  - La DLQ se configura **en la cola**, no en Lambda.
  - **`ReportBatchItemFailures`** (partial batch response): solo se reintentan los mensajes que fallaron.
  - FIFO respeta el orden por message group.
- **Kinesis / DynamoDB Streams:**
  - Orden por shard: **un lote con error bloquea el shard** hasta que pase o los registros expiren.
  - Para destrabarlo: **bisect batch on error**, maximum retry attempts, maximum record age y on-failure destination.
  - **Parallelization factor** (hasta 10): varios lotes por shard en paralelo.
- **Ajustes comunes:** batch size, batch window y filtros de eventos (descartar antes de invocar).

### Idempotencia

Async y polling pueden entregar **más de una vez** → el código tiene que ser **[[idempotency|idempotente]]** (ej. deduplicar por el ID del evento).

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

> 📖 Lectura profunda: [[14.01 Lambda Function Handler]] (sección *Modelos de invocación*) · [[14.11 Extra para el DVA]]

## Ver también

[[Lambda]] · [[lambda-concurrency]] · [[dead-letter-queue]] · [[idempotency]] · [[execution-role-vs-resource-policy]]
