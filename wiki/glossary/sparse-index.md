---
title: Sparse index
category: glossary
tags: [dynamodb, indexes, gsi, lsi]
exam: [DVA-C02]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.10 Local Secondary Indexes (LSI).md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.11 Global Secondary Indexes (GSI).md"]
updated: 2026-10-26
---

# Sparse index

> **En una línea:** un índice que solo contiene los items que **tienen** el atributo usado como clave del índice.

## Definición

En [[DynamoDB]], tanto los LSI como los GSI son *sparse*: si un item no tiene el atributo de la nueva clave, **no entra al índice**. Se aprovecha a propósito: un atributo "alarma" que solo existe cuando hubo alarma produce un índice con **solo** esos items, que se puede consultar (o incluso escanear) consumiendo capacidad únicamente de los datos relevantes. Además, los items sin la clave no generan escrituras en el índice.

## Dónde aparece

- [[lsi-vs-gsi]] — los ejemplos de día soleado y alarmas

## Dato de examen

- "Consultar eficientemente un subconjunto chico de la tabla (pedidos pendientes, items marcados)" → GSI sobre un atributo que **solo existe** en ese subconjunto.

## Ver también

[[lsi-vs-gsi]]
