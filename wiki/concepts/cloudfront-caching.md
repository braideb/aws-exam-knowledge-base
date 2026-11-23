---
title: CloudFront Caching (TTL, invalidations y cache key)
category: concept
tags: [cloudfront, cache, ttl, invalidation, cache-key, cache-policy, performance]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.15 CloudFront Behaviours.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.16 TTL and Invalidations.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.18 Origin Types and Architecture.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.11 Caching.md"]
updated: 2026-10-26
---

# CloudFront Caching

> ⚠️ **Sin contraste con doc oficial:** sale del curso y de los agregados DVA de las notas (módulo 13). No hay clippings de caching de CloudFront en `raw/doc oficial/`.

## Definición

Cómo decide [[CloudFront]] **qué es "el mismo objeto"** (cache key), **cuánto tiempo** lo considera válido en el edge ([[ttl|TTL]]) y **cómo se lo expulsa antes de tiempo** (invalidations). La regla que ordena todo: cuantos más **cache hits**, menos carga en el origin y mejor experiencia. El objetivo es subir el [[cache-hit-ratio|cache hit ratio]].

## Cómo aplica en AWS

### Ciclo de vida de un objeto en el edge

1. Primer request → **origin fetch** → se cachea → respuesta.
2. Si el objeto **cambia en el origin**, el edge **sigue sirviendo la copia vieja** mientras sea válida (el problema clásico).
3. Al vencer el TTL el objeto queda **stale**. El próximo request se reenvía al origin, que responde **304 Not Modified** (la copia sirve) o **200 OK** con la versión nueva.

![[Pasted image 20261012171452.png]]

### TTL

| Valor (en el behaviour) | Rol |
|---|---|
| **Default TTL** | **24 h** por defecto; aplica a objetos sin TTL propio |
| **Minimum TTL** / **Maximum TTL** | **Límites** para los TTL por objeto; solos no cachean nada |

El origin fija TTL por objeto con headers (en S3, como **metadata del objeto**):

| Header | Unidad | Matiz |
|---|---|---|
| `Cache-Control: max-age` | segundos | Lo respetan CloudFront **y el navegador** |
| `Cache-Control: s-maxage` | segundos | Solo **cachés compartidas** (CloudFront); si están ambos, CloudFront usa `s-maxage` |
| `Expires` | fecha y hora | Vencimiento absoluto |

- Si el valor por objeto queda **fuera de [min, max]**, se recorta al límite.
- `no-store` / `no-cache` / `private` se respetan **solo si el minimum TTL es 0**. Con un mínimo mayor, CloudFront igual cachea ese mínimo.
- Los **errores 4xx/5xx también se cachean** (por defecto **10 s**, error caching minimum TTL). Se pueden configurar **custom error pages**.

### Invalidations

Expiran **ya**, en **todas las edge locations**, los objetos que coinciden con un path. No son instantáneas.

| Patrón | Invalida |
|---|---|
| `/images/whiskers1.jpg` | Un objeto |
| `/images/whiskers*` | Los que empiezan así |
| `/images/*` | Toda la carpeta |
| `/*` | Todo lo cacheado |

- **Costo:** las primeras **1.000 rutas/mes gratis**; después, **por ruta**. Un comodín como `/images/*` **cuenta como una ruta** aunque invalide miles.
- Se piensan para **corregir errores**, no como mecanismo de deploy habitual.

```bash
aws cloudfront create-invalidation --distribution-id EDFDVBD6EXAMPLE --paths "/images/*"
```

**Versioned file names** (`whiskers1_v2.jpg`, `app.3f9a1c.js`) son la alternativa preferida:

- El navegador no puede usar una copia vieja porque el nombre cambió.
- Los logs son exactos.
- Conservás todas las versiones y podés volver atrás.
- **No pagás invalidations.**

> ⚠️ No confundir **versioned file names** con **S3 Object Versioning**: son cosas distintas.

### Cache key y policies

El **cache key** decide si dos requests piden lo mismo. Por defecto es la **URL** (host + path). Cada header, cookie o query string que agregues **fragmenta** la caché: cada combinación se cachea aparte.

| Policy (por behaviour) | Qué define |
|---|---|
| **Cache policy** | Qué headers/cookies/query strings forman el cache key + TTL min/default/max |
| **Origin request policy** | Qué se **reenvía al origin sin entrar al cache key** (un header que el origin necesita pero no cambia la respuesta) |
| **Response headers policy** | Headers agregados a la respuesta: CORS, HSTS y otros de seguridad |

## Patrones comunes

```
Deploy de un front estático (CI/CD)
  assets con hash en el nombre (app.3f9a1c.js) + TTL largo
  index.html (nombre fijo) ── invalidation solo de /index.html
```

| Síntoma | Palanca |
|---|---|
| Cache hit ratio bajo | Achicar el cache key (no reenviar headers/cookies/query strings innecesarios), TTLs más largos, **Origin Shield** |
| "Siguen viendo la versión vieja" | Invalidation (rápido, puntual) o, mejor a largo plazo, nombres versionados |
| CloudFront 1 día, navegador 60 s | `s-maxage=86400` + `max-age=60` |
| El origin manda `no-cache` y CloudFront igual cachea | Minimum TTL > 0 en el behaviour |

## Preguntas de examen frecuentes

- *"Actualicé un archivo en S3 y los usuarios ven el viejo"* → **invalidation**; si pasa en cada deploy → **versioned file names**.
- *"Bajar el costo de invalidations frecuentes"* → nombres versionados; o comodines (un path = una ruta facturada).
- *"Cache hit ratio bajo"* → revisar la **cache policy**; métrica **CacheHitRate** en CloudWatch.
- *"El origin necesita un header que no cambia la respuesta"* → **origin request policy**, no meterlo en el cache key.
- *"Agregar CORS o HSTS sin tocar el origin"* → **response headers policy**.
- *"¿Qué TTL usa un objeto sin headers?"* → el **default TTL** del behaviour (24 h si no se cambió).

## Demos del curso

- [Behaviours](https://learn.cantrill.io/courses/1101194/lectures/27887477) *(muestra datos importantes de TTL y caching)*

> 📖 Lectura profunda: [[13.15 CloudFront Behaviours]] · [[13.16 TTL and Invalidations]]

## Ver también

[[CloudFront]] · [[ttl]] · [[cache-hit-ratio]] · [[edge-location]] · [[caching-strategies]] (caché en la aplicación) · [[APIGateway]] (caching por stage)
