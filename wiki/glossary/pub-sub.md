---
title: Pub/sub (publish/subscribe)
category: glossary
tags: [sns, mensajeria, event-driven, arquitectura]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.11 SNS — Arquitectura.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.31 Comparativa - SQS vs Kinesis.md"]
updated: 2026-11-16
---

# Pub/sub (publish/subscribe)

> **En una línea:** modelo de mensajería en el que un **publisher** manda a un **topic** sin conocer a los receptores, y el sistema **empuja** una copia a cada **subscriber**.

## Definición

El publisher y los subscribers no se conocen: sumar un consumidor es sumar una suscripción. Es **push**, a diferencia de una cola, donde el consumidor sondea (pull) y cada mensaje lo procesa **uno solo**. En AWS, el pub/sub por excelencia es **SNS**. EventBridge es pub/sub con **ruteo por reglas**.

## Dónde aparece

- [[SNS]] — topics, publishers, subscribers y filter policies
- [[sqs-vs-kinesis]] — pub/sub vs cola vs bus vs stream

## Dato de examen

- Pub/sub **no persiste**: si un subscriber necesita procesar a su ritmo o reintentar, se pone **una cola [[SQS]]** como subscriber ([[fanout]]).

## Ver también

[[fanout]] · [[event-bus]] · [[loose-coupling]]
