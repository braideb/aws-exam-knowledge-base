---
title: DynamoDB Streams y triggers
category: concept
tags: [dynamodb, streams, triggers, lambda, event-source-mapping, event-driven, kinesis]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.13 DynamoDB Streams y Triggers.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.14 Demostración - DynamoDB triggers con Lambda.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.21 Extra para el DVA.md"]
updated: 2026-10-26
---

# DynamoDB Streams y triggers

## Definición

Un **[[DynamoDB]] stream** es una **lista ordenada en el tiempo** de los cambios (insert, update, delete) sobre los items de una tabla, con una **ventana móvil de 24 horas**. Se habilita **por tabla**. Combinado con [[Lambda]] implementa **triggers**: código que corre cada vez que cambian los datos, sin servidores y sin polling desde la app.

> **Precisión de la nota:** el instructor dice que usa [[Kinesis]] por detrás. Es **conceptualmente parecido**, pero DynamoDB Streams es un servicio propio; **Kinesis Data Streams for DynamoDB** es otra opción distinta.

## Cómo aplica en AWS

### View types

| View type | Qué guarda el stream record | Útil para |
|---|---|---|
| **`KEYS_ONLY`** | Solo PK (y SK) del item | Saber **qué** item cambió; el resto, leyendo la tabla |
| **`NEW_IMAGE`** | El item **después** del cambio | Procesar los datos nuevos (la demo) |
| **`OLD_IMAGE`** | El item **antes** del cambio | Calcular qué cambió comparando con la tabla; archivar lo borrado |
| **`NEW_AND_OLD_IMAGES`** | Antes **y** después | Visibilidad completa sin consultar la tabla (lo usan las global tables) |

En un insert la imagen vieja está vacía; en un delete, la nueva.

### La arquitectura del trigger

```text
cambio en un item → stream record (según el view type) → Lambda invocada con el lote como event → acción
```

![[Pasted image 20261023230135.png]]

### Cómo lee Lambda el stream

Es un **[[event-source-mapping]]** ([[lambda-invocation-models]]), no una invocación por evento:

- Lambda hace **polling** y llama a la función con **lotes**. Los permisos de lectura (`dynamodb:GetRecords`, `GetShardIterator`, `DescribeStream`, `ListStreams`) van en el **[[execution-role]]**, **no** en una resource policy. Managed policy mínima: **`AWSLambdaDynamoDBExecutionRole`** ([[execution-role-vs-resource-policy]]).
- **Starting position:** `TRIM_HORIZON` (lo más viejo disponible) o `LATEST`.
- **Batch size** y **batch window**.
- El stream se divide en **[[shard|shards]]**; Lambda procesa en orden **por shard**. Un lote que falla **bloquea su shard** hasta procesarse o vencer → **bisect batch on error**, **maximum retry attempts**, **maximum record age** y **on-failure destination** ([[SQS]]/[[SNS]]).
- **Event filtering**: invocar la función solo con ciertos cambios, en vez de filtrar en el código.
- Métrica a vigilar: **`IteratorAge`** (si sube, la función se atrasa).

### Datos de examen

- Registros **24 h**, cada cambio aparece **una sola vez** y **en orden** por item.
- **Kinesis Data Streams for DynamoDB**: retención hasta **1 año** y más consumidores, a cambio de posibles **duplicados o desorden**.
- Las **global tables** usan streams para replicar; los cambios replicados disparan los triggers de cada región.
- Los borrados por **TTL** también llegan al stream (marcados como hechos por el servicio).
- Streams **no admiten lectura [[strong-consistency|strongly consistent]]**.

## Patrones comunes

| Caso de uso | Diseño |
|---|---|
| Notificar cuando cambia un dato (la demo: "gato adoptado") | Stream `NEW_IMAGE` → Lambda → SNS |
| Agregaciones (contar votos, niveles de stock) | Stream → Lambda que actualiza una tabla de agregados |
| Mensajería con push a los miembros del grupo | Mensajes en DynamoDB → stream → notificaciones |
| Archivar items vencidos por TTL | Stream con `OLD_IMAGE` → Lambda filtra borrados del servicio → S3 |
| Auditoría de qué cambió | `NEW_AND_OLD_IMAGES` |

> **Por qué es mejor que el polling:** consultar la tabla periódicamente consume cómputo aunque no pase nada; el trigger procesa solo cuando hay cambios.

### La demo (`cat-adoption`)

Tabla con PK `catID`, on-demand y GSI `adopted-index` → topic SNS `Adoption-Alerts` → Lambda Python que recorre `event['Records']`, lee `record['dynamodb']['NewImage']['catName']['S']` (los valores vienen **tipados**) y publica → stream con view type **New image** + **Create trigger**. Cambiar `adopted` a `true` dispara el email. La demo usa `AmazonDynamoDBFullAccess`; lo mínimo es `AWSLambdaDynamoDBExecutionRole`.

## Preguntas de examen frecuentes

- **"Reaccionar a cada cambio de la tabla"** → **Streams + Lambda** (con event filtering si solo interesan ciertos cambios).
- **"Saber exactamente qué cambió en el item"** → **`NEW_AND_OLD_IMAGES`**.
- **"La Lambda no puede leer el stream"** → permisos en el **execution role**.
- **"Un registro con error traba el procesamiento"** → bisect, max retries / record age y on-failure destination.
- **"Retener los cambios más de 24 h"** → Kinesis Data Streams for DynamoDB.

> 📖 Lectura profunda: [[18.13 DynamoDB Streams y Triggers]] · [[18.14 Demostración - DynamoDB triggers con Lambda]]
