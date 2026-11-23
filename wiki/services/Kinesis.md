---
title: Amazon Kinesis
category: service
tags: [kinesis, streaming, data-streams, firehose, data-analytics, shards, kpl, kcl, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.31 Comparativa - SQS vs Kinesis.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.32 Kinesis Data Firehose.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.33 Kinesis Data Analytics.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# Amazon Kinesis

> **Hub de la familia Kinesis.** Esta página cubre **Kinesis Data Streams** en detalle y los otros dos productos en resumen:
> - [[kinesis-data-streams-vs-firehose]]: Data Streams vs Firehose vs Data Analytics (tiempo real vs near real-time, destinos, cuándo cada uno).
> - [[sqs-vs-kinesis]]: cola vs stream, y la tabla SQS / [[SNS]] / EventBridge / Kinesis.

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 19) y de sus **agregados DVA**. No hay clippings de Kinesis. Datos recientes que conviene cruzar: registros de hasta **10 MiB** (oct. 2025), el nombre **Amazon Data Firehose** (2024), el buffer configurable de 0 a 900 s y la **discontinuación de Kinesis Data Analytics for SQL** (2025–2026).

## ¿Qué es?

**Streaming de datos a gran escala.** Muchos **productores** (EC2, apps, móviles, sensores IoT) escriben en un **stream**, y **varios consumidores** leen los mismos datos **en tiempo real** (~200 ms), cada uno a su ritmo y desde cualquier punto de una **ventana móvil** (24 h por defecto, hasta 365 días con costo). Es un servicio público, altamente disponible dentro de la región. A diferencia de [[SQS]], **leer no borra**: los datos se pueden **releer**.

## Casos de uso

- **Ingesta** de telemetría, logs, clickstreams y métricas de miles de fuentes.
- **Análisis y dashboards en tiempo real**, con varios consumidores sobre los mismos datos.
- Alimentar un **data lake** en S3 (vía Firehose).
- Fuente de eventos para [[Lambda]] (event source mapping).

## Características clave (Data Streams)

### Shards

Un stream escala con **[[shard|shards]]**. Cada shard (modo provisioned) da:

| Límite por shard | Valor |
|---|---|
| **Escritura** | **1 MB/s o 1.000 registros/s** |
| **Lectura compartida** (`GetRecords`) | **2 MB/s** entre **todos** los consumidores, 5 llamadas/s, hasta 10.000 registros o 10 MB por llamada |
| **Enhanced fan-out** | **2 MB/s por shard para cada consumidor** registrado |
| **Registro** | **1 MiB** (desde oct. 2025, hasta 10 MiB por stream) |
| **Retención** | **24 h** por defecto, hasta **365 días** con `IncreaseStreamRetentionPeriod` (con costo) |

- Más shards = más throughput y más costo; el rendimiento escala **linealmente**.
- **Modos de capacidad:** **provisioned** (elegís shards; pagás por shard-hora) u **on-demand** (escala solo desde 4 MB/s hasta el doble del pico anterior; pagás por GB). Se puede cambiar dos veces cada 24 h.

### Partition key, orden y escritura

- `PutRecord` (stream, `Data`, **`PartitionKey`**) y `PutRecords` (hasta **500** registros / 10 MiB). **`PutRecords` no es atómico**: revisar `FailedRecordCount` y reintentar los que fallaron.
- La partition key pasa por un **hash MD5** que elige el shard → el **orden está garantizado por shard**, es decir, por partition key. Cada registro recibe un **sequence number** creciente.
- Una partition key con poca cardinalidad concentra el tráfico en un **hot shard** (como una [[hot-partition]] de DynamoDB).

### `ProvisionedThroughputExceededException`

Aparece cuando un shard pasa su capacidad (métricas `WriteProvisionedThroughputExceeded` / `ReadProvisionedThroughputExceeded`). Soluciones:

1. **[[exponential-backoff|Backoff exponencial]] con jitter** (el SDK y la KPL ya lo hacen).
2. **Partition key de [[high-cardinality|alta cardinalidad]]** (arregla el hot shard).
3. Agrupar con `PutRecords` o la **KPL**.
4. **Más shards** (`SplitShard`, `UpdateShardCount`) o **on-demand**.
5. Del lado de lectura: **enhanced fan-out**.

### Resharding

- **`SplitShard`**: parte un shard caliente en dos (más capacidad).
- **`MergeShards`**: une dos shards adyacentes fríos (menos costo).
- **`UpdateShardCount`**: escala de forma uniforme.

Los shards padre se pueden leer hasta que expiran, y la KCL los lee **antes** que a los hijos para mantener el orden.

### KPL, KCL y enhanced fan-out

| | **KPL** (Producer Library) | **KCL** (Client Library) |
|---|---|---|
| Lado | Productor | Consumidor |
| Qué hace | **Agregación** de registros chicos, batching con `PutRecords`, reintentos | Reparte shards entre workers; **checkpoints en una tabla de DynamoDB** (lease table) |
| Ojo | Suma latencia (`RecordMaxBufferedTime`); el consumidor tiene que desagregar (KCL y Lambda lo hacen) | **Un worker por shard**: más workers que shards no ayuda. Si la tabla de DynamoDB no tiene capacidad, la KCL se frena |

