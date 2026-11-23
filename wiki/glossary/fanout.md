---
title: Fanout
category: glossary
tags: [sns, sqs, mensajeria, event-driven, arquitectura]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.12 SNS — Fanout y funcionalidades.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.14 SQS — Colas para desacoplar y escalar.md"]
updated: 2026-11-16
---

# Fanout

> **En una línea:** publicar **un** mensaje y que llegue **a varios** consumidores independientes; típicamente, un topic de SNS con varias colas SQS suscriptas.

## Definición

Cada cola recibe su copia, tiene su propio worker pool y escala sola, así que un mismo evento dispara **varios trabajos aislados** (por ejemplo, transcodificar a 480p, 720p y 1080p). Es la forma clásica de convertir el **único evento** de un upload a S3 en N procesos. La alternativa es [[EventBridge]] con varias reglas sobre el mismo evento. Un FIFO topic que entrega a colas FIFO da fanout **ordenado**.

## Dónde aparece

- [[SNS]] — fanout SNS → SQS, permisos y raw delivery
- [[SQS]] — una cola por consumidor
- [[event-driven-architecture]] — el patrón, con diagrama
- [[sqs-vs-kinesis]] — SNS en la tabla de los cuatro servicios

## Dato de examen

- "El fanout está configurado pero las colas no reciben nada" → falta la **queue policy** que permite `sqs:SendMessage` a `sns.amazonaws.com` (con el `aws:SourceArn` del topic), o los permisos de la clave KMS de la cola.
- No confundir con el **enhanced fan-out** de Kinesis, que es otra cosa: throughput de lectura dedicado por consumidor ([[Kinesis]]).

## Ver también

[[pub-sub]] · [[loose-coupling]]
