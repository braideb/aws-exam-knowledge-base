---
title: Soft limit
category: glossary
tags: [limites, service-quotas, cuotas]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.10 Throttling y límites.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.11 Global Secondary Indexes (GSI).md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.03 Conceptos y términos.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md"]
updated: 2026-10-26
---

# Soft limit

> **En una línea:** una cuota de AWS que **se puede ampliar** pidiéndola en **Service Quotas**; un *hard limit*, no.

## Definición

Muchos límites de AWS son valores por defecto de la cuenta y la región, no topes técnicos, y se amplían con Service Quotas (o un caso de soporte). La pregunta de examen suele ser si la solución es "pedir un aumento" (soft) o rediseñar (hard).

| Límite | Tipo |
|---|---|
| Concurrencia de [[Lambda]] por región (1.000) | Soft |
| Rate de [[APIGateway]] (10.000 rps) | Soft (el **burst de 5.000**, no) |
| GSI por tabla de [[DynamoDB]] (20) | Soft |
| Application versions de [[ElasticBeanstalk]] (1.000 por región) | Soft |
| Timeout de Lambda (15 min), item de DynamoDB (400 KB) | **Hard** |

## Dónde aparece

- [[APIGateway]] · [[lsi-vs-gsi]] · [[lambda-concurrency]] · [[ElasticBeanstalk]]

## Dato de examen

- Si el escenario choca con un límite **hard** (400 KB por item, 15 min de Lambda, los 29 s clásicos de API Gateway), la respuesta es **cambiar el diseño**, no pedir un aumento.

## Ver también

[[throttling]]
