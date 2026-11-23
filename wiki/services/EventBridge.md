---
title: EventBridge
category: service
tags: [eventbridge, eventos, event-driven, automatizacion, cloudwatch-events, scheduler, pipes, event-bus]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.11 CloudWatch — Basics.md", "raw/doc oficial/Using EventBridge - Amazon Simple Storage Service.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.06 Demostración - Lambda en VPC con EFS (TheCatAPI).md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.03 AWS CodePipeline.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.10 CloudWatch Events y EventBridge.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.01 Event-Driven Architecture.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.31 Comparativa - SQS vs Kinesis.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# EventBridge

> ⚠️ **Sin contraste con doc oficial** salvo la integración con S3, que tiene clipping. La arquitectura sale del curso (módulo 19); `PutEvents`, los patrones, el input transformer, archive/replay, Scheduler, Pipes y los reintentos son **agregados DVA**. Dato reciente que conviene cruzar: evento máximo de **1 MB** (ene. 2026; el clásico es 256 KB).

## ¿Qué es?

El **event router** de AWS, y la evolución de **CloudWatch Events** (mismo backend, misma API; "CloudWatch Events v2"). Implementa **"si pasa X, o si es la hora Y, hacé Z"**: recibe eventos de servicios de AWS, de tus aplicaciones y de partners SaaS en un **[[event-bus|event bus]]**, y los rutea a **targets** según **reglas**. También genera eventos **programados**. Es el corazón de las arquitecturas **[[event-driven-architecture|event-driven]]**.

> AWS recomienda **EventBridge para todo lo nuevo**: es un superconjunto de CloudWatch Events, que tenía un solo bus implícito y no manejaba eventos de terceros ni custom. El examen usa los dos nombres.

## Casos de uso

- Reaccionar a cambios de estado ("una instancia se detuvo" → Lambda), casi en tiempo real.
- Arquitecturas **event-driven** entre microservicios propios (bus custom), con consumidores [[idempotency|idempotentes]].
- Tareas programadas sin servidores (cron [[serverless]]), mejor con **EventBridge Scheduler**.
- Integrar eventos de SaaS (partner buses) y llamar webhooks externos (API destinations).
- Rutear eventos de S3 con filtros ricos y destinos que S3 Events no soporta.

## Características clave

### Buses, reglas y targets

- **Event bus**: el flujo de eventos. Cada cuenta tiene un **default event bus** (eventos de AWS); se crean **custom buses** (tus apps) y **partner buses** (SaaS).
- **Reglas** (atadas a un bus):
  - **Event pattern rules**: matchean el contenido del evento.
  - **Schedule rules**: `cron()` o `rate()`. La forma vieja, solo en **UTC**.
- Cada regla entrega a **hasta 5 targets** (Lambda, SQS, SNS, Step Functions, Kinesis, ECS, API destinations, otro bus…).
- Los eventos son **JSON**: `source`, `detail-type`, `detail` (por ejemplo, qué instancia cambió de estado, a cuál y cuándo).

![[Pasted image 20261115070601.png]]

### Publicar eventos propios: `PutEvents`

- Hasta **10 eventos por llamada**, cada uno con `Source`, `DetailType`, `Detail` (un **string** JSON) y `EventBusName`.
- **No es todo o nada:** si `FailedEntryCount > 0`, hay que reintentar las entradas fallidas.

### Event patterns

