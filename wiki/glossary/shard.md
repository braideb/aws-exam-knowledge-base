---
title: Shard
category: glossary
tags: [kinesis, dynamodb-streams, streaming, escalado, throughput]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md"]
updated: 2026-11-16
---

# Shard

> **En una línea:** la **unidad de capacidad y de orden** de un stream: una secuencia ordenada de registros con un throughput fijo.

## Definición

En **Kinesis Data Streams**, cada shard da **1 MB/s o 1.000 registros/s de escritura** y **2 MB/s de lectura compartida**, y el stream escala sumando shards. La **partition key** de cada registro (hash MD5) decide su shard, así que el **orden se garantiza por shard**. **DynamoDB Streams** también se divide en shards, que Lambda lee en paralelo. Es el equivalente, en streaming, de una partición de DynamoDB.

## Dónde aparece

- [[Kinesis]] — límites por shard, resharding, KCL (un worker por shard)
- [[lambda-invocation-models]] — un lote fallido **bloquea su shard**; concurrencia = shards × `ParallelizationFactor`
- [[dynamodb-streams]] — los shards del stream de una tabla
- [[sqs-vs-kinesis]] — orden por shard vs FIFO por grupo

## Dato de examen

- `ProvisionedThroughputExceededException` → shard caliente: partition key con más cardinalidad, más shards u on-demand.
- Tener más instancias de la KCL que shards **no ayuda**: hay un worker por shard.

## Ver también

[[hot-partition]] · [[poison-pill]] · [[throughput]]
