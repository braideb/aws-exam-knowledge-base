---
title: Strong consistency
category: glossary
tags: [consistencia, dynamodb, s3, replicacion]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.07 Consistency model.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.16 DynamoDB Global Tables.md"]
updated: 2026-10-26
---

# Strong consistency

> **En una línea:** toda lectura posterior a una escritura **ve el dato nuevo**, sin ventana de datos viejos.

## Definición

Es lo opuesto a [[eventual-consistency]]. Se logra leyendo de la copia que recibió la escritura (en [[DynamoDB]], el **nodo líder**), así que **escala peor y cuesta más**: una lectura strongly consistent consume el doble de RCU que una eventual. En S3, todas las operaciones son strong read-after-write desde 2020.

| Servicio | Strong consistency |
|---|---|
| DynamoDB (tabla y **LSI**) | Opcional: `ConsistentRead: true` (default: eventual) |
| DynamoDB **GSI** y **Streams** | ❌ No disponible |
| DynamoDB **global tables** | Solo en la región donde se escribió (salvo MRSC, 2025) |
| [[S3]] | Siempre |

## Dónde aparece

- [[dynamodb-operations]] — el modelo de consistencia y `ConsistentRead`
- [[lsi-vs-gsi]] — solo los LSI admiten lectura fuerte
- [[DynamoDB]] — global tables
- [[dax-vs-elasticache]] — DAX no cachea lecturas strong

## Dato de examen

- "Leer lo recién escrito" → `ConsistentRead: true`, **no** sobre un GSI.
- "Consulta sobre un índice con lectura fuerte" → **LSI**.

## Ver también

[[eventual-consistency]] · [[synchronous-replication]]
