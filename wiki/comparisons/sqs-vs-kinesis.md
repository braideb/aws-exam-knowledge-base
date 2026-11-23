---
title: SQS vs Kinesis (y SNS y EventBridge)
category: comparison
tags: [sqs, kinesis, sns, eventbridge, mensajeria, streaming, desacoplamiento]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.31 Comparativa - SQS vs Kinesis.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.30 Kinesis Data Streams.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.13 SQS — Arquitectura y visibility timeout.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.11 SNS — Arquitectura.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.10 CloudWatch Events y EventBridge.md"]
updated: 2026-11-16
---

# SQS vs Kinesis (y SNS y EventBridge)

> **La lente del instructor:** ¿la pregunta es de **ingesta de datos**? → **Kinesis**. ¿Es de **worker pools, desacoplamiento o comunicación asíncrona**? → asumí **SQS** y cambiá solo con motivos de peso.

## Tabla comparativa: SQS vs Kinesis

| | **[[SQS]]** | **[[Kinesis]] Data Streams** |
|---|---|---|
| **Productores** | Uno o un grupo (por ejemplo, un web tier) | **Muchos**, a gran velocidad (miles de sensores, clickstreams) |
| **Consumidores** | Uno o un grupo (un worker tier) | **Varios**, cada uno a su ritmo |
| **Persistencia** | Temporal: el mensaje **se borra al procesarlo** | **Ventana móvil** de 24 h a 365 días: se puede **releer** |
| **Orden** | Solo FIFO, por grupo | Por **shard** (partition key) |
| **Escala** | Automática (Standard casi ilimitada) | Por **[[shard\|shards]]** (o on-demand) |
| **Para qué** | **Desacoplar** y comunicación asíncrona | **Ingesta, análisis, monitoreo, clickstreams** |

![[Pasted image 20261115214530.png]]

## Los cuatro servicios de mensajería y streaming

| | **SQS** | **[[SNS]]** | **[[EventBridge]]** | **Kinesis Data Streams** |
|---|---|---|---|---|
| **Modelo** | Cola: el consumidor sondea (pull) | [[pub-sub\|Pub/sub]]: push a suscriptores | **[[event-bus\|Bus de eventos]]** con reglas: push a targets | Stream: pull, varios consumidores |
| **Persistencia** | Hasta 14 días; se borra al procesar | No guarda mensajes | Archive opcional para replay | 24 h a 365 días; se relee |
| **Orden** | Solo FIFO (por grupo) | Solo FIFO topics | No garantizado | Por shard |
| **Consumidores** | Uno o un grupo por cola | Muchos suscriptores | Hasta 5 targets por regla, muchas reglas | Muchos, cada uno a su ritmo |
| **Caso típico** | Desacoplar, worker pools | Notificaciones y [[fanout]] | Ruteo por contenido, eventos de AWS y SaaS, schedules | Ingesta masiva y análisis en tiempo real |

## Cuándo usar X vs Y

- **Un consumidor procesa cada mensaje una vez y lo descarta** → SQS.
- **Varios sistemas reciben una copia de cada evento**, sin replay → SNS (con SQS detrás si necesitan buffer).
- **Rutear por contenido**, reaccionar a cambios de recursos de AWS, integrar SaaS, programar tareas → EventBridge.
- **Mucho volumen, orden por clave, varios consumidores y releer** → Kinesis.

## Trampa típica del examen

- *"Miles de dispositivos IoT mandan telemetría que analizan varias aplicaciones"* → **Kinesis**, no SQS.
- *"Desacoplar el upload del procesamiento de videos"* → **SQS**.
- *"Procesar de nuevo los datos de las últimas 12 horas"* → **Kinesis** (o el archive de EventBridge). SQS ya los borró, y SNS no los guardó.
- *"Mandar el mismo mensaje a varias colas"* → **SNS fanout**, no un productor que escribe en N colas.
- *"Reaccionar a que una instancia EC2 se detuvo"* → **EventBridge**.

## Lectura profunda

[[19.31 Comparativa - SQS vs Kinesis]] · [[event-driven-architecture]] · [[kinesis-data-streams-vs-firehose]]
