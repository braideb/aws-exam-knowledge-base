---
title: Amazon SQS
category: service
tags: [sqs, mensajeria, colas, desacoplamiento, visibility-timeout, fifo, dlq, long-polling, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.13 SQS — Arquitectura y visibility timeout.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.14 SQS — Colas para desacoplar y escalar.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.15 SQS — Standard vs FIFO, polling y seguridad.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.16 Comparativa - SQS Standard vs FIFO.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.17 SQS Extended Client Library.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.18 SQS Delay Queues.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.19 SQS Dead-Letter Queues.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# Amazon SQS (Simple Queue Service)

> **Hub.** El mapa del servicio. Tienen página propia:
> - [[sqs-standard-vs-fifo]]: orden, duplicados, throughput, `MessageGroupId` y deduplicación.
> - [[sqs-vs-kinesis]]: cola vs stream, y la tabla SQS / SNS / EventBridge / [[Kinesis]].
> - [[lambda-invocation-models]]: cómo Lambda consume una cola (event source mapping).

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 19) y de sus **agregados DVA**. No hay clippings de SQS. Datos recientes que conviene cruzar: mensaje máximo de **1 MiB** (ago. 2025; el clásico es 256 KB), 120.000 in-flight en FIFO (nov. 2024), SSE-SQS por defecto en colas nuevas.

## ¿Qué es?

**Colas de mensajes administradas.** Un componente **manda** mensajes a la cola y otro los **recibe** cuando puede: ninguno conoce al otro, así que quedan **desacoplados** ([[loose-coupling]]) y la comunicación pasa a ser **asíncrona**. Es un **servicio público**, altamente disponible **dentro de una región** (replica entre AZs solo). El consumidor **sondea** la cola (*pull*), a diferencia de [[SNS]], que empuja (*push*).

## Casos de uso

- **Desacoplar** tiers de una aplicación (web → cola → workers) → [[event-driven-architecture]].
- **Worker pools** que escalan con la **longitud de la cola**, hasta cero: un ASG escala sobre la cantidad de mensajes visibles, o Lambda consume con un [[event-source-mapping|event source mapping]].
- **Absorber picos** (buffer) delante de una base o una API lenta.
- **Patrón asíncrono** para lo que no entra en los 29 s de [[APIGateway|API Gateway]].
- Recibir el **[[fanout]]** de un topic de SNS (una cola por consumidor).

## Características clave

### Cómo funciona una cola: polling y visibility timeout

1. El productor hace `SendMessage`. El mensaje puede pesar hasta **256 KB** (hoy **1 MiB**); lo pesado va a [[S3]] y en el mensaje viaja el link.
2. El consumidor hace `ReceiveMessage`. El mensaje **no se borra**: queda **oculto** durante el **[[visibility-timeout|visibility timeout]]** (30 s por defecto, de 0 a 12 h).
3. Si lo procesa bien, el consumidor lo borra **explícitamente** con `DeleteMessage`, usando el **`ReceiptHandle`** (no el `MessageId`).
4. Si no lo borra (falló o se cayó), al vencer el timeout el mensaje **reaparece** y otro consumidor lo puede tomar. Así se obtiene **tolerancia a fallos sin código**.

> **Para el examen:** el visibility timeout es lo más preguntado de SQS. "Mensajes procesados dos veces" → el timeout es **más corto** que el procesamiento: subirlo, o extenderlo en vuelo con **`ChangeMessageVisibility`**, y hacer el consumidor [[idempotency|idempotente]].

| API | Para qué |
|---|---|
| `SendMessage` / `SendMessageBatch` | 1 o hasta **10** mensajes (`DelaySeconds`, `MessageAttributes` opcionales) |
| `ReceiveMessage` | De 1 a **10** mensajes (`MaxNumberOfMessages`, default 1); `WaitTimeSeconds` 0–20 = long polling |
| `DeleteMessage` / `DeleteMessageBatch` | Borrar con el `ReceiptHandle` |
| `ChangeMessageVisibility` | Extender o acortar el timeout de un mensaje en proceso |
| `PurgeQueue` | Vaciar la cola (tarda hasta 60 s) |
| `StartMessageMoveTask` | Redrive: devolver mensajes de la DLQ a la cola origen |