- Un **array** de valores = **OR**; campos distintos = **AND**.
- Operadores: `prefix`, `suffix`, `anything-but`, `numeric`, `exists`, `cidr`, `equals-ignore-case`, `wildcard`, `$or`. Se prueban con `aws events test-event-pattern`. Los mismos operadores usan las filter policies de [[SNS]] y el event filtering de Lambda.

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped"] }
}
```

### Qué le llega al target

- **Input transformer**: `InputPathsMap` extrae campos (`"id": "$.detail.orderId"`) e `InputTemplate` arma el mensaje (`"Pedido <id> creado"`).
- Alternativas: `Input` (un JSON constante) e `InputPath` (una parte del evento).

### Permisos de los targets

| Target | Cómo se da el permiso |
|---|---|
| **Lambda, SNS, SQS, CloudWatch Logs** | **Resource policy** del target (por ejemplo, `lambda add-permission` con principal `events.amazonaws.com`) |
| **Kinesis, Step Functions, ECS, API destinations, bus de otra cuenta** | Un **IAM role** que asume la regla |

- **Cross-account:** el bus destino necesita una resource policy que permita `events:PutEvents` desde la otra cuenta u organización, y la regla origen apunta al ARN de ese bus.

### Entrega y errores

- Reintentos por target: por defecto **hasta 185 veces durante 24 h**, con backoff exponencial (`MaximumRetryAttempts`, `MaximumEventAgeInSeconds`).
- Lo que no se entrega va a una **[[dead-letter-queue|DLQ]] (cola SQS) por target**.

### Más allá del bus

| Feature | Qué hace |
|---|---|
| **Archive y replay** | Archivar los eventos de un bus (o los que matcheen un patrón) y **reproducirlos** (`StartReplay`), por ejemplo para reprocesar después de corregir un bug |
| **Schema registry** | Schema discovery infiere el esquema de los eventos y genera **code bindings** |
| **API destinations** | Un endpoint HTTP externo como target, con una **Connection** (Basic, OAuth client credentials o API key, en Secrets Manager) y un límite de invocaciones por segundo |
| **EventBridge Scheduler** | **La opción recomendada para programar**: `at()` (una vez), `rate()`, `cron()` **con zona horaria**, ventanas flexibles, más de 270 targets, reintentos y DLQ por schedule, millones de schedules |
| **EventBridge Pipes** | Conexión **punto a punto** origen → target (orígenes: SQS, Kinesis, DynamoDB Streams, MSK/Kafka, MQ), con filtrado y enriquecimiento. Reemplaza las Lambdas "pegamento" |

### Integración con S3

- **Default para todo lo nuevo** frente a S3 Event Notifications.
- Habilitando EventBridge en el bucket, **todos** los tipos de evento van al bus (Object Created/Deleted, Storage Class Changed, Tags Added/Deleted, ACL Updated, Restore Expired…) y se filtran con **reglas ricas** (prefijo, sufijo, tamaño, metadata…). Ojo: la mayoría de esos tipos también existen en S3 Events clásico. La ventaja de EventBridge no es la lista de eventos, sino el **filtrado, la fiabilidad y los destinos**.
- Más destinos que S3 Events (que solo tiene SNS/SQS/Lambda): Step Functions, Kinesis, SQS **FIFO**, otra cuenta, etc., con reintentos y DLQ.

**S3 Event Notifications vs. EventBridge** — las cinco dimensiones que se preguntan al compararlos:

| | **S3 Event Notifications** | **EventBridge** |
|---|---|---|
| Destinos | Solo SNS, SQS, Lambda | **15+** servicios (Step Functions, Kinesis…) |
| Tipos de evento | Conjunto acotado | **Todos** los de S3, más granulares |
| Filtrado | Por prefijo y sufijo de la key | **Avanzado**, por cualquier campo (tamaño, tipo, metadata) |
| Múltiples destinos | Limitado | Muchos para el mismo evento, con reglas independientes |
| Activación | Ya está listo | Hay que **activar EventBridge en el bucket** primero |

> Regla práctica: para el patrón simple de siempre (subida → Lambda), las event notifications clásicas alcanzan y son más directas. Para filtrado fino, múltiples consumidores o destinos que no sean los tres clásicos → **EventBridge**. En diseño nuevo, AWS lo empuja por defecto.

## Integración con otros servicios

- [[S3]] — fuente de eventos de objetos (alternativa moderna a Event Notifications).
- [[CloudWatch]] — hermano de monitoreo; EventBridge se encarga de *reaccionar*.
- [[CloudTrail]] — para eventos de API que no emiten evento nativo, EventBridge puede matchear sobre lo que CloudTrail captura.
- [[Lambda]] — el target más común (invocación **asíncrona**, resource policy). Reglas de **schedule**: la demo de Lambda en VPC invoca `catdownloader` cada 2 minutos. También es destino de Lambda Destinations.
- [[SQS]] / [[SNS]] — targets y DLQ; SNS es la alternativa simple de [[fanout]] ([[sqs-vs-kinesis]]).
- [[StepFunctions]] — inicia ejecuciones (IAM role).
- [[Kinesis]] — target y origen de Pipes.
- [[CodePipeline]] / [[CodeCommit]] / [[CodeBuild]] — los cambios de estado de pipelines, repos y builds llegan al event bus; la source stage detecta commits por eventos.
- [[ACM]] — eventos de vencimiento de certificados importados.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Detectar y reaccionar **casi en tiempo real** a un cambio de un recurso de AWS" | **EventBridge** (no [[CloudTrail]], que demora ~15 min) |
| "La regla se dispara pero la Lambda no se invoca" | Falta la **resource policy** de la función para `events.amazonaws.com` |
| "Ejecutar algo cada día hábil a las 9 de una zona horaria, o una sola vez en el futuro" | **EventBridge Scheduler** |
| "Reprocesar eventos pasados después de corregir un bug" | **Archive y replay** |
| "Llamar a un webhook de un SaaS con OAuth" | **API destination** + Connection |
| "Conectar una cola SQS con un target, filtrando, sin una Lambda en el medio" | **EventBridge Pipes** |
| "Mandar eventos a un bus de otra cuenta" | Resource policy en el bus destino con `events:PutEvents` |
| "`PutEvents` devolvió `FailedEntryCount` 2" | Reintentar **solo** las entradas fallidas (no es atómico) |
| "SQS FIFO como destino de eventos S3" | S3 Events no lo soporta; **EventBridge sí** rutea a FIFO |
| "El mismo evento a varios consumidores con filtros distintos" | Varias **reglas** sobre el bus (o SNS + filter policies) |

## Demos del curso

- **Automated EC2 control using Lambda and events**: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/27831572) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/29902954). Una regla de patrón sobre el cambio de estado de EC2 y una schedule rule, las dos invocando Lambdas.
- Schedule cada 2 minutos en la demo de Lambda en VPC con EFS → [[lambda-in-vpc]].

> 📖 Lectura profunda: [[19.10 CloudWatch Events y EventBridge]] · [[19.01 Event-Driven Architecture]] · [[01.11 CloudWatch — Basics]]

## Ver también

[[event-driven-architecture]] · [[event-bus]] · [[SNS]] · [[SQS]] · [[sqs-vs-kinesis]] · [[Lambda]] · [[StepFunctions]] · [[dva-development]]
