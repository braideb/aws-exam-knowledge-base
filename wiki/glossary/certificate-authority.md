---
title: Certificate Authority (CA)
category: glossary
tags: [tls, https, certificados, acm, seguridad]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.17 CloudFront and SSL-TLS.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.19 AWS Certificate Manager (ACM).md"]
updated: 2026-10-18
---

# Certificate Authority (CA)

> **En una línea:** la entidad que **firma** certificados; un certificado vale porque lo firmó una CA en la que el navegador confía.

## Definición

Un certificado dice "este servidor es `catagram.io`" e incluye su clave pública, pero lo que le da valor es **quién lo firma**. Navegadores y sistemas operativos traen una lista de **CAs confiables** (DigiCert, Comodo, Symantec, ACM…). Esas CAs pueden avalar a otras: es la **chain of trust**.

| Tipo | Quién confía |
|---|---|
| **CA pública** | Cualquier navegador/dispositivo |
| **CA privada** (AWS Private CA) | Solo los clientes configurados para confiar en ella (tu organización) |
| **Self-signed** | Nadie de afuera: cifra igual, pero no prueba identidad |

## Dónde aparece

- [[ACM]] — CA pública; la privada es AWS Private CA
- [[CloudFront]] — viewer y origin protocol exigen certificados públicos válidos

## Dato de examen

- "Certificado **self-signed** en CloudFront o en su origin" → **no funciona**; en el origin produce **502 Bad Gateway**.

## Ver también

[[sni]]
