---
title: NoSQL
category: glossary
tags: [bases-de-datos, dynamodb, key-value, wide-column]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.01 DynamoDB — Conceptos.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.04 Backups y consideraciones para el examen.md"]
updated: 2026-10-26
---

# NoSQL

> **En una línea:** bases de datos **no relacionales**: sin esquema fijo, sin joins y pensadas para escalar horizontalmente.

## Definición

Familia de modelos que no usan tablas relacionales con SQL: **key-value**, **documentos**, **wide column**, grafos. Cambian joins y esquema rígido por escalado horizontal y latencia predecible. [[DynamoDB]] es **key-value / wide column**: cada item tiene una clave y atributos libres, y se accede por API, no por SQL.

## Dónde aparece

- [[DynamoDB]] — el NoSQL de AWS para el DVA
- [[dynamodb-operations]] — query por clave vs scan

## Dato de examen

- "NoSQL" o "key-value" en el enunciado (con DynamoDB entre las opciones) → **DynamoDB**.
- "Relacional", "joins", "SQL" → **no** es DynamoDB ([[RDS]] / [[Aurora]]).

## Ver también

[[dbaas]] · [[eventual-consistency]]