### Standard vs FIFO (resumen)

| | **Standard** | **FIFO** |
|---|---|---|
| Entrega | [[at-least-once-delivery\|At-least-once]]: puede **duplicar** | **Exactly-once processing** |
| Orden | Best-effort | Garantizado (por `MessageGroupId`) |
| Throughput | Casi ilimitado | **300 TPS** (3.000 mensajes/s con batching de 10); high throughput mode para mucho más |
| Nombre | Libre | Tiene que terminar en **`.fifo`** |

Detalle (grupos, deduplicación de 5 minutos, high throughput) → [[sqs-standard-vs-fifo]].

### Short vs long polling y costo

- SQS **factura por request**, no por mensaje. Un request trae entre **0 y 10** mensajes, y cada **64 KB** de payload cuenta como un request (1 MiB = 16).
- **Short polling**: responde **ya**, aunque sea con cero mensajes → muchos requests vacíos facturados.
- **[[long-polling|Long polling]]**: `WaitTimeSeconds` de hasta **20 s** (por request, o `ReceiveMessageWaitTimeSeconds` en la cola). Espera a que lleguen mensajes → **menos requests y menos costo. Es la forma recomendada.**

### Retención, cifrado y acceso

- **Retención:** **4 días** por defecto, de 60 segundos a **14 días**.
- **Mensajes in-flight** (recibidos y no borrados): hasta **120.000** por cola. Si se pasa, `ReceiveMessage` devuelve `OverLimit`.
- **Cifrado en tránsito** siempre. **En reposo**: **SSE-SQS** por defecto en colas nuevas, o **SSE-KMS** con tu clave ([[KMS]]). Con KMS, el productor necesita `kms:GenerateDataKey` y el consumidor `kms:Decrypt`. `KmsDataKeyReusePeriodSeconds` (default 300) controla cada cuánto se pide una data key nueva.
- **Acceso:** identity policies **o** una **queue policy** (resource policy). **Solo la queue policy permite el acceso de otra cuenta** ([[cross-account]]), y es la que deja escribir a SNS o a S3.

### Delay queues y message timers

- **`DelaySeconds`** en la cola (0–**15 min**, default 0): cada mensaje nuevo **arranca invisible** durante ese tiempo.
- **Message timer**: lo mismo **por mensaje**, sobrescribiendo la cola. **No funciona en FIFO.**

| | Visibility timeout | Delay queue |
|---|---|---|
| Empieza | Al **recibir** el mensaje | Al **agregarlo** a la cola |
| Rango | 0 s – 12 h (default 30 s) | 0 – 15 min (default 0) |
| Para qué | Reprocesar si el consumidor falla | Demorar el procesamiento a propósito |

### Dead-letter queue y redrive

- Cada recepción suma 1 al **`ReceiveCount`**. La **redrive policy** de la **cola origen** (`deadLetterTargetArn` + **`maxReceiveCount`**) mueve a la [[dead-letter-queue|DLQ]] los mensajes que superan ese número sin haberse borrado.
- La DLQ sirve para alarmar, diagnosticar aislado y procesar distinto los [[poison-pill|mensajes envenenados]]. Con `RedriveAllowPolicy` la DLQ limita qué colas la pueden usar.
- **Redrive to source**: después del fix, `StartMessageMoveTask` (o la consola) devuelve los mensajes a la cola original.
- La DLQ tiene que ser **del mismo tipo** que la cola (FIFO con FIFO).

> ⚠️ **Trampa del mundo real:** al mover un mensaje a la DLQ, su **enqueue timestamp no cambia**. Si estuvo 1 día en la origen y la DLQ retiene 2, le queda **1 día**. La retención de la DLQ tiene que ser **más larga** que la de la cola origen.

### Extended Client Library

Para mensajes **más grandes que el máximo** (256 KB clásico, 1 MiB hoy): la librería (Java, también Python) **sube el payload a S3** y manda en el mensaje un puntero. Al recibir, lo baja de S3; al borrar el mensaje, borra también el objeto. Hasta **2 GB**. El límite de SQS no cambia: lo resuelve S3.

