---
title: Dead-letter queue (DLQ)
category: glossary
tags: [lambda, sqs, sns, mensajeria, errores]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.03 Lambda Aliases.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.03 Conceptos y términos.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.19 SQS Dead-Letter Queues.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.06 Lambda — Invocación sincrónica y asincrónica.md"]
updated: 2026-11-16
---

# Dead-letter queue (DLQ)

> **En una línea:** el lugar (una cola SQS o un topic SNS) donde terminan los mensajes o eventos que **fallaron todos sus reintentos**, para analizarlos después.

## Definición

En [[Lambda]] asíncrono, un evento que agota los reintentos (2 extra por defecto) se puede mandar a una DLQ. En SQS, la DLQ es una **propiedad de la cola** (redrive policy), no de la función que la consume.

## Dónde aparece

- [[lambda-invocation-models]] — DLQ vs Destinations
- [[lambda-versions-and-aliases]] — un weighted alias exige la misma DLQ en ambas versiones
- [[ElasticBeanstalk]] — el worker tier trae DLQ habilitada en la cola autogenerada (*Max retries*)
- [[SQS]] — redrive policy con `maxReceiveCount`, redrive to source y la trampa de la retención (el enqueue timestamp no se reinicia)
- [[SNS]] — DLQ por suscripción (`RedrivePolicy`)
- [[EventBridge]] — DLQ por target para lo que no se pudo entregar

## Dato de examen

- **Lambda Destinations** es la opción moderna: on-success **y** on-failure, con más contexto. La DLQ **solo captura fallas**.
- Con un [[event-source-mapping|event source mapping]] de SQS, la DLQ se configura **en la cola**.

## Ver también

[[idempotency]]
