---
title: SQS Standard vs FIFO
category: comparison
tags: [sqs, fifo, standard, orden, deduplicacion, message-group-id, throughput]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.15 SQS — Standard vs FIFO, polling y seguridad.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.16 Comparativa - SQS Standard vs FIFO.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.18 SQS Delay Queues.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.07 Lambda — Event source mappings.md"]
updated: 2026-11-16
---

# SQS Standard vs FIFO

La analogía del curso: **Standard = autopista de varios carriles** (rápida, sin orden estricto); **FIFO = carretera de un carril** (nadie adelanta, pero pasa menos tráfico).

> ⚠️ El throughput y la clase vienen del curso. `MessageGroupId`, deduplicación, high throughput y el límite de in-flight son **agregados DVA**, sin clippings oficiales.

## Tabla comparativa

| | **Standard** | **FIFO** |
|---|---|---|
| **Entrega** | **[[at-least-once-delivery\|At-least-once]]**: un mensaje puede llegar **más de una vez** | **Exactly-once processing**: sin duplicados |
| **Orden** | **Best-effort** | **Garantizado** por `MessageGroupId` |
| **Throughput** | Casi ilimitado | **300 TPS**; con batching de 10, **3.000 mensajes/s**. High throughput mode: hasta 70.000 TPS en algunas regiones |
| **Nombre** | Libre | Tiene que terminar en **`.fifo`** |
| **`MessageGroupId`** | No aplica | **Obligatorio**: un grupo se entrega en orden y de a uno; grupos distintos van en paralelo |
| **Deduplicación** | No | `MessageDeduplicationId` o `ContentBasedDeduplication` (SHA-256 del cuerpo); ventana de **5 minutos** |
| **Message timers** (delay por mensaje) | Sí | **No** (solo el delay de la cola) |
| **DLQ** | Una cola Standard | Una cola **FIFO** |
| **Lambda (event source mapping)** | Batch hasta 10.000 | Batch hasta **10**; un mensaje fallido **bloquea su grupo** |
| **S3 Event Notifications como origen** | Sí | No (rutear por [[EventBridge]]) |
| **Casos** | Desacoplar, worker pools, batch para después | Comandos en orden, precios, pedidos, cálculos secuenciales |

![[Pasted image 20261115143628.png]]

## Cuándo usar X vs Y

- **Standard** por defecto: escala sin pensar, y casi siempre podés hacer el consumidor [[idempotency|idempotente]].
- **FIFO** cuando el **orden importa** o **un duplicado es inaceptable** (cobrar dos veces) y el throughput entra en el límite.
- Para **paralelizar sin perder el orden que importa**: muchos `MessageGroupId` (por ejemplo, uno por cliente). El orden se mantiene **dentro** de cada cliente, y los clientes se procesan en paralelo.

```python
sqs.send_message(
    QueueUrl=url_fifo,                      # pedidos.fifo
    MessageBody='{"pedido": 123, "accion": "cobrar"}',
    MessageGroupId="cliente-42",            # orden por cliente
    MessageDeduplicationId="pedido-123-cobrar"
)
```

## Trampa típica del examen

- *"Orden estricto y sin duplicados"* → **FIFO** (con `MessageGroupId`).
- *"El cliente reenvía el mismo pedido varias veces en pocos minutos"* → FIFO con el mismo **`MessageDeduplicationId`** o **content-based deduplication** (ventana de 5 min).
- *"La cola FIFO no da abasto"* → batching, **high throughput mode** o más group IDs. Si el orden no importa, Standard.
- *"Crear una cola FIFO llamada `pedidos`"* → falla: el nombre tiene que terminar en **`.fifo`**.
- *"Delay distinto por mensaje en una FIFO"* → no se puede: solo `DelaySeconds` de la cola.
- *"Con Standard llegan mensajes repetidos"* → es lo esperado: consumidor **idempotente**.

## Lectura profunda

[[19.15 SQS — Standard vs FIFO, polling y seguridad]] · [[19.16 Comparativa - SQS Standard vs FIFO]] · hub: [[SQS]]
