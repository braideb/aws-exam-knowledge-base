---
title: TTL (Time To Live)
category: glossary
tags: [dns, route53, cache, records]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.15 DNS Record Types.md", "raw/doc oficial/Choosing between alias and non-alias records - Amazon Route 53.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.16 TTL and Invalidations.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.17 Time to Live (TTL).md"]
updated: 2026-10-26
---

# TTL — Time To Live

> **En una línea:** cuántos segundos puede **cachearse** un record DNS antes de volver a consultarlo.

## Definición

Valor en segundos que acompaña a cada record. Mientras no expire, los resolvers responden desde su cache con una respuesta **non-authoritative**; solo al vencer vuelven a preguntarle al name server de la zona (respuesta **authoritative**).

Trade-off: TTL **alto** = menos consultas y más barato, pero los cambios tardan en verse. TTL **bajo** = cambios casi inmediatos, más consultas y más costo.

La misma idea, "esto vence después de X", se repite fuera de DNS: en las cachés (CloudFront, [[APIGateway|API Gateway]], [[ElastiCache]], DAX) es cuánto puede servirse una entrada antes de volver al origen, y en **[[DynamoDB]]** es un atributo con la fecha de vencimiento de cada **item**, que el servicio borra solo.

## Dónde aparece

- [[Route53]] — sección TTL y caching
- [[alias-vs-cname]] — los ALIAS **no permiten TTL configurable** (lo maneja AWS)
- [[cloudfront-caching]] — default/min/max TTL y headers `Cache-Control`/`Expires` en CloudFront
- [[DynamoDB]] — TTL de items: atributo Number en segundos desde el epoch, borrado gratis y no inmediato
- [[caching-strategies]] — TTL de las entradas de caché (ElastiCache, DAX, caching de API Gateway)
- También en: [[failover]] · [[zone-apex]] · [[databases-cheat-sheet]] · [[ec2-cheat-sheet]] · [[RDS]]

## Dato de examen

- **Antes de migrar un dominio: bajar el TTL con días de anticipación** (para que expire el TTL viejo cacheado) y volver a subirlo tras estabilizar. Si el enunciado dice "cambié el record y algunos usuarios siguen yendo al servidor viejo", la causa es el TTL.
- TTL bajo (~60 s) también en registros de **[[failover]] de DR** ([[ha-ft-dr]]).

## Ver también

[[zone-apex]] · [[edge-location]] · [[eventual-consistency]]
