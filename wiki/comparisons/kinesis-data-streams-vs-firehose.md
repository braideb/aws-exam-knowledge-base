---
title: Kinesis Data Streams vs Firehose vs Data Analytics
category: comparison
tags: [kinesis, firehose, data-analytics, streaming, near-real-time, s3, redshift]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.32 Kinesis Data Firehose.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.33 Kinesis Data Analytics.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# Kinesis Data Streams vs Firehose vs Data Analytics

Tres productos de la familia [[Kinesis]] que el examen hace elegir: **Data Streams ingiere**, **Firehose entrega** y **Data Analytics procesa con SQL en tiempo real**.

> ⚠️ Arquitectura del curso. Buffers actuales, destinos nuevos y la discontinuación de Data Analytics for SQL son **agregados DVA**, sin clippings oficiales.

## Tabla comparativa

| | **Kinesis Data Streams** | **Kinesis Data Firehose** (Amazon Data Firehose) | **Kinesis Data Analytics** |
|---|---|---|---|
| **Qué hace** | **Ingesta** a gran escala; los consumidores leen | **Entrega** los datos a destinos | **Procesa** el stream con **SQL** |
| **Latencia** | **Tiempo real** (~200 ms) | **[[near-real-time\|Near real-time]]**: buffer de 1 MB o 60 s (clásico) | **Tiempo real** (salvo que salga por Firehose) |
| **Persistencia** | Ventana de 24 h a 365 días | No guarda: la persistencia es el **destino** (S3) | No guarda |
| **Consumidores / destinos** | Tu código, KCL, Lambda, Firehose, Analytics | S3, Redshift (vía S3 + `COPY`), OpenSearch, Splunk, HTTP, partners | Data Streams, Firehose, Lambda |
| **Capacidad** | [[shard\|Shards]] (provisioned) u on-demand | Automática, [[serverless]] | Administrada |
| **Código** | Productores y consumidores propios | Ninguno (opcional: Lambda para transformar) | SQL (+ reference table en S3) |
| **Costo** | Por shard-hora o por GB | Por volumen | Por datos procesados; **caro** |
| **Estado** | Vigente | Vigente | ⚠️ for SQL **discontinuado** → Managed Service for Apache Flink |

![[Pasted image 20261115220853.png]]

## Cuándo usar X vs Y

- **Data Streams:** varios consumidores, tiempo real, orden por clave, releer.
- **Firehose:** **cargar** streaming en S3, Redshift u OpenSearch **sin escribir consumidores**; convertir a Parquet/ORC; particionar; persistir lo que sale de la ventana de un stream. Se encadena detrás de Data Streams o recibe Direct PUT.
- **Data Analytics / Flink:** agregaciones por ventana de tiempo, anomalías, leaderboards en tiempo real con SQL.
- **Firehose + Lambda vs Data Analytics:** la Lambda de Firehose hace transformaciones **simples** y en near real-time. SQL complejo en tiempo real → **Data Analytics**.

## Trampa típica del examen

- *"Cargar logs de streaming en S3 o Redshift con la menor administración posible"* → **Firehose**.
- *"Entrega en tiempo real a los consumidores"* → **Data Streams**: Firehose es **near** real-time.
- *"Firehose → DynamoDB"* → **no es destino válido**: Lambda consumiendo Data Streams.
- *"Redshift como destino de Firehose"* → pasa por un **bucket S3 intermedio** + `COPY`.
- *"Guardar el stream en Parquet para consultarlo con Athena"* → Firehose con **conversión de formato** (Glue Data Catalog).
- *"SQL en tiempo real sobre el stream"* → **Data Analytics** / Managed Service for Apache Flink.

## Lectura profunda

[[19.32 Kinesis Data Firehose]] · [[19.33 Kinesis Data Analytics]] · hub: [[Kinesis]] · [[sqs-vs-kinesis]]
