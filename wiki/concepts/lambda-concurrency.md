---
title: Lambda — Concurrencia y cold starts
category: concept
tags: [lambda, concurrency, cold-start, provisioned-concurrency, reserved-concurrency, snapstart, throttling]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.05 Monitoring, Logging y Tracing.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.09 Lambda — Cold start, warm start y concurrencia.md"]
updated: 2026-11-16
---

# Lambda — Concurrencia y cold starts

> ⚠️ **Sin contraste con doc oficial:** el ciclo de vida, el cold/warm start y la provisioned concurrency salen de la clase (14.01 y 19.09); los límites de escalado, throttling y SnapStart, de los agregados DVA de las notas.

## Definición

**Concurrencia** = cuántas ejecuciones de [[Lambda]] corren **al mismo tiempo**. Cada ejecución concurrente necesita su propio execution environment. Uno nuevo implica un **[[cold-start|cold start]]** (INIT + primera invocación); reusar uno existente es un **warm start**.

> **Estimación rápida:** concurrencia ≈ requests por segundo × duración promedio (s). 100 req/s de 2 s ≈ **200** ejecuciones simultáneas.

## Cómo aplica en AWS

### Límite y throttling

- **1.000** ejecuciones concurrentes por región por defecto ([[soft-limit|soft limit]]; las cuentas nuevas pueden empezar con menos). También hay un techo de **10 × la concurrencia** en requests por segundo.
- **Velocidad de escalado:** cada función suma hasta **1.000 entornos cada 10 segundos** (modelo vigente desde dic. 2023; el material viejo habla de un *burst* de 500 a 3.000 por cuenta).
- Superado el límite → **[[throttling]]**: síncrono = error **429** (`TooManyRequestsException`), y reintenta el cliente con backoff; asíncrono = Lambda reintenta sola hasta **6 h**; event source mapping de [[SQS]] = los mensajes vuelven a la cola al vencer el [[visibility-timeout|visibility timeout]].
- Una función sin reserva comparte el resto del límite con **todas** las de la región: un pico en una puede dejar sin capacidad a otras. Por eso siempre tienen que quedar **al menos 100 sin reservar** en la cuenta.
- **Cada entorno atiende una invocación a la vez**: 20 invocaciones simultáneas pueden ser **20 cold starts**.

### Reserved vs provisioned concurrency

| | **Reserved concurrency** | **Provisioned concurrency** |
|---|---|---|
| Qué hace | Reserva una porción del límite de la cuenta **y es el techo** de la función | Mantiene entornos **ya inicializados** |
| Elimina cold starts | No | **Sí** |
| Costo | **Gratis** | Se paga aunque no haya invocaciones |
| Dónde se configura | En la función | Sobre una **versión o alias** (no `$LATEST`); escala con Application Auto Scaling |
| Usos | Garantizar capacidad a una crítica; **limitar** una que satura una base; **0 = apagado de emergencia** | Latencia baja y predecible |

### Reducir cold starts

1. **Inicializar fuera del handler** (conexiones, clientes, secretos) para que lo aprovechen los warm starts.
2. **Achicar el paquete** (menos dependencias).
3. **Provisioned concurrency** (con costo).
4. **SnapStart**: snapshot del entorno ya inicializado que se restaura en vez de inicializar de cero. Nació para Java; desde fines de 2024 también Python 3.12+ y .NET 8+. Funciona sobre **versiones publicadas** y **no se combina** con provisioned concurrency, EFS ni `/tmp` de más de 512 MB. Lo que tiene que ser único por entorno (semillas aleatorias, conexiones) se regenera después del restore con *runtime hooks*.
5. **Precargar en `/tmp`** lo que se reutiliza (por ejemplo, imágenes de referencia), sin asumir nunca que está.

> La clase lo resume así: cold start ≈ **100 ms o más** (crear el entorno, bajar el runtime y el deployment package); warm start ≈ **1–2 ms**. Una invocación **puede** reutilizar un contexto pero **tiene que asumir que no**.

### Cómo se ve en las métricas

- **Init Duration** en la línea REPORT del log → hubo cold start.
- **Throttles** (no suma a Errors), **ConcurrentExecutions**, **UnreservedConcurrentExecutions**.
- **ProvisionedConcurrencySpilloverInvocations** → invocaciones que no entraron en la provisioned concurrency y tuvieron cold start.

## Patrones comunes

```
Función crítica que nunca debe quedarse sin capacidad ... reserved concurrency (piso)
Función que satura la base con conexiones .............. reserved concurrency baja (techo) + RDS Proxy
Latencia de arranque inaceptable ........................ provisioned concurrency / SnapStart
Apagar una función ya, sin borrarla ..................... reserved concurrency = 0
```

## Preguntas de examen frecuentes

- *"La función tarda mucho al principio o en ráfagas"* → cold starts: **provisioned concurrency** (o SnapStart) + inicialización fuera del handler.
- *"Errores 429 / TooManyRequestsException"* → throttling: pedir aumento del límite, revisar reserved concurrency, reintentar con **[[exponential-backoff|backoff exponencial]]**.
- *"Garantizar que una función crítica siempre tenga capacidad"* → **reserved concurrency**.
- *"Limitar las conexiones que abre la función contra la base"* → **reserved concurrency baja** + **RDS Proxy** ([[lambda-in-vpc]], [[connection-pooling]]).
- *"Provisioned concurrency sobre `$LATEST`"* → no se puede: va en una **versión o alias** ([[lambda-versions-and-aliases]]).
- *"¿Cuál cuesta dinero, reserved o provisioned?"* → **provisioned**.

- *"Una Lambda que procesa SQS satura la base"* → limitar con **`MaximumConcurrency`** del event source mapping o con reserved concurrency ([[lambda-invocation-models]]).

> 📖 Lectura profunda: [[14.01 Lambda Function Handler]] · [[19.09 Lambda — Cold start, warm start y concurrencia]]

## Ver también

[[Lambda]] · [[cold-start]] · [[throttling]] · [[lambda-invocation-models]] · [[lambda-versions-and-aliases]]
