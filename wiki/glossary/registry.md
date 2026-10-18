---
title: Registry (domain registry)
category: glossary
tags: [dns, route53, dominios, tld]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.14 Route 53 (R53) — Fundamentos.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.13 Interoperability.md"]
updated: 2026-10-18
---

# Registry (domain registry)

> **En una línea:** la organización que **administra un TLD** (`.org`, `.com`) y su zone file maestro.

## Definición

Ejemplos: **PIR** para `.org`, **Verisign** para `.com`. Cuando registrás un dominio, el [[registrar]] le pide al registry que agregue en la zona del TLD los **NS records** del dominio: esa **delegación** vuelve autoritativos a tus name servers.

## Dónde aparece

- [[Route53]] — flujo de registro de un dominio

## Dato de examen

- Registry ≠ registrar ≠ registrant: el examen los usa para confundir.

## Ver también

[[registrar]]
