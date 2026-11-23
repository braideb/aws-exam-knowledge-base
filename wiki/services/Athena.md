---
title: Amazon Athena
category: service
tags: [athena, s3, serverless, sql, schema-on-read, glue, parquet, logs, federated-query]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.20 Amazon Athena 101.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.04 Backups y consideraciones para el examen.md"]
updated: 2026-10-26
---

# Amazon Athena

> ⚠️ **Sin contraste con doc oficial:** sale del curso (18.20) y de sus agregados DVA. El precio (5 USD por TB escaneado) es el dato que trae la nota; conviene verificarlo.

## ¿Qué es?

Un servicio de **consultas interactivo y [[serverless]]**: corrés **consultas tipo SQL ad hoc** sobre datos que ya están en [[S3]], **sin cargarlos ni transformarlos** y sin infraestructura. Pagás **solo por los datos escaneados** por cada consulta (más el storage de S3): sin costo base ni por hora.

La clave es **[[schema-on-read]]**: los datos originales en S3 **nunca se modifican**. Definís de antemano un **esquema con tablas** que, en vez de contener datos, contienen **directivas** de cómo leer los archivos ("una receta"); los datos se traducen **al vuelo**, mientras se consultan. Sin ETL.

![[Pasted image 20261025112102.png]]

## Casos de uso

- **Consultar logs de servicios de AWS**: tiene soporte nativo para **[[vpc-flow-logs|VPC Flow Logs]], [[CloudTrail]], logs de ELB, Cost and Usage Reports**, logs de servidores web y el Glue Data Catalog. Es **la** respuesta de examen para "analizar logs en S3".
- **Consultas ocasionales o esporádicas** sobre datasets grandes (la demo usa los ~100 GB de OpenStreetMap) sin levantar una base.
- **Analizar una tabla de [[DynamoDB]] sin afectar su rendimiento**: export to S3 + Athena.
- Empresas que cuidan el **costo**: ad hoc, esporádico y costo-efectivo.

## Características clave

- **Formatos:** XML, JSON, CSV/TSV, Avro, **Parquet, ORC**, logs de Apache, CloudTrail, VPC Flow Logs… Estructurados, semiestructurados y no estructurados.
- **Catálogo:** esquemas y tablas viven en el **AWS Glue Data Catalog**; un **Glue crawler** puede recorrer S3 y crearlas solo.
- **Resultados** en un bucket S3. **Workgroups** separan equipos, definen dónde van los resultados y fijan **límites de datos escaneados** (control de costos).
- **Costo ≈ datos escaneados** (5 USD/TB según la nota). Para pagar menos y ganar velocidad:
  - formatos **columnares** (Parquet, ORC);
  - **compresión**;
  - **particionar** en S3 por las columnas más filtradas (`s3://logs/year=2026/month=10/`) para leer solo lo necesario.

### Athena Federated Query

Por defecto, si los datos **no están en S3**, la respuesta **no** es Athena. Excepción: **Federated Query** consulta fuentes externas con **data source connectors que corren en [[Lambda]]** (CloudWatch Logs, DynamoDB, DocumentDB, [[RDS]], fuentes JDBC como MySQL/PostgreSQL).

### La demo (OpenStreetMap)

```sql
CREATE DATABASE A4L;

CREATE EXTERNAL TABLE planet (
  id BIGINT, type STRING, tags MAP<STRING,STRING>,
  lat DECIMAL(9,7), lon DECIMAL(10,7),
  nds ARRAY<STRUCT<ref: BIGINT>>,
  members ARRAY<STRUCT<type: STRING, ref: BIGINT, role: STRING>>,
  changeset BIGINT, timestamp TIMESTAMP, uid BIGINT, user STRING, version BIGINT
)
STORED AS ORCFILE
LOCATION 's3://osm-pds/planet/';

SELECT * FROM planet
WHERE type = 'node' AND tags['amenity'] IN ('veterinary')
  AND lat BETWEEN -27.8 AND -27.3 AND lon BETWEEN 152.2 AND 153.5;
```

`LOCATION` apunta a los datos en S3 y `STORED AS ORCFILE` dice cómo leerlos: la tabla **solo describe**.

## Integración con otros servicios

- [[S3]] — origen de los datos y destino de los resultados.
- [[CloudTrail]], [[vpc-flow-logs]], ELB — logs consultables de forma nativa.
- [[DynamoDB]] — export to S3 (o Federated Query).
- [[Lambda]] — connectors de Federated Query.
- AWS Glue — Data Catalog y crawlers.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Consultar logs (CloudTrail, VPC Flow Logs, ALB) guardados en S3, sin infraestructura" | **Athena** |
| "Consultas ad hoc sobre datos en S3, pagando solo por uso" | **Athena** |
| "Sin cargar ni transformar los datos (sin ETL)" | **Athena** (schema-on-read) |
| "Reducir el costo de las consultas" | **Parquet/ORC + compresión + particiones** |
| "Datos en una base, no en S3" | En general **no** es Athena (salvo Federated Query) |
| "Analizar DynamoDB sin consumir su capacidad" | **Export to S3 + Athena** |

## Demos del curso

- [Athena and large datasets — Part 1](https://learn.cantrill.io/courses/1101194/lectures/45240132)
- [Athena and large datasets — Part 2](https://learn.cantrill.io/courses/1101194/lectures/45240141)

> 📖 Lectura profunda: [[18.20 Amazon Athena 101]]

## Ver también

[[S3]] · [[schema-on-read]] · [[DynamoDB]] · [[CloudTrail]] · [[vpc-flow-logs]] · [[observability-costs]]
