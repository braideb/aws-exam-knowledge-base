---
title: Lazy loading
category: glossary
tags: [storage, performance, fsx, lustre, s3, caching]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/11 Advanced Storage/11.06 FSx for Lustre — Concepts.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md"]
updated: 2026-10-26
---

# Lazy loading

> **En una línea:** **no traer los datos hasta que alguien los pide**: el primer acceso los carga y los siguientes ya los encuentran.

## Definición

Es el patrón contrario a precargar todo. Arrancar es instantáneo y barato, pero el **primer acceso a cada dato es lento**, porque recién en ese momento se lo va a buscar a la fuente. En [[FSx]] for Lustre, los objetos del bucket de S3 asociado **aparecen** en el file system desde el inicio, pero se copian recién cuando un cliente los lee por primera vez.

## Dónde aparece

- [[FSx]]: FSx for Lustre con repositorio S3
- [[efs-vs-fsx]]: la integración clave de Lustre
- [[caching-strategies]] — **lazy loading / cache-aside** con [[ElastiCache]], combinado con write-through y TTL
- [[dax-vs-elasticache]] — DAX lo hace solo en un cache miss
- También en: [[lazy-restore]], el mismo patrón aplicado a los volúmenes EBS restaurados desde un snapshot

## Dato de examen

- Lustre + S3: lazy load al **leer**, pero **sin sincronización** de vuelta. Para que los cambios lleguen a S3 hay que **exportarlos** (`hsm_archive`).
- Es también la estrategia de **caché** que el DVA pregunta con ElastiCache (*cache-aside*): solo se cachea lo que se pide, pero el primer acceso es lento y los datos pueden quedar viejos. Se combina con [[write-through]] y TTL → [[caching-strategies]].

## Ver también

[[lazy-restore]] · [[write-through]]
