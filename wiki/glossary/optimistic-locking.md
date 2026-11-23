---
title: Optimistic locking
category: glossary
tags: [dynamodb, concurrencia, conditional-writes]
exam: [DVA-C02]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.09 Operaciones de escritura.md"]
updated: 2026-10-26
---

# Optimistic locking

> **En una línea:** no bloquear nada al leer, pero **rechazar la escritura si alguien cambió el dato en el medio**.

## Definición

Cada item guarda un **atributo de versión**. La actualización incluye una condición ("la versión sigue siendo la que leí") y la incrementa. Si otro cliente escribió antes, la condición falla (`ConditionalCheckFailedException` en [[DynamoDB]]) y el cliente relee y reintenta. Es "optimista" porque supone que los conflictos son raros y no paga el costo de un lock.

## Dónde aparece

- [[dynamodb-operations]] — escrituras condicionales

## Dato de examen

- "Evitar que dos clientes se pisen los cambios" → **optimistic locking** con atributo de versión y `ConditionExpression`.

## Ver también

[[idempotency]] · [[dynamodb-operations]]
