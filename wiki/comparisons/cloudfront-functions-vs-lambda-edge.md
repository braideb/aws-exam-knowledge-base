---
title: CloudFront Functions vs Lambda@Edge
category: comparison
tags: [cloudfront, lambda-edge, cloudfront-functions, edge, serverless]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.24 Lambda@Edge.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md"]
updated: 2026-10-18
---

# Comparativa: CloudFront Functions vs Lambda@Edge

Las dos ejecutan código en las [[edge-location|edge locations]] de [[CloudFront]] para modificar el tráfico entre viewer, edge y origin. **Lambda@Edge** sale del curso. La tabla con **CloudFront Functions** viene de los agregados DVA de las notas, sin contraste con doc oficial.

## Los 4 puntos de ejecución

| Trigger | Cuándo | Lambda@Edge | CloudFront Functions |
|---|---|---|---|
| **Viewer request** | Después de que el edge recibe el request | ✅ 128 MB · 5 s | ✅ |
| **Origin request** | Antes de reenviar al origin (solo en cache miss) | ✅ memoria de Lambda normal · 30 s | ❌ |
| **Origin response** | Después de recibir la respuesta del origin | ✅ memoria normal · 30 s | ❌ |
| **Viewer response** | Antes de devolver al viewer | ✅ 128 MB · 5 s | ✅ |

![[Pasted image 20261015232019.png]]

## Tabla comparativa

| Aspecto | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| Runtime | JavaScript | **Node.js y Python** |
| Triggers | Solo viewer request / viewer response | Los cuatro |
| Duración máxima | **< 1 ms** | 5 s (viewer) / 30 s (origin) |
| Memoria | 2 MB | 128 MB (viewer) / hasta el máximo de [[Lambda]] (origin) |
| Red y body | Sin red ni acceso al body | Puede llamar a otros servicios y leer el body |
| VPC / layers | — | **No** accede a VPC (corre en la zona pública); **no** soporta layers |
| Costo | Mucho más barato | Más caro |
| Casos típicos | Normalizar el cache key, redirects, reescribir URLs, manipular headers, validar tokens simples | Lógica pesada, llamar a otros servicios, A/B testing complejo, generar respuestas |

## Cuándo usar X vs Y

Casos de Lambda@Edge del curso:

| Caso | Trigger |
|---|---|
| **A/B testing** sin redirects ni cambio de URL | Viewer request |
| **Migración gradual** entre S3 origins (porcentaje creciente) **sin tocar la distribution** | Origin request |
| Variar el objeto según el **dispositivo** (DPI, tamaño) | Según el diseño |
| Variar el contenido por **país** | Origin request |

- Rápido, barato, trivial, en cada request → **CloudFront Functions**.
- Llamar a otro servicio, leer el body, más de 1 ms o lógica del lado del origin → **Lambda@Edge**.

## Trampa típica del examen

- *"Manipular headers o hacer redirects muy rápido y barato"* → **CloudFront Functions**.
- *"Llamar a otro servicio o lógica pesada en el edge"* → **Lambda@Edge**.
- **Despliegue de Lambda@Edge** (preguntado):
  - La función se crea en **us-east-1**.
  - Se asocia al behaviour con una **versión publicada**, no `$LATEST` ni un alias (ver [[lambda-versions-and-aliases]]).
  - El [[execution-role]] confía en `lambda.amazonaws.com` **y** en `edgelambda.amazonaws.com`.
- *"No encuentro los logs de mi Lambda@Edge en us-east-1"* → van a CloudWatch Logs en la **región más cercana a la edge location** donde corrió.
- *"Lambda@Edge que lea una base en una subnet privada"* → **no puede** (sin VPC).

## Lectura profunda

[[13.24 Lambda@Edge]]
