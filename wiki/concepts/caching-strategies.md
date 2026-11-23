---
title: Estrategias de caché
category: concept
tags: [caching, lazy-loading, cache-aside, write-through, ttl, eviction, elasticache, sesiones]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.18 ElastiCache — Teoría y arquitectura.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.15 DynamoDB Accelerator (DAX).md"]
updated: 2026-10-26
---

# Estrategias de caché

> ⚠️ **Material DVA agregado a las notas** ("muy preguntado en el DVA"), no transcripción de la clase. Sin clippings oficiales.

## Definición

Una caché en memoria no se llena sola: con [[ElastiCache]] **la aplicación decide** cuándo leer de la caché, cuándo ir a la base y cuándo escribir o invalidar. El examen pregunta **cómo programarla**: qué estrategia usar y qué trade-off trae cada una.

## Cómo aplica en AWS

| Estrategia | Cómo funciona | Ventajas | Desventajas |
|---|---|---|---|
| **[[lazy-loading\|Lazy loading]]** (*cache-aside*) | Leer de la caché; si no está (**miss**), leer de la base y **guardar** en la caché | Solo se cachea lo que se pide; si la caché falla, la app sigue funcionando (va a la base) | **El primer acceso siempre es lento**; los datos pueden quedar **viejos** |
| **[[write-through\|Write-through]]** | Cada escritura en la base **también** escribe en la caché | Los datos de la caché **nunca están viejos** | Cada escritura cuesta más; se cachean datos que **quizás nunca se lean** |
| **[[ttl\|TTL]]** | Cada entrada **vence** después de un tiempo | Acota cuánto puede estar viejo un dato y libera memoria | Hay que elegir bien el tiempo |

> **En la práctica se combinan: lazy loading + write-through, siempre con TTL.**

```python
def get_user(user_id):
    user = cache.get(user_id)              # 1. buscar en la caché
    if user is None:                       # cache miss
        user = db.get_user(user_id)        # 2. leer de la base
        cache.set(user_id, user, ex=300)   # 3. guardar con TTL de 5 minutos
    return user

def save_user(user):
    db.save_user(user)                     # write-through: escribir en la base...
    cache.set(user.id, user, ex=300)       # ...y también en la caché
```

**Eviction:** cuando la memoria se llena, ElastiCache saca los datos **menos usados** (normalmente **LRU**). Muchas evictions = caché chica → más memoria o más nodos.

## Patrones comunes

| Patrón | Diseño |
|---|---|
| **Descargar lecturas de una base relacional** | Lazy loading + TTL frente a [[RDS]]/[[Aurora]]: muchos usuarios con el mismo patrón → muchos hits, la base no crece ([[cache-hit-ratio]]) |
| **Sesiones off-host** | La sesión vive en ElastiCache (o [[DynamoDB]] con TTL); las instancias son [[stateless]] y el LB puede mandar al usuario a cualquiera |
| **Caché integrada en DynamoDB** | **DAX**: write-through y lazy loading los hace el servicio, sin código de caché ([[dax-vs-elasticache]]) |
| **Caché en el borde / en la API** | CloudFront ([[cloudfront-caching]]) y el caching por stage de [[APIGateway]], con TTL y cache keys |

## Preguntas de examen frecuentes

- **"Los datos de la caché tienen que estar siempre actualizados"** → **write-through** (+ TTL para limpiar lo que no se lee).
- **"Solo cachear lo que realmente se pide / la app debe seguir andando si la caché cae"** → **lazy loading**.
- **"La caché tiene datos viejos"** → bajar el **TTL** o sumar write-through.
- **"Muchas evictions"** → agrandar la caché.
- **"Sticky sessions vs caché de sesiones"** → para tolerancia a fallos, **sesiones en ElastiCache/DynamoDB**; las [[sticky-sessions]] pierden la sesión si cae la instancia.

> 📖 Lectura profunda: [[18.18 ElastiCache — Teoría y arquitectura]]
