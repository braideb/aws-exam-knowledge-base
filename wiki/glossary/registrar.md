---
title: Registrar (domain registrar)
category: glossary
tags: [dns, route53, dominios]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.14 Route 53 (R53) — Fundamentos.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.13 Interoperability.md"]
updated: 2026-10-18
---

# Registrar (domain registrar)

> **En una línea:** la empresa a la que le **comprás** el dominio y que lo registra en tu nombre ante el **registry** del TLD.

## Definición

El registrar cobra la registration fee (anual o trienal) y le pasa al [[registry]] el nombre y los **NS records** que apuntan a los name servers que hospedan la zona. [[Route53]] puede ser registrar, **DNS hosting**, o ambos. Son funciones separadas: podés registrar en GoDaddy y hospedar en R53, o al revés.

## Dónde aparece

- [[Route53]] — registro de dominios e interoperabilidad

## Dato de examen

- Dominio registrado afuera y zona en R53 → **cambiar los NS en el registrar externo** por los 4 name servers que asignó R53.
- No confundir con **registrant** (vos, el dueño) ni con **registry** (quien administra el TLD).

## Ver también

[[registry]] · [[zone-apex]]