**Enhanced fan-out (EFO):** cada consumidor se registra (`RegisterStreamConsumer`) y recibe por **push** sobre HTTP/2 (`SubscribeToShard`), con 2 MB/s dedicados por shard y ~**70 ms** de latencia (contra ~200 ms compartido). Hasta 20 consumidores por stream; cuesta extra. Es la respuesta cuando **varios consumidores se pisan**.

### Cifrado

Server-side con [[KMS]] (`StartStreamEncryption`): el productor necesita `kms:GenerateDataKey` y el consumidor `kms:Decrypt`.

### Lambda como consumidor

- Concurrencia = **shards × `ParallelizationFactor`** (1–10).
- Batch de 100 por defecto (hasta 10.000), ventana de hasta 300 s, posición inicial `LATEST`, `TRIM_HORIZON` o `AT_TIMESTAMP`.
- Un registro que falla **bloquea el shard** ([[poison-pill]]) → bisect + max retries + max record age + destino `OnFailure`. Detalle en [[lambda-invocation-models]].
- **`IteratorAge` creciente** = la función se atrasa: subir `ParallelizationFactor`, batch o memoria; más shards; EFO.

## Kinesis Data Firehose (Amazon Data Firehose)

Servicio **totalmente administrado y [[serverless]]** que **entrega** datos de streaming a destinos, y les da **persistencia más allá de la ventana** de Data Streams. **[[near-real-time|Near real-time]]**: junta datos en un **buffer** (clásico: **1 MB o 60 s**; hacia S3, 1–128 MiB y 0–900 s, default 5 MiB / 300 s) y entrega con lo que se cumpla primero.

- **Orígenes:** Direct PUT (`PutRecordBatch`, 500 registros / 4 MiB), Kinesis Data Streams, MSK, CloudWatch Logs y Events, IoT, Kinesis Agent.
- **Destinos:** **S3**, **Redshift** (vía S3 + `COPY`), **OpenSearch** (ex Elasticsearch), **Splunk**, endpoints **HTTP** y partners, Snowflake, Apache Iceberg. **No entrega a DynamoDB, RDS ni Lambda.**
- **Transformación con Lambda** (blueprints): devuelve cada registro con `recordId`, `result` (`Ok` / `Dropped` / `ProcessingFailed`) y `data` en base64. Suma latencia; los originales pueden ir a un **backup bucket**.
- **Conversión de formato** JSON → **Parquet / ORC** con el esquema del Glue Data Catalog (más barato de consultar con [[Athena]]). **Dynamic partitioning** arma prefijos de S3 con campos del registro.
- Se paga por **volumen** de datos.

## Kinesis Data Analytics

**Procesamiento en tiempo real con SQL** entre un stream de entrada (Data Streams o Firehose) y uno de salida (Data Streams, Firehose o Lambda), con una **reference table** opcional desde S3 para enriquecer. Usos: series temporales, **leaderboards**, dashboards y métricas de seguridad en tiempo real. Es caro: solo si el caso lo pide.

> ⚠️ **Outdated: Kinesis Data Analytics for SQL Applications fue discontinuado** (sin apps nuevas desde oct. 2025; AWS borra las existentes desde ene. 2026). El reemplazo es **Amazon Managed Service for Apache Flink**. En el examen, leer "Kinesis Data Analytics" como **"análisis SQL o de streaming en tiempo real"**.

## Integración con otros servicios

- [[Lambda]] — consumidor por event source mapping; transformación en Firehose.
- [[S3]] / [[Athena]] — data lake vía Firehose, en Parquet.
- [[DynamoDB]] — la KCL guarda checkpoints en una tabla; **Kinesis Data Streams for DynamoDB** manda los cambios de una tabla a un stream ([[dynamodb-streams]]).
- [[CloudWatchLogs]] — subscription filters hacia Data Streams o Firehose.
- [[EventBridge]] — Pipes con Kinesis como origen; Kinesis como target (IAM role).

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Ingesta masiva de datos", "telemetría de miles de dispositivos", "clickstream", "varios consumidores", "releer" | **Kinesis Data Streams** (no SQS) |
| "`ProvisionedThroughputExceededException`" | Backoff + partition key con más cardinalidad + más shards / on-demand |
| "Varias aplicaciones leen el mismo stream y se frenan" | **Enhanced fan-out** |
| "Más instancias de KCL que shards y algunas no hacen nada" | Esperado: **un worker por shard** |
| "`IteratorAge` crece en la Lambda" | Más `ParallelizationFactor` / batch / memoria / shards; sacar los registros envenenados |
| "Cargar streaming en S3 / Redshift / OpenSearch sin código" | **Firehose** |
| "...en Parquet, particionado" | Firehose con conversión de formato + dynamic partitioning |
| "Tiempo real estricto" | **Data Streams** (Firehose es **near** real-time) |
| "Análisis SQL complejo en tiempo real sobre el stream" | **Kinesis Data Analytics** / Managed Service for Apache Flink |
| "Guardar los datos más allá de 365 días" | Firehose → S3 |

> 📖 Lectura profunda: [[19.30 Kinesis Data Streams]] · [[19.31 Comparativa - SQS vs Kinesis]] · [[19.32 Kinesis Data Firehose]] · [[19.33 Kinesis Data Analytics]]

## Ver también

[[kinesis-data-streams-vs-firehose]] · [[sqs-vs-kinesis]] · [[shard]] · [[lambda-invocation-models]] · [[dynamodb-streams]] · [[Athena]] · [[dva-development]]
