---
title: Long polling
category: glossary
tags: [sqs, polling, costos, mensajeria]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.15 SQS — Standard vs FIFO, polling y seguridad.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.13 SQS — Arquitectura y visibility timeout.md"]
updated: 2026-11-16
---

# Long polling

> **En una línea:** un `ReceiveMessage` que **espera hasta 20 segundos** a que lleguen mensajes, en vez de volver vacío de inmediato.

## Definición

SQS factura **por request**. Con **short polling** (el default), un request a una cola vacía vuelve al instante con cero mensajes, y se paga igual. Con **long polling** (`WaitTimeSeconds` de 1 a **20**, por request, o `ReceiveMessageWaitTimeSeconds` en la cola), el request espera a que haya mensajes. Resultado: menos requests vacíos, **menos costo** y menos latencia. Es la forma **recomendada** de sondear SQS.

## Dónde aparece

- [[SQS]] — short vs long polling, y facturación (cada 64 KB = 1 request)

## Dato de examen

- "Muchas respuestas vacías", "`NumberOfEmptyReceives` alto" o "costo alto de SQS" → **long polling** con `WaitTimeSeconds = 20`.

## Ver también

[[visibility-timeout]]
