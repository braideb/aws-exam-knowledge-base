---
title: Write-through (caché)
category: glossary
tags: [caching, elasticache, dax]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.15 DynamoDB Accelerator (DAX).md"]
updated: 2026-10-26
---

# Write-through (caché)

> **En una línea:** cada escritura va **a la base y a la caché a la vez**, así la caché nunca queda vieja.

## Definición

Estrategia de caché complementaria al [[lazy-loading]]. Ventaja: lo cacheado está siempre actualizado. Costo: cada escritura es más cara y se cachean datos que quizás nunca se lean. Por eso se combina con lazy loading y [[ttl|TTL]]. En [[ElastiCache]] la programa la aplicación; **DAX** la hace sola (escribe en [[DynamoDB]] y después en su item cache).

## Dónde aparece

- [[caching-strategies]] — tabla de estrategias y código de ejemplo
- [[dax-vs-elasticache]] — write-through integrado de DAX
- [[ElastiCache]]

## Dato de examen

- "Los datos de la caché tienen que estar siempre actualizados" → **write-through**.
- DAX: escribir por DAX actualiza la **item cache**, no la **query cache**.

## Ver también

[[lazy-loading]] · [[ttl]] · [[cache-hit-ratio]]
