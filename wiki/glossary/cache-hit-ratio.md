---
title: Cache hit ratio
category: glossary
tags: [cache, cloudfront, performance, cdn]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.15 CloudFront Behaviours.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.16 TTL and Invalidations.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md"]
updated: 2026-10-26
---

# Cache hit ratio

> **En una línea:** el porcentaje de requests que la caché responde **sin ir al origin**.

## Definición

**Cache hit**: el objeto estaba cacheado y se devuelve al instante. **Cache miss**: hay que ir al origin (*origin fetch*). Más hits significan menos latencia para el usuario y menos carga en el origin. En [[CloudFront]] se mide con la métrica **CacheHitRate** de CloudWatch.

## Dónde aparece

- [[cloudfront-caching]] — cache key, TTL y policies
- [[CloudFront]] — Origin Shield y regional edge caches
- [[APIGateway]] — caching por stage (`CacheHitCount` / `CacheMissCount`)
- [[ElastiCache]] y [[caching-strategies]] — muchos usuarios con el mismo patrón → muchos hits y la base no crece

## Dato de examen

- "Cache hit ratio bajo" → achicar el **cache key** (no reenviar headers, cookies ni query strings innecesarios), **TTLs más largos**, **Origin Shield**.

## Ver también

[[ttl]] · [[edge-location]]
