---
title: DAX vs ElastiCache
category: comparison
tags: [dax, elasticache, dynamodb, caching, write-through, item-cache, query-cache]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.15 DynamoDB Accelerator (DAX).md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.21 Extra para el DVA.md"]
updated: 2026-10-26
---

# DAX vs ElastiCache

Dos cachés en memoria con propósitos distintos: **DAX** está hecha para [[DynamoDB]] y no requiere programar la caché; **[[ElastiCache]]** cachea cualquier cosa, pero la lógica la escribís vos.

> ⚠️ La arquitectura de DAX es del curso. Los detalles de TTL, consistencia, puertos y la tabla DAX vs ElastiCache son **agregados DVA**, sin clippings oficiales.

## Tabla comparativa

| Criterio | **DAX** (DynamoDB Accelerator) | **ElastiCache** |
|---|---|---|
| **Para qué** | **Solo** cachear lecturas de DynamoDB | **Cualquier dato**: resultados de RDS, cálculos, sesiones, rankings |
| **Cambios en el código** | **Mínimos**: cambiar el cliente DynamoDB por el cliente DAX (API compatible) | **Hay que programar** la lógica de caché ([[caching-strategies]]) |
| **Qué cachea** | Items (`GetItem`/`BatchGetItem`) y resultados de `Query`/`Scan` | Lo que la aplicación decida guardar |
| **Latencia** | **Microsegundos** en hit (~400 µs); ms de un dígito en miss | Sub-milisegundo |
| **Escrituras** | **[[write-through]]** integrado | Lo implementa la app |
| **Red** | **Dentro de una VPC** | Dentro de una VPC |
| **Escenario típico** | Lecturas repetidas sobre DynamoDB con mínima latencia | Cachear consultas relacionales o datos calculados/agregados |

## Cómo funciona DAX

- **Caché genérica**: la app revisa la caché, ante un miss va a la base con **otro SDK** y escribe en la caché → la app maneja las dos. **DAX**: la app hace **una sola llamada** con el **DAX SDK**; si hay miss, DAX va a DynamoDB, guarda y devuelve. Para la app, **DAX y DynamoDB son lo mismo**.
- **Cluster en la VPC**, multi-AZ: un **nodo primario** (escrituras) que replica a **réplicas** (lecturas); si cae el primario, una réplica es elegida. Escala vertical y horizontal. Un **endpoint** del cluster balancea entre nodos (como RDS).
- **Dos cachés**: **item cache** (`GetItem`/`BatchGetItem`) y **query cache** (`Query`/`Scan`, indexada por **los parámetros** de la consulta).
- **Write-through**: escribir por DAX escribe en DynamoDB y después en la caché.

![[Pasted image 20261024001237.png]]

### Detalles que se preguntan

- Item cache y query cache tienen **TTL propio, default 5 minutos**.
- **DAX solo cachea lecturas eventualmente consistentes.** Una [[strong-consistency|strongly consistent]] **pasa directo** a DynamoDB.
- Escribir por DAX actualiza la **item cache, no la query cache** → un Query cacheado puede devolver datos viejos hasta el TTL.
- Escribir **directo a DynamoDB** (sin DAX) **no actualiza** nada en DAX.
- Puerto **8111** (o **9111** con TLS) → abrirlo en el security group. DAX accede a DynamoDB con **su propio IAM role**; la app necesita permisos `dax:*` (ej. `dax:GetItem`).
- DynamoDB es público; **DAX no**: la app que lo usa **tiene que estar en la VPC**.

## Cuándo usar X vs Y

| Escenario | Respuesta |
|---|---|
| "Lecturas repetidas sobre DynamoDB en **microsegundos**, con **mínimos cambios** de código" | **DAX** |
| Mucha lectura sobre las mismas claves, picos de temporada, RCU aprovisionadas carísimas | **DAX** |
| "Cachear resultados de consultas a **RDS** o cálculos" | **ElastiCache** |
| Cachear el **resultado de una agregación** hecha sobre datos de DynamoDB | **ElastiCache** (DAX cachea items y queries, no cálculos tuyos) |
| Guardar **sesiones** de usuario | **ElastiCache** (o DynamoDB con TTL) |

## Trampa típica del examen

- **DAX no ayuda** con cargas de mucha **escritura**, con lecturas **strongly consistent** ni con datos que **casi nunca se repiten**.
- **"No se puede modificar la aplicación"**: ElastiCache queda descartada (exige código de caché); DAX solo requiere cambiar el cliente.
- **"La app corre fuera de la VPC (Lambda sin VPC, on-premises por internet)"** → no puede llegar a DAX.

> 📖 Lectura profunda: [[18.15 DynamoDB Accelerator (DAX)]] · [[18.18 ElastiCache — Teoría y arquitectura]]
