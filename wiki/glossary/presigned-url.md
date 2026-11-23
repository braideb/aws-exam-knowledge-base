---
title: Presigned URL
category: glossary
tags: [s3, iam, temporary-credentials, seguridad]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/doc oficial/Download and upload objects with presigned URLs - Amazon Simple Storage Service.md", "raw/notas curso mejorado/04 S3/04.11 S3 Presigned URLs.md", "raw/notas curso mejorado/04 S3/04.10 S3 Replication.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.21 Private Behaviours - Signed URLs y Cookies.md"]
updated: 2026-10-26
---

# Presigned URL

> **En una línea:** una URL con la firma y las credenciales de quien la generó incluidas en la query string — quien la tiene puede acceder (o subir), sin sus propias credenciales, hasta que expire.

## Definición

Es la URL normal de un objeto S3 más query params con las credenciales del generador, un timestamp, la validez y una firma criptográfica [[sigv4|SigV4]]. El servicio recalcula la firma en cada uso: no se puede editar la URL para apuntar a otro objeto o extender su vida, y el generador no necesita estar online cuando se usa, porque toda la autorización viaja dentro de la URL. Sirve tanto para GET (descarga) como para PUT (upload directo al bucket, el patrón estándar de formularios de carga en apps [[serverless]]).

## Dónde aparece

- [[S3]] — sección completa "Presigned URLs": mecánica, expiraciones por origen, gotchas
- [[CloudFront]] — comparación con Signed URLs/Cookies (alcance: un objeto de S3 vs. contenido detrás del CDN)
- [[IAM]], [[temporary-credentials]] — por qué no conviene generarlas con credenciales de un rol
- [[wiki/services/CloudFormation]], [[cfn-init-and-signals]] — la **ResponseURL** de un custom resource y el **WaitHandle** son URLs prefirmadas
- [[dva-development]] — dominio 1 del examen DVA-C02
- [[signed-urls-vs-signed-cookies]] — contraste con las signed URLs/cookies de CloudFront
- [[APIGateway]] y [[api-gateway-integrations]] — archivos de más de 10 MB: la API devuelve una presigned URL

## Dato de examen

- La vida real de una presigned URL generada desde un rol ([[Lambda]], EC2 instance role) es **el menor** entre su propia expiración y la de las credenciales que la firmaron — con roles de ~1h, "se vencen antes de tiempo" aunque se pidió más tiempo.
- Expiración máxima según quién la genera: consola 1 min–12h; CLI/SDK hasta 7 días; con credenciales de instance role ~6h; con AssumeRole ~1h.

## Ver también

[[S3]] · [[temporary-credentials]] · [[multipart-upload]]