### Métricas para escalar y diagnosticar

| Métrica | Qué indica |
|---|---|
| **ApproximateNumberOfMessagesVisible** | El backlog. Es la métrica para escalar consumidores (en un ASG, mejor dividida por instancia: backlog por instancia) |
| **ApproximateAgeOfOldestMessage** | Si sube, los consumidores están trabados o no dan abasto |
| **ApproximateNumberOfMessagesNotVisible** | Mensajes in-flight |
| **NumberOfEmptyReceives** | Muchos requests vacíos → pasar a long polling |

## Integración con otros servicios

- [[Lambda]] — consume la cola con un **event source mapping**: batch de hasta 10.000 (Standard) o 10 (FIFO), visibility timeout **≥ 6× el timeout de la función**, `maxReceiveCount` **≥ 5**, `ReportBatchItemFailures` y `MaximumConcurrency` → [[lambda-invocation-models]]. Los permisos van en el [[execution-role]] (`AWSLambdaSQSQueueExecutionRole`).
- [[SNS]] — **fanout**: un topic con varias colas suscriptas; cada cola necesita una queue policy que permita `sqs:SendMessage` a `sns.amazonaws.com`.
- [[S3]] — S3 Event Notifications puede mandar a una cola Standard (no FIFO; para FIFO, vía [[EventBridge]]).
- [[EventBridge]] — una cola como target (resource policy) o como DLQ de un target.
- [[ElasticBeanstalk]] — el **worker tier** lee de una cola SQS con su propia DLQ.
- [[StepFunctions]] — `sqs:sendMessage.waitForTaskToken` para esperar un callback.
- [[vpc-endpoints]] — interface endpoint para usar SQS desde subnets privadas sin NAT.
- [[CloudWatch]] — las métricas de arriba y el escalado de ASGs por backlog.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Desacoplar componentes", "worker pool", "comunicación asíncrona" | **SQS** (si dice "ingesta de datos de miles de dispositivos", es **Kinesis**) |
| "Mensajes procesados dos veces" | Visibility timeout más corto que el procesamiento → subirlo o `ChangeMessageVisibility`; consumidor idempotente |
| "Orden estricto y sin duplicados" | **FIFO** con `MessageGroupId` (+ deduplicación) |
| "Muchas respuestas vacías y costo alto" | **Long polling** (`WaitTimeSeconds` = 20) |
| "Demorar cada mensaje nuevo unos minutos" | **Delay queue**; por mensaje, **message timer** (solo Standard) |
| "Mensajes que fallan una y otra vez" | **DLQ** con `maxReceiveCount` en la cola origen; después, **redrive to source** |
| "Mensajes de varios MB" | **Extended Client Library** (payload en S3) |
| "Dar acceso a la cola a otra cuenta" | **Queue policy** (no alcanza con una identity policy) |
| "Fanout configurado pero la cola no recibe" | Falta la **queue policy** para SNS (o permisos de la clave KMS) |
| "Un mensaje malo hace reintentar todo el lote en Lambda" | **`ReportBatchItemFailures`** |
| "Lambda que consume la cola satura la base" | `MaximumConcurrency` en el mapping o reserved concurrency |
| "La DLQ pierde mensajes antes de lo esperado" | El enqueue timestamp **no se reinicia**: retención de la DLQ > retención de la origen |

> 📖 Lectura profunda: [[19.13 SQS — Arquitectura y visibility timeout]] · [[19.14 SQS — Colas para desacoplar y escalar]] · [[19.15 SQS — Standard vs FIFO, polling y seguridad]] · [[19.17 SQS Extended Client Library]] · [[19.18 SQS Delay Queues]] · [[19.19 SQS Dead-Letter Queues]]

## Ver también

[[SNS]] · [[sqs-standard-vs-fifo]] · [[sqs-vs-kinesis]] · [[event-driven-architecture]] · [[lambda-invocation-models]] · [[dead-letter-queue]] · [[visibility-timeout]] · [[dva-development]]
