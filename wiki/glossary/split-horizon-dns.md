---
title: Split-horizon DNS (split-view)
category: glossary
tags: [dns, route53, private-hosted-zone, redes]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.03 R53 Private Hosted Zones.md"]
updated: 2026-10-18
---

# Split-horizon DNS (split-view)

> **En una línea:** el **mismo nombre de zona** responde **distinto** según quién pregunte: internet ve la zona pública, las VPCs internas ven la privada.

## Definición

En [[Route53]] se arma con una **public hosted zone** y una **private hosted zone** con el **mismo nombre** (ej. `animals4life.org`). La privada, asociada a las VPCs internas, suele ser un **superset** de la pública con los registros sensibles (ej. `accounting`). Desde internet esos registros no existen; desde las VPCs asociadas se resuelven todos.

## Dónde aparece

- [[Route53]] — hosted zones públicas y privadas

## Dato de examen

- "Mismo dominio para la intranet y el sitio público, con registros distintos" → **split-view** (public + private hosted zone con el mismo nombre).
- La VPC tiene que estar **asociada** a la private hosted zone y tener `enableDnsSupport` + `enableDnsHostnames`.

## Ver también

[[zone-apex]] · [[ttl]]
