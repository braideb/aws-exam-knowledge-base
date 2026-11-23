---
title: Amazon SNS
category: service
tags: [sns, pub-sub, mensajeria, fanout, notificaciones, filter-policy, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.11 SNS — Arquitectura.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.12 SNS — Fanout y funcionalidades.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.14 SQS — Colas para desacoplar y escalar.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.16 Demostración - API Gateway integrations (Mock, Lambda y AWS Service).md"]
updated: 2026-11-16
---

# Amazon SNS (Simple Notification Service)

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 19) y de sus **agregados DVA**. No hay clippings de SNS. Dato reciente que conviene cruzar: mensajes de hasta **1 MiB** configurando `MaximumMessageSize` en el topic (sep. 2026); el clásico es **256 KB**.

## ¿Qué es?

Mensajería **[[pub-sub|pub/sub]]** administrada, durable y altamente disponible: un **publisher** manda un mensaje a un **topic** y SNS lo **empuja** (*push*) a **todos los subscribers**. Es un **servicio público** (endpoints públicos; desde una VPC hace falta salida o un VPC endpoint), **resiliente a nivel regional** (replica entre AZs). **No guarda mensajes**: si nadie los recibe, no hay replay.

## Casos de uso

- **Notificaciones** a personas: email, SMS, push móvil.
- **[[fanout|Fanout]]**: un evento → varias colas [[SQS]] que lo procesan cada una a su manera.
- Recibir avisos de servicios de AWS: alarmas de [[CloudWatch]], eventos de stacks de [[wiki/services/CloudFormation|CloudFormation]], escalado de ASGs, [[Lambda]] destinations.
- Desacoplar un productor de **N** consumidores que no conoce.

## Características clave

### Topics, publishers y subscribers

- El **topic** es la entidad base: ahí se definen los **permisos** (topic policy) y casi toda la configuración.
- **Publishers**: APIs externas, CloudWatch, EC2, ASGs, CloudFormation, Lambda, tu código (`Publish`, o `PublishBatch` con hasta 10).
- **Subscribers**: HTTP/HTTPS, **Email** y Email-JSON, **SQS**, **Lambda**, Firehose, **SMS** y **push móvil**. Por defecto, **cada subscriber recibe todos los mensajes**.
- Con `MessageStructure = json` se manda un cuerpo distinto por protocolo (uno para email, otro para SMS).

![[Pasted image 20261115121352.png]]

### Filter policies

- Atributo **de la suscripción**: el subscriber solo recibe lo que matchea.
- `FilterPolicyScope = MessageAttributes` (default) filtra por los **message attributes** (hasta 10 por mensaje: String, String.Array, Number o Binary); `MessageBody` filtra por el contenido del payload.
- Usa los **mismos operadores que los patrones de [[EventBridge]]** (`numeric`, `prefix`, `anything-but`, `exists`…).

```json
{ "store": ["example_corp"], "price_usd": [{ "numeric": [">=", 100] }] }
```

### Fanout SNS → SQS

Un único mensaje al topic se copia a **cada cola** suscripta. Cada cola tiene su propio worker pool, que escala solo, y procesa una variante (por ejemplo, 480p / 720p / 1080p). Es la forma de convertir **un** evento de S3 en **varios** trabajos independientes ([[event-driven-architecture]]).

- **Permisos:** la **queue policy** de cada cola tiene que permitir `sqs:SendMessage` al principal `sns.amazonaws.com`, limitado con **`aws:SourceArn`** al ARN del topic. **Si falta, los mensajes no llegan** (pregunta clásica).
- Cola cifrada con una **customer managed key**: la key policy también tiene que permitirle a SNS `kms:GenerateDataKey` y `kms:Decrypt`. No sirve la clave administrada `aws/sqs`.
- **Raw message delivery** (`RawMessageDelivery = true`, para SQS, HTTP/S y Firehose): entrega el mensaje tal cual. Sin esa opción, el consumidor recibe el **sobre JSON de SNS** y tiene que sacar el campo `Message`.
- Cross-account: además hay que **confirmar la suscripción**.

![[Pasted image 20261115122203.png]]

### Entrega, reintentos y seguridad

- **Delivery status**: confirmación de entrega para HTTP/S, Lambda, SQS, Firehose, móviles y SMS, que se puede **loguear en CloudWatch Logs**.
- **Delivery retries**: a SQS, Lambda y Firehose los reintenta durante unos **23 días**. Para HTTP/S, la **delivery policy** es configurable.
- **DLQ por suscripción** (`RedrivePolicy`): lo que no se pudo entregar va a una cola SQS del mismo tipo que el topic ([[dead-letter-queue]]).
- **SSE** con [[KMS]] para lo que se persiste.
- **Topic policy** (resource policy): qué identidades o servicios pueden publicar y suscribirse, incluido [[cross-account]].
- **FIFO topics** (`.fifo`): orden por `MessageGroupId` y deduplicación de 5 minutos. Entregan a colas SQS FIFO (y Standard) → **fanout ordenado**.

### Tamaño de mensaje

- **256 KB** por defecto. Desde sep. 2026, hasta **1 MiB** con `MaximumMessageSize`, con hasta 100 suscripciones, todas de SQS, Lambda o Firehose.
- Más grande → **SNS Extended Client Library** (payload en S3, hasta 2 GB). Se factura cada fragmento de **64 KB**.

## Integración con otros servicios

- [[SQS]] — fanout y buffer para consumidores que no pueden recibir *push*.
- [[Lambda]] — subscriber (invocación **asíncrona**: la función necesita una **resource policy** para `sns.amazonaws.com`), destino de Lambda Destinations y DLQ de Lambda.
- [[CloudWatch]] — las alarmas notifican a un topic.
- [[S3]] — S3 Event Notifications → topic → fanout.
- [[APIGateway]] — integración directa de servicio (`Publish`), como en la demo de integraciones del módulo 16.
- [[StepFunctions]] — tarea `sns:publish` (por ejemplo, avisar una falla en un `Catch`).
- [[EventBridge]] — alternativa cuando hace falta ruteo por contenido con muchas reglas, archive o integraciones SaaS ([[sqs-vs-kinesis]]).

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Un mismo evento tiene que llegar a varios consumidores independientes" | **SNS + SQS fanout** (o EventBridge con varias reglas) |
| "Cada subscriber solo debe recibir algunos mensajes" | **Filter policy** en la suscripción |
| "Fanout configurado pero las colas no reciben nada" | Falta la **queue policy** con `sns.amazonaws.com` + `aws:SourceArn` (o permisos de KMS) |
| "El consumidor SQS recibe un JSON con el mensaje adentro" | Activar **raw message delivery** |
| "Fanout manteniendo el orden" | **FIFO topic** → colas FIFO |
| "Releer mensajes de ayer" | SNS no guarda mensajes → SQS (retención) o [[Kinesis]] (replay) |
| "Notificar por email cuando una alarma cambia de estado" | Alarma de CloudWatch → **SNS** |

> 📖 Lectura profunda: [[19.11 SNS — Arquitectura]] · [[19.12 SNS — Fanout y funcionalidades]] · [[19.14 SQS — Colas para desacoplar y escalar]] *(fanout en producción)*

## Ver también

[[SQS]] · [[fanout]] · [[pub-sub]] · [[EventBridge]] · [[sqs-vs-kinesis]] · [[event-driven-architecture]] · [[dva-development]]
