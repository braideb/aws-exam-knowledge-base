---
title: Hot partition
category: glossary
tags: [dynamodb, particiones, throttling, performance]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.03 Particiones, hot partitions y write sharding.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md"]
updated: 2026-11-16
---

# Hot partition

> **En una línea:** una partición que recibe **mucho más tráfico que las demás** y se satura mientras el resto está ociosa.

## Definición

[[DynamoDB]] reparte los items en particiones según el hash de la partition key, y cada partición tiene un **techo propio** (3.000 RCU, 1.000 WCU, 10 GB). Si muchas operaciones usan el mismo valor de PK, todas caen en la misma partición y hay [[throttling]] aunque la tabla tenga capacidad de sobra. Si es un único valor muy pedido, se habla de **hot key**.

## Dónde aparece

- [[dynamodb-capacity-and-partitions]] — elegir la partition key, write sharding, adaptive capacity
- [[DynamoDB]] — gotchas
- [[Kinesis]] — el mismo problema en un stream: el *hot shard*, por una partition key de baja cardinalidad
- [[shard]]

## Dato de examen

- "**Throttling aunque la tabla tiene capacidad de sobra**" → hot partition. La respuesta es una partition key de [[high-cardinality|alta cardinalidad]] o **write sharding**, no subir la capacidad.

## Ver también

[[high-cardinality]] · [[throttling]]
