---
title: Sticky sessions
category: glossary
tags: [load-balancer, sesiones, stateful, escalado]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md"]
updated: 2026-10-26
---

# Sticky sessions

> **En una línea:** el load balancer manda a cada usuario **siempre a la misma instancia**, para que encuentre su sesión local.

## Definición

También *session affinity*. Resuelve la sesión guardada en el host sin cambiar la aplicación, pero ata al usuario a una instancia: si esa instancia cae (o se escala hacia abajo), **la sesión se pierde**, y la carga se reparte peor. La alternativa moderna es una app [[stateless]] con la sesión **off-host** ([[ElastiCache]] o [[DynamoDB]] con TTL).

## Dónde aparece

- [[ElastiCache]] — sesiones off-host
- [[caching-strategies]] — patrón de sesiones

## Dato de examen

- "Aplicación stateless y tolerante a fallos" → sesiones en **ElastiCache o DynamoDB**, **no** sticky sessions.

## Ver también

[[stateless]] · [[horizontal-vs-vertical-scaling]]
