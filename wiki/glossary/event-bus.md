---
title: Event bus
category: glossary
tags: [eventbridge, event-driven, eventos, arquitectura]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.01 Event-Driven Architecture.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.10 CloudWatch Events y EventBridge.md"]
updated: 2026-11-16
---

# Event bus

> **En una línea:** el flujo central por el que pasan los eventos de una cuenta o una aplicación; las **reglas** los miran y entregan los que matchean a sus **targets**.

## Definición

Es la pieza central del **event router** de una arquitectura event-driven: los productores publican en el bus sin conocer a los consumidores. En [[EventBridge]], cada cuenta tiene un **default event bus** (eventos de los servicios de AWS), y se pueden crear **buses custom** (para tus aplicaciones) y de **partners SaaS**. Cada regla queda atada a un bus. CloudWatch Events tenía un único bus, implícito.

## Dónde aparece

- [[EventBridge]] — default y custom buses, reglas, cross-account
- [[event-driven-architecture]] — event router y bus
- [[sqs-vs-kinesis]] — bus vs cola vs topic vs stream

## Dato de examen

- Para mandar eventos a otra cuenta, el **bus destino** necesita una resource policy que permita `events:PutEvents`.

## Ver también

[[pub-sub]] · [[fanout]] · [[loose-coupling]]
