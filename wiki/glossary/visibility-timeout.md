---
title: Visibility timeout
category: glossary
tags: [sqs, mensajeria, reintentos, lambda]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.13 SQS — Arquitectura y visibility timeout.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.18 SQS Delay Queues.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md"]
updated: 2026-11-16
---

# Visibility timeout

> **En una línea:** el tiempo que un mensaje de SQS queda **oculto** después de que un consumidor lo recibe; si no se borra antes de que venza, **vuelve a la cola**.

## Definición

Al hacer `ReceiveMessage`, el mensaje no se borra: queda invisible para los demás consumidores durante el visibility timeout (**30 s** por defecto, de **0 a 12 h**; por cola, o por mensaje con `ChangeMessageVisibility`). Si el consumidor termina, lo borra con `DeleteMessage`. Si falla o se cae, el mensaje reaparece y otro lo procesa: es la **tolerancia a fallos** de SQS.

## Dónde aparece

- [[SQS]] — el ciclo receive → delete, y la comparación con las delay queues
- [[lambda-invocation-models]] — con un event source mapping, tiene que ser **≥ 6× el timeout de la función**
- [[sqs-standard-vs-fifo]] — en FIFO, un mensaje fallido bloquea su grupo hasta que vuelva o vaya a la DLQ
- [[ElasticBeanstalk]] — el worker tier tiene su propio visibility timeout

## Dato de examen

- "Mensajes procesados **dos veces**" → el visibility timeout es más corto que el procesamiento: subirlo, o extenderlo con `ChangeMessageVisibility`.
- No confundir con el **delay** (`DelaySeconds`): el delay oculta el mensaje **al llegar**, el visibility timeout **al recibirlo**.

## Ver también

[[dead-letter-queue]] · [[long-polling]] · [[idempotency]]
