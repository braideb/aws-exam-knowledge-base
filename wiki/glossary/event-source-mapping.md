---
title: Event source mapping
category: glossary
tags: [lambda, sqs, kinesis, dynamodb-streams, polling, invocation]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.13 DynamoDB Streams y Triggers.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md"]
updated: 2026-11-16
---

# Event source mapping

> **En una línea:** el recurso de Lambda que **lee (hace polling) de una cola o un stream** y llama a la función con **lotes** de registros.

## Definición

Es el tercer modelo de invocación de [[Lambda]], junto al síncrono y al asíncrono. Se usa con SQS, Kinesis Data Streams, **[[DynamoDB]] Streams**, Amazon MQ y MSK. Como es **Lambda quien lee** del origen, los permisos van en el [[execution-role]] de la función, **no** en una resource policy. Se configuran batch size, batch window, starting position y, en los streams, el manejo de errores por [[shard]] (bisect, max retries, max record age, on-failure destination).

## Dónde aparece

- [[lambda-invocation-models]] — los tres modelos, SQS y Kinesis en detalle
- [[dynamodb-streams]] — triggers de DynamoDB
- [[execution-role-vs-resource-policy]] — por qué el permiso va en el execution role
- [[SQS]] — batch de hasta 10.000, [[visibility-timeout|visibility timeout]] ≥ 6× el timeout, `MaximumConcurrency`
- [[Kinesis]] — concurrencia = shards × `ParallelizationFactor`, `IteratorAge`

## Dato de examen

- "La función no puede leer de la cola o del stream" → faltan permisos en el **execution role** (`sqs:ReceiveMessage`, `dynamodb:GetRecords`…), no una resource policy.
- Un lote fallido en un stream **bloquea su shard** → bisect batch on error + on-failure destination.

## Ver también

[[execution-role]] · [[dead-letter-queue]] · [[idempotency]]
