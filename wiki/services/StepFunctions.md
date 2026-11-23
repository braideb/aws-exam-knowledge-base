---
title: AWS Step Functions
category: service
tags: [step-functions, state-machine, orquestacion, workflows, asl, serverless, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.20 Step Functions — Limitaciones de Lambda y state machines.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.21 Step Functions — Tipos de estados.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.22 Step Functions — Manejo de errores, datos e integraciones.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.23 Step Functions — Ejemplo de arquitectura.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.29 Demostración - Serverless app (Pet-Cuddle-O-Tron).md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# AWS Step Functions

> ⚠️ **Sin contraste con doc oficial:** la arquitectura y los estados salen de la clase (módulo 19). El manejo de errores, JSONPath/JSONata, los patrones de integración y Distributed Map son **agregados DVA**. No hay clippings de Step Functions.

## ¿Qué es?

Servicio de **orquestación**: definís una **state machine** (un *workflow* con inicio, fin y **estados** en el medio) y Step Functions la ejecuta, **conserva el estado y los datos entre pasos** y coordina el trabajo de otros servicios. **No hace el trabajo**: los estados **Task** lo delegan en Lambda, ECS, DynamoDB, SNS, SQS, Glue, Batch, etc. Se define en **Amazon States Language (ASL)**, un JSON.

### Por qué existe: las limitaciones de Lambda

- Una invocación de [[Lambda]] dura como máximo **15 minutos**, y meter una aplicación entera en una función es mala práctica.
- **Encadenar Lambdas** (una invoca a la siguiente) se vuelve inmanejable a escala.
- Las Lambdas son **[[stateless]]**: el estado del flujo habría que pasarlo a mano.

Un flujo largo (procesar un pedido, esperar una aprobación humana, decidir según el stock) es justo lo que resuelve una state machine: **hasta 1 año** por ejecución.

## Casos de uso

- **Workflows de negocio** largos con decisiones y esperas (pedidos, onboarding, aprobaciones humanas).
- **Orquestar microservicios** con reintentos y compensación, en vez de coreografía de Lambdas ([[event-driven-architecture]]).
- **Procesamiento masivo en paralelo**: millones de objetos de S3 con **Distributed Map**.
- Backends asíncronos detrás de [[APIGateway|API Gateway]] para lo que no entra en 29 s.
- Flujos de alto volumen y corta duración (IoT, streaming, transformación) con **Express**.

## Características clave

### Standard vs Express

| | **Standard** (default) | **Express** |
|---|---|---|
| **Duración máxima** | **1 año** | **5 minutos** |
| **Garantía** | **Exactly-once** por paso | Asíncrono: **at-least-once**; síncrono: **at-most-once** |
| **Precio** | Por **transición de estado** | Por ejecución, duración y memoria |
| **Historial** | Consola y API, 90 días | Solo en CloudWatch Logs (hay que activarlo) |
| **Patrones de integración** | Request Response, `.sync`, `.waitForTaskToken` | Solo Request Response |
| **Activities** | Sí | No |
| **Cómo se inicia** | `StartExecution` | `StartExecution` (async) o **`StartSyncExecution`** (sync, por ejemplo desde API Gateway) |

> **Regla:** pasos **no [[idempotency|idempotentes]]** (cobrar un pago) o flujos largos → **Standard**. Volumen enorme de flujos cortos → **Express**, con pasos idempotentes porque puede repetir ([[at-least-once-delivery]]).

### Estados

| Estado | Qué hace |
|---|---|
| **Task** | Una unidad de trabajo: llama a un servicio integrado (Lambda, ECS, DynamoDB, SNS, SQS, Glue, Batch, SageMaker…) |
| **Choice** | Toma un camino según la entrada (if/else) |
| **Parallel** | Ramas que corren a la vez |
| **Map** | Repite pasos **por cada ítem** de una lista. Inline: hasta 40 iteraciones concurrentes. **Distributed**: hasta **10.000** ejecuciones hijas, leyendo ítems de S3 (`ItemReader`) y escribiendo resultados (`ResultWriter`) |
| **Wait** | Espera un tiempo o hasta una fecha/hora |
| **Pass** | Pasa la entrada a la salida (opcionalmente transformada), sin trabajo; para pruebas y armar datos |
| **Succeed / Fail** | Terminan la ejecución con éxito o falla |

- **Inicio:** API Gateway, [[EventBridge]], reglas de IoT, Lambda, SDK o manual.
- **Permisos:** la state machine **asume un IAM role**, que necesita permiso para cada acción integrada (`lambda:InvokeFunction`, `sqs:SendMessage`…).
- **Payload máximo entre estados: 256 KB** → lo grande va a S3 y se pasa la referencia.

### Manejo de errores: Retry y Catch

- **`Retry`** (en Task, Parallel o Map): `ErrorEquals`, `IntervalSeconds` (default 1), `MaxAttempts` (default **3**; 0 = no reintentar), **`BackoffRate`** (default **2.0**), además de `MaxDelaySeconds` y `JitterStrategy`. Es el [[exponential-backoff]] declarativo. Los retriers se evalúan en orden.
- **`Catch`**: cuando se agotan los reintentos, manda el flujo a otro estado (`Next`) y guarda el error donde diga `ResultPath`.
- **Errores predefinidos:** `States.ALL` (comodín, **solo y último**), `States.Timeout` (se pasó `TimeoutSeconds` o `HeartbeatSeconds`), `States.HeartbeatTimeout`, `States.TaskFailed`, `States.Permissions` y `States.Runtime` (no se reintenta). De Lambda: `Lambda.ServiceException`, `Lambda.TooManyRequestsException`, `Lambda.AWSLambdaException`.

### Datos entre estados (JSONPath)

En orden: **`InputPath`** (qué parte de la entrada) → **`Parameters`** (arma la entrada de la tarea; las claves `.$` son rutas) → tarea → **`ResultSelector`** (recorta el resultado) → **`ResultPath`** (dónde va el resultado: `"$.resultado"` **conserva la entrada**, `null` lo descarta) → **`OutputPath`** (filtra la salida).

> Desde nov. 2024 existe **JSONata** (`"QueryLanguage": "JSONata"`), que reemplaza esos campos por `Arguments`/`Output` y suma variables con `Assign`. El examen probablemente siga preguntando JSONPath.

### Patrones de integración

| Patrón | Sufijo | Qué hace |
|---|---|---|
| **Request Response** (default) | `arn:aws:states:::sns:publish` | Llama y sigue, sin esperar a que el trabajo termine |
| **Run a Job** | `.sync` | Espera a que termine el job (ECS, Glue, Batch, otra state machine) |
| **Wait for Callback** | `.waitForTaskToken` | Manda un **task token** (`$$.Task.Token`) y se pausa (hasta 1 año) hasta que alguien llame a **`SendTaskSuccess`** / **`SendTaskFailure`** |

- **Aprobación humana:** el token viaja en un email con link a API Gateway; al aprobar, una Lambda llama a `SendTaskSuccess`. `HeartbeatSeconds` + `SendTaskHeartbeat` detectan un worker colgado.
- **Activities** (solo Standard): workers propios (EC2, ECS, on-prem) que piden trabajo con `GetActivityTask`.

## Integración con otros servicios

- [[Lambda]] — el Task más común (`lambda:invoke`).
- [[APIGateway]] — integración directa `StartExecution` / `StartSyncExecution` (patrón asíncrono para el límite de 29 s).
- [[SNS]] / [[SQS]] — publicar, encolar y callbacks con task token.
- [[DynamoDB]], [[ECS]] — integraciones directas sin Lambda de por medio.
- [[EventBridge]] — dispara ejecuciones; es target vía IAM role.
- [[S3]] — Distributed Map sobre millones de objetos.
- [[CloudWatchLogs]] / [[XRay]] — historial de Express y tracing.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Proceso de más de 15 minutos con varios pasos y decisiones" | **Step Functions** (no encadenar Lambdas) |
| "Esperar la aprobación de una persona durante días" | **Standard + `.waitForTaskToken`** → `SendTaskSuccess` / `SendTaskFailure` |
| "Cientos de miles de workflows cortos por segundo" | **Express** (pasos idempotentes: at-least-once) |
| "Paso que cobra un pago y no puede repetirse" | **Standard** (exactly-once) |
| "Reintentar errores transitorios y avisar si sigue fallando" | `Retry` con `BackoffRate` + `Catch` con `States.ALL` → SNS |
| "Conservar la entrada original y agregar el resultado" | `ResultPath: "$.resultado"` |
| "Procesar millones de objetos de S3 en paralelo" | **Distributed Map** |
| "Esperar a que termine una task de ECS o un job de Glue" | Integración **`.sync`** |
| "Llamar a la state machine desde API Gateway y devolver el resultado" | Express + **`StartSyncExecution`** |
| "Ver el historial de ejecuciones de Express" | No está en la consola: **CloudWatch Logs** |

## Demos del curso

- **Serverless app — Pet-Cuddle-O-Tron** (6 partes): sitio estático en S3 → API Gateway → `api_lambda` → state machine con **Wait** (timer), **Choice** y **Parallel** → Lambdas que mandan email con **SES** y SMS con **SNS**. [Parte 1](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/27831629) · [2](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/27831630) · [3](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/27831632) · [4](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/27831633) · [5](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/27831634) · [6](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/27831636)

![[Pasted image 20261115163030.png]]

> 📖 Lectura profunda: [[19.20 Step Functions — Limitaciones de Lambda y state machines]] · [[19.21 Step Functions — Tipos de estados]] · [[19.22 Step Functions — Manejo de errores, datos e integraciones]] · [[19.23 Step Functions — Ejemplo de arquitectura]] · [[19.29 Demostración - Serverless app (Pet-Cuddle-O-Tron)]]

## Ver también

[[Lambda]] · [[event-driven-architecture]] · [[APIGateway]] · [[SNS]] · [[SQS]] · [[exponential-backoff]] · [[dva-development]]
