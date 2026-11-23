---
title: Loose coupling (desacoplamiento)
category: glossary
tags: [arquitectura, event-driven, sqs, microservicios]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.01 Event-Driven Architecture.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.14 SQS — Colas para desacoplar y escalar.md"]
updated: 2026-11-16
---

# Loose coupling (desacoplamiento)

> **En una línea:** que un componente **no necesite conocer ni esperar** a otro para hacer su parte, porque se comunican por un intermediario (cola, topic, bus) y no por un endpoint directo.

## Definición

En una arquitectura **acoplada** (*tight coupling*), el tier A llama de forma **síncrona** al tier B: si B se cae o se pone lento, A también, y B no puede escalar a cero. **Desacoplados**, A deja el trabajo en una cola y sigue; B lo toma cuando puede. Cada uno **falla, escala y se despliega por separado**. El costo es que la comunicación pasa a ser **asíncrona** y hay que tolerar duplicados ([[idempotency]]).

## Dónde aparece

- [[event-driven-architecture]] — de monolito a tiers, colas y eventos
- [[SQS]] — la pieza clásica de desacople
- [[SNS]], [[EventBridge]] — desacoplan un productor de N consumidores

## Dato de examen

- "Desacoplar", "que un pico en el front no tire el procesamiento" o "que el procesamiento escale por su cuenta" → **SQS** entre los componentes.

## Ver también

[[pub-sub]] · [[fanout]] · [[stateless]]
