---
title: Schema-on-read
category: glossary
tags: [athena, s3, analytics, etl]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.20 Amazon Athena 101.md"]
updated: 2026-10-26
---

# Schema-on-read

> **En una línea:** el esquema se aplica **al leer** los datos, no al cargarlos: los datos originales nunca cambian.

## Definición

En una base tradicional (*schema-on-write*) hay que transformar y **cargar** los datos en tablas (ETL) antes de consultarlos. Con schema-on-read, los datos quedan en su forma original (en [[S3]]) y la "tabla" es solo una **receta** de cómo interpretarlos; la traducción ocurre al vuelo, durante la consulta. Es el modelo de [[Athena]].

## Dónde aparece

- [[Athena]] — tablas que no contienen datos, sino directivas

## Dato de examen

- "Consultar datos en S3 **sin cargarlos ni transformarlos** (sin ETL)" → **Athena** (schema-on-read).

## Ver también

[[object-storage]]
