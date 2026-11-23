---
title: Exponential backoff
category: glossary
tags: [reintentos, throttling, sdk, resiliencia]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.10 Throttling y límites.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.05 Modos de capacidad y burst capacity.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.09 Operaciones de escritura.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.22 Step Functions — Manejo de errores, datos e integraciones.md"]
updated: 2026-11-16
---

# Exponential backoff

> **En una línea:** reintentar una llamada fallida esperando **cada vez el doble** (más un poco de azar), en vez de reintentar al instante.

## Definición

Ante errores de [[throttling]] o transitorios, reintentar en seguida empeora la congestión. Con backoff exponencial la espera crece (1 s, 2 s, 4 s…) y se le suma **jitter** (un componente aleatorio) para que muchos clientes no reintenten sincronizados. **Los SDK de AWS ya lo implementan** para las llamadas a la API.

## Dónde aparece

- [[APIGateway]] — respuesta a un 429 Too Many Requests
- [[dynamodb-capacity-and-partitions]] — `ProvisionedThroughputExceededException`
- [[dynamodb-operations]] — reintentar los `UnprocessedItems` de `BatchWriteItem`
- [[Kinesis]] — `ProvisionedThroughputExceededException` (el SDK y la KPL ya reintentan con jitter)
- [[StepFunctions]] — el `BackoffRate` del `Retry` es backoff declarativo
- [[lambda-concurrency]] — el cliente reintenta con backoff ante un 429

## Dato de examen

- "429 / ThrottlingException / ProvisionedThroughputExceededException intermitentes" → **reintentos con exponential backoff y jitter** (y, si persiste, más capacidad o límites más altos).

## Ver también

[[throttling]] · [[idempotency]]
