---
title: Amazon ElastiCache
category: service
tags: [elasticache, redis, valkey, memcached, caching, sessions, in-memory, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.19 ElastiCache — Redis vs Memcached.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.21 Extra para el DVA.md"]
updated: 2026-10-26
---

# Amazon ElastiCache

> **Hub.** Los clusters densos tienen página propia:
> - [[caching-strategies]]: lazy loading, write-through, TTL, eviction y sesiones.
> - [[redis-vs-memcached]]: los dos motores.
> - [[dax-vs-elasticache]]: cuándo la caché propia de [[DynamoDB]] y cuándo ElastiCache.

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 18) y de sus agregados DVA. Valkey (oct. 2024), ElastiCache Serverless (nov. 2023) y la autenticación con IAM vienen de las notas.

## ¿Qué es?

Una **base de datos en memoria administrada**, con dos motores: **Redis** (hoy "Redis OSS", y su fork **Valkey**, más barato y compatible) y **Memcached**. La memoria es **órdenes de magnitud más rápida** que el disco de una base como [[RDS]], pero **no es persistente**: se usa para datos temporales.

> ⚠️ **Lo más importante para el examen: usar ElastiCache requiere cambios en el código.** La app tiene que buscar en la caché, ir a la base si no está, escribir en la caché e invalidar. Si el enunciado dice **"no se puede modificar la aplicación"**, ElastiCache casi seguro **no** es la respuesta.

## Casos de uso

- **Cargas *read-heavy*** (la palabra clave) o con requisitos de **baja latencia**.
- **Reducir la carga (y el costo) de la base**: las bases relacionales escalan mal y son caras por rendimiento; descargar lecturas a la caché es **costo-efectivo**.
- **Guardar sesiones** fuera de las instancias → app [[stateless]] → tolerancia a fallos detrás de un ALB y un ASG.
- Estructuras especiales con Redis: **rankings** (sorted sets), [[pub-sub|pub/sub]], contadores.

## Características clave

### Arquitectura de caché (el ejemplo del curso)

Catagram usa [[Aurora]] y se adaptó para ElastiCache. El primer acceso de Bob es un **cache miss** (va a la base, lento y caro) y la app **escribe el dato en la caché**; el siguiente es un **cache hit**. Con **muchos Bobs** que piden lo mismo, la mayor parte de la carga nueva la absorbe la caché sin crecer las lecturas a la base → se escala de forma mucho más barata ([[cache-hit-ratio]]).

![[Pasted image 20261025103947.png]]

Cómo programarlo → [[caching-strategies]].

### Datos de sesión

Catagram "extrema": ASG con 3 instancias detrás de un load balancer. Cada instancia guarda la sesión de Bob **en ElastiCache**; si una instancia muere, el LB lo manda a otra que **carga la sesión** de la caché y Bob no se entera. Alternativas: DynamoDB con TTL (serverless, persistente) o [[sticky-sessions]] (la vieja: si cae la instancia, se pierde la sesión).

![[Pasted image 20261025104817.png]]

### Motores

| | **Memcached** | **Redis / Valkey** |
|---|---|---|
| Estructuras | Strings | Listas, sets, **sorted sets**, hashes |
| Replicación / [[multi-az\|Multi-AZ]] | ❌ (solo sharding manual) | ✅ con failover automático |
| Backups y restore | ❌ | ✅ |
| Multi-threading | ✅ | ❌ (en la práctica) |
| Transacciones / pub/sub | ❌ | ✅ |

Detalle y escenarios → [[redis-vs-memcached]].

### Seguridad y despliegue

- Corre **dentro de una VPC** (como [[dax-vs-elasticache|DAX]]): security groups, cifrado en tránsito y en reposo, autenticación con **Redis AUTH** (token) o **IAM**.
- **ElastiCache Serverless**: sin elegir nodos ni tamaños, escala solo y se paga por uso.
- Más memoria o memoria más rápida = más ventaja; si hay muchas **evictions** (LRU), la caché quedó chica.

## Integración con otros servicios

- [[RDS]] / [[Aurora]] — el backend típico cuya carga de lectura se descarga.
- [[DynamoDB]] — cachear resultados agregados o calculados (para cachear items y queries, mejor DAX).
- [[ElasticBeanstalk]] — se puede crear como recurso extra con `.ebextensions` ([[elastic-beanstalk-customization]]).
- [[EC2]] / [[ECS]] / [[Lambda]] en VPC — los clientes.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Read-heavy, reducir costo y carga de la base" | **ElastiCache** |
| "No se puede modificar la aplicación" | **No** es ElastiCache |
| "Aplicación stateless y tolerante a fallos" | Sesiones en **ElastiCache** (o DynamoDB), no sticky sessions |
| "Cachear resultados de consultas a RDS o cálculos" | **ElastiCache** (no DAX) |
| "Multi-AZ, alta disponibilidad, no perder la caché" | **Redis** |
| "Ranking de jugadores" | **Redis** (sorted sets) |
| "Caché simple, multi-thread, lo más rápido sin importar perder datos" | **Memcached** |
| "Los datos de la caché nunca deben estar viejos" | **Write-through** (+ TTL) |

> 📖 Lectura profunda: [[18.18 ElastiCache — Teoría y arquitectura]] · [[18.19 ElastiCache — Redis vs Memcached]]

## Ver también

[[caching-strategies]] · [[redis-vs-memcached]] · [[dax-vs-elasticache]] · [[stateless]] · [[horizontal-vs-vertical-scaling]] · [[dva-development]]
