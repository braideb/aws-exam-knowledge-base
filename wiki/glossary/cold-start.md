---
title: Cold start
category: glossary
tags: [lambda, serverless, performance, latencia]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.09 Lambda — Cold start, warm start y concurrencia.md"]
updated: 2026-11-16
---

# Cold start

> **En una línea:** la primera invocación que tiene que **crear el execution environment** (INIT) antes de correr el handler, y por eso tarda más.

## Definición

[[Lambda]] crea un entorno: descarga el código, arranca el runtime y corre el código fuera del handler. Recién después ejecuta el handler. Las invocaciones siguientes que reusan ese entorno son **warm starts** (solo el handler). Tras un rato sin uso, el entorno se apaga y la próxima vuelve a ser cold. En el log se ve como **Init Duration** en la línea REPORT.

## Dónde aparece

- [[lambda-concurrency]] — cómo reducirlos
- [[Lambda]] — ciclo de vida del execution environment

## Dato de examen

- "Tarda mucho al principio o en ráfagas" → **provisioned concurrency** (o **SnapStart**) + inicializar conexiones **fuera del handler**.
- Desde 2019, conectar la función a una VPC ya casi no suma al cold start ([[hyperplane-eni]]).

## Ver también

[[ephemeral-storage]] · [[throttling]]
