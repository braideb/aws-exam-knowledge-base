---
title: Redis vs Memcached (ElastiCache)
category: comparison
tags: [elasticache, redis, valkey, memcached, multi-az, backups, sorted-sets]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.19 ElastiCache — Redis vs Memcached.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md"]
updated: 2026-10-26
---

# Redis vs Memcached (ElastiCache)

Los dos motores de [[ElastiCache]] dan acceso **sub-milisegundo** y soportan cualquier lenguaje. La diferencia está en lo que hacen **además** de cachear. **Valkey** (fork open source de Redis, desde oct. 2024) se comporta igual que Redis para el examen.

## Tabla comparativa

| Criterio | **Memcached** | **Redis (o Valkey)** |
|---|---|---|
| **Estructuras de datos** | Simples (strings) | **Avanzadas**: listas, sets, **sorted sets**, hashes, bit arrays |
| **Replicación y [[multi-az\|Multi-AZ]]** | ❌ | ✅ con **failover automático** (HA por diseño) |
| **Escalado** | **Sharding** manual entre nodos (no es replicación) | **Read replicas** y **cluster mode** (sharding) |
| **Persistencia y backups** | ❌ | ✅ snapshots y **restore** |
| **Multi-threading** | ✅ (aprovecha varios núcleos) | ❌ (en la práctica) |
| **Transacciones** (todo o nada) | ❌ | ✅ |
| **[[pub-sub\|Pub/sub]]** | ❌ | ✅ |
| **Escenario típico** | Caché simple, lo más rápido posible, sin importar perder los datos | Sesiones, **rankings**, alta disponibilidad, datos que no conviene perder |

![[Pasted image 20261025110140.png]]

## Cuándo usar X vs Y

| Si el enunciado dice… | Respuesta |
|---|---|
| Multi-AZ, alta disponibilidad, resiliencia | **Redis** |
| Recuperar la caché después de una falla **sin perder los datos** | **Redis** (backup/restore) |
| Ranking / leaderboard de un juego | **Redis** (sorted sets) |
| Varias operaciones **todo o nada**, consistencia más estricta | **Redis** (transacciones) |
| Escalar lecturas con réplicas | **Redis** |
| Caché simple de objetos, multi-thread, aprovechar muchos cores | **Memcached** |

## Trampa típica del examen

- **Varios nodos de Memcached no son replicación**: es particionar los datos a mano. Si cae un nodo, se pierde su parte.
- **"Persistencia" o "backup" en una caché** → solo Redis.
- Ninguno de los dos es la respuesta si **no se puede tocar el código** de la aplicación: ElastiCache exige programar la caché ([[caching-strategies]]).

📎 Precios y tipos de nodo: <https://aws.amazon.com/elasticache/pricing/>

> 📖 Lectura profunda: [[18.19 ElastiCache — Redis vs Memcached]]
