---
title: Poison pill (mensaje envenenado)
category: glossary
tags: [sqs, kinesis, lambda, errores, dlq]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.19 SQS Dead-Letter Queues.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md"]
updated: 2026-11-16
---

# Poison pill (mensaje envenenado)

> **En una línea:** un mensaje o registro que **falla siempre** al procesarse; si nadie lo saca, se reintenta para siempre y traba a los demás.

## Definición

En **SQS**, vuelve una y otra vez cada vez que vence el [[visibility-timeout|visibility timeout]], hasta que una **redrive policy** (`maxReceiveCount`) lo manda a la DLQ. En un **stream** (Kinesis, DynamoDB Streams), por defecto se reintenta indefinidamente y **bloquea el shard** entero, porque el orden obliga a no avanzar. En una cola **FIFO**, bloquea su **message group**.

## Dónde aparece

- [[lambda-invocation-models]] — bisect batch, max retries, max record age, on-failure destination
- [[SQS]] — DLQ y redrive
- [[Kinesis]] — el `IteratorAge` que crece

## Dato de examen

- Stream trabado por un registro → `BisectBatchOnFunctionError` + `MaximumRetryAttempts` + `MaximumRecordAgeInSeconds` + destino `OnFailure`.
- Cola con un mensaje que falla siempre → **DLQ** con `maxReceiveCount`. Un mensaje malo dentro de un lote de Lambda → `ReportBatchItemFailures`.

## Ver también

[[dead-letter-queue]] · [[shard]] · [[event-source-mapping]]
