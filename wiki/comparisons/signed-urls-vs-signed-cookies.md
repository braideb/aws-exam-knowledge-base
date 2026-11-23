---
title: Signed URLs vs Signed Cookies (y S3 presigned URLs)
category: comparison
tags: [cloudfront, signed-url, signed-cookie, presigned-url, s3, contenido-privado]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.21 Private Behaviours - Signed URLs y Cookies.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md", "raw/notas curso mejorado/04 S3/04.11 S3 Presigned URLs.md"]
updated: 2026-10-18
---

# Comparativa: CloudFront Signed URLs vs Signed Cookies (vs S3 Presigned URLs)

Un behaviour de [[CloudFront]] con un **signer** (trusted key group, o el legacy *trusted signer*) es **privado**: solo atiende requests que traen una signed URL o una signed cookie. Las dos se firman con la **private key** de tu app; la **public key** va en el key group.

## Tabla comparativa

| | **CloudFront Signed URL** | **CloudFront Signed Cookie** | **S3 [[presigned-url\|Presigned URL]]** |
|---|---|---|---|
| Alcance | **Un objeto** | **Muchos objetos** (una sección, un tipo de archivo) | Un objeto de S3 |
| ¿Cambia la URL? | Sí (lleva la firma) | **No** — las URLs de la app quedan iguales | Sí |
| Clientes sin cookies | ✅ Funciona | ❌ | ✅ |
| Quién firma | Tu app, con la private key del **trusted key group** | Igual | Una **identidad IAM** con sus credenciales |
| Por dónde pasa | CloudFront (cachea en el edge) | CloudFront | **Directo a S3** |
| Restricciones | Canned policy: solo vencimiento. Custom policy: inicio, fin, **rango de IP**, comodines en el path | Igual | Solo **vencimiento** |
| Uso típico | Un archivo premium puntual | Área de miembros, "todos los GIFs de gatos" | Acceso temporal a un objeto, **incluso para subirlo (PUT)** |

## Cuándo usar X vs Y

- **Un solo archivo**, o un cliente que **no soporta cookies** → **signed URL**.
- **Muchos archivos**, o hay que **mantener el formato de URL** de la app → **signed cookies**.
- Distribuir contenido privado **a escala, con caché** → CloudFront (URL o cookie). Acceso puntual **directo a S3**, o permitir un **upload** → **S3 presigned URL**.
- Criterio legacy que ya no aplica: las **RTMP distributions**, discontinuadas en 2020, no admitían cookies. Solo sirve para reconocer preguntas viejas.

Flujo típico del curso: login vía [[APIGateway|API Gateway]] + [[Lambda]] → una **Lambda de firma** genera la cookie → la app pide las imágenes con la cookie → CloudFront valida → origin fetch. La private key se guarda en [[SecretsManager]] y se usa el CloudFront signer del SDK.

> **Ojo:** el behaviour privado protege la **entrega**, pero el **origin también tiene que estar cerrado** (OAC/OAI). Si no, alguien puede ir directo al bucket.

## Trampa típica del examen

- *"Acceso temporal a un archivo premium"* → **signed URL**. *"A todos los archivos de una sección sin cambiar las URLs"* → **signed cookies**.
- *"Trusted signer"* en el enunciado → behaviour **privado** (método legacy con la CloudFront key del **root**). Lo moderno son los **trusted key groups**, que no necesitan root.
- Confundir **signed** (CloudFront, key pair propio) con **presigned** (S3, credenciales IAM): la presigned no restringe por IP ni pasa por el CDN.
- *"Restringir además por IP y fecha de inicio"* → **custom policy** (la canned solo pone vencimiento).

> 📖 Lectura profunda: [[13.21 Private Behaviours - Signed URLs y Cookies]] · [[04.11 S3 Presigned URLs]]
