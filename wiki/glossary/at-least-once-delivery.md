---
title: At-least-once delivery
category: glossary
tags: [mensajeria, sqs, sns, step-functions, idempotencia, semantica-de-entrega]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.15 SQS — Standard vs FIFO, polling y seguridad.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.16 Comparativa - SQS Standard vs FIFO.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.20 Step Functions — Limitaciones de Lambda y state machines.md"]
updated: 2026-11-16
---

# At-least-once delivery

> **En una línea:** el sistema garantiza que cada mensaje llega **una vez o más**: nunca se pierde, pero **puede duplicarse**.

## Definición

Es la semántica por defecto de casi toda la mensajería de AWS. Las tres garantías posibles:

| Semántica | Qué garantiza | Ejemplos |
|---|---|---|
| **At-most-once** | 0 o 1 vez (puede perderse) | Step Functions Express **síncrono** |
| **At-least-once** | 1 o más veces (puede duplicarse) | **SQS Standard**, Lambda asíncrona, Express asíncrono, S3 Event Notifications |
| **Exactly-once** | Exactamente 1 vez | **SQS FIFO** (processing, ventana de 5 min), Step Functions **Standard** |

## Dónde aparece

- [[sqs-standard-vs-fifo]] — Standard at-least-once vs FIFO exactly-once
- [[StepFunctions]] — Standard vs Express
- [[SQS]] · [[lambda-invocation-models]]

## Dato de examen

- At-least-once → el consumidor tiene que ser **[[idempotency|idempotente]]**. Que lleguen mensajes repetidos a una cola Standard es lo esperado, no un bug.

## Ver también

[[idempotency]] · [[visibility-timeout]]
