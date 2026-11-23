---
title: Event-Driven Architecture
category: concept
tags: [event-driven, arquitectura, desacoplamiento, colas, microservicios, serverless, fanout, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.01 Event-Driven Architecture.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.14 SQS — Colas para desacoplar y escalar.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.12 SNS — Fanout y funcionalidades.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.20 Step Functions — Limitaciones de Lambda y state machines.md"]
updated: 2026-11-16
---

# Event-Driven Architecture

## Definición

Una arquitectura **event-driven** es una colección de **productores** de eventos (algo pasó: un click, una subida, un error) y **consumidores** que reaccionan a ellos. **Ninguno espera ni sondea**: los eventos se **entregan** al consumidor, que actúa y vuelve a reposo. En su forma madura, **solo consume recursos mientras procesa eventos**. Por eso es la base de las arquitecturas [[serverless]].

## Cómo aplica en AWS

### La evolución que cuenta el curso (Catube)

| Etapa | Cómo se comunican los componentes | Problema |
|---|---|---|
| **Monolito** | Todo en un proceso | Falla, escala y **se factura junto**; solo escala verticalmente |
| **Tiers** | Cada tier llama al **endpoint** del siguiente | Siguen **acoplados**: escala independiente, pero solo vertical |
| **Tiers + load balancers internos** | Por un ELB entre tiers | Escalado horizontal y HA, pero la comunicación sigue siendo **síncrona**: el tier de procesamiento **no puede escalar a cero** |
| **Colas** ([[SQS]]) | El productor encola y se olvida | **Desacople** ([[loose-coupling]]) y **asincronía**: el worker pool escala por **longitud de la cola**, de 0 a N |
| **Microservicios** | Productores y consumidores de eventos | Con colas punto a punto se vuelve un enjambre de colas |
| **Event-driven** | Un **event router** con un **[[event-bus\|event bus]]** ([[EventBridge]]) | — |

![[Pasted image 20261113170303.png]]

### Las piezas de AWS

| Necesidad | Servicio |
|---|---|
| Desacoplar dos componentes, worker pool, buffer | [[SQS]] |
| Un evento → muchos consumidores (push) | [[SNS]] ([[fanout]]) |
| Ruteo por contenido, eventos de AWS/SaaS, schedules | [[EventBridge]] |
| Ingesta masiva con varios consumidores y replay | [[Kinesis]] |
| Orquestar pasos, esperas y reintentos | [[StepFunctions]] |
| Ejecutar el código del consumidor | [[Lambda]] |
| Reaccionar a cambios de datos | [[dynamodb-streams]], S3 Event Notifications |

## Patrones comunes

```
Fanout (un upload → varios trabajos independientes)
S3 ──evento──► SNS topic ──┬──► cola 480p  ──► ASG/Lambda (escala por backlog)
                           ├──► cola 720p  ──► ASG/Lambda
                           └──► cola 1080p ──► ASG/Lambda

Worker pool que escala a cero
Web tier ──SendMessage──► SQS ──poll──► ASG (min 0, desired = f(ApproximateNumberOfMessagesVisible))
```

- **Coreografía vs orquestación:** en la **coreografía**, cada servicio reacciona a eventos de los demás (SNS/EventBridge) y nadie tiene la vista completa. En la **orquestación**, un coordinador ([[StepFunctions]]) llama a cada paso, conserva el estado y maneja errores. Flujos largos, con decisiones o compensación → orquestación.
- **Sync → async** para lo que no entra en un request: API Gateway encola en SQS o inicia una state machine y devuelve un 202.
- Todo consumidor de un sistema [[at-least-once-delivery|at-least-once]] tiene que ser **[[idempotency|idempotente]]**.

## Preguntas de examen frecuentes

- *"Desacoplar el front del procesamiento para que un pico no lo tire"* → **SQS** entre los tiers.
- *"Que el procesamiento escale a cero cuando no hay trabajo"* → cola + ASG o Lambda que escala por **backlog**.
- *"El mismo evento tiene que disparar varios procesos independientes"* → **SNS + SQS fanout** o EventBridge con varias reglas.
- *"Un flujo con pasos, esperas y manejo de errores que dura horas"* → **Step Functions**, no encadenar Lambdas.
- *"Reaccionar a un cambio de estado de un recurso de AWS"* → **EventBridge**.
- *"Recibo eventos duplicados"* → esperable en at-least-once: consumidor idempotente.

> 📖 Lectura profunda: [[19.01 Event-Driven Architecture]] · [[19.14 SQS — Colas para desacoplar y escalar]]

## Ver también

[[SQS]] · [[SNS]] · [[EventBridge]] · [[Kinesis]] · [[StepFunctions]] · [[sqs-vs-kinesis]] · [[loose-coupling]] · [[horizontal-vs-vertical-scaling]] · [[dva-development]]
