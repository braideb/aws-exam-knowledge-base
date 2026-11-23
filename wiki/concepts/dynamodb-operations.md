---
title: DynamoDB — Operaciones, consistencia y escrituras
category: concept
tags: [dynamodb, query, scan, consistency, conditional-writes, optimistic-locking, transactions, batch]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.06 Query y Scan.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.07 Consistency model.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.09 Operaciones de escritura.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.21 Extra para el DVA.md"]
updated: 2026-10-26
---

# DynamoDB — Operaciones, consistencia y escrituras

> ⚠️ Query, scan y el modelo de consistencia son del curso. Las operaciones de escritura (condicionales, locking, batch, transacciones) y la paginación son **agregados DVA**, sin clippings oficiales.

## Definición

Cómo se lee y escribe en [[DynamoDB]] desde el código, y qué garantías da cada operación. Las tres preguntas de examen: **¿query o scan?**, **¿strong o eventual?** y **¿cómo escribo sin pisar a otro / todo o nada?**

## Cómo aplica en AWS

### Query vs Scan

| | **Query** | **Scan** |
|---|---|---|
| Qué necesita | **Un único valor de partition key** (+ opcional valor/rango de SK) | Nada: recorre **toda la tabla** |
| Filtra por | La clave (y `FilterExpression` sobre lo devuelto) | **Cualquier atributo** |
| Capacidad | La de **lo que devuelve** | La de **todo lo que lee**, aunque después filtre |
| Eficiencia | La operación más eficiente | La menos eficiente (y la más flexible) |

- Traer varios items en **una** operación es más barato que de a uno (cada operación consume ≥ 1 RCU).
- Pedir solo algunos atributos (projection) **no ahorra capacidad**: se cobra el item entero.
- Ejemplo de la nota: un scan que lee items de 5+4+2+3 KB = 14 KB → **4 RCU**, aunque devuelva solo 9 KB.
- **Paginación:** cada página trae **hasta 1 MB**; si hay más, la respuesta trae **`LastEvaluatedKey`** y hay que seguir desde ahí.
- Para buscar por un atributo que no es la clave **sin scan** → un índice ([[lsi-vs-gsi]]).

![[Pasted image 20261023165556.png]]

### Modelo de consistencia

Cada dato vive en **3 storage nodes** (3 AZs), con un **líder** elegido dinámicamente.

1. **Las escrituras van siempre al líder**, que queda consistente al instante (por eso escribir es más caro: no escala como leer).
2. El líder **replica** a los otros nodos, en general en **milisegundos**.
3. **Lectura eventually consistent** → cualquier nodo al azar: puede devolver **datos viejos** por un instante, pero escala mejor y cuesta **la mitad** (1 RCU = 2 lecturas de 4 KB). **Es el default.**
4. **Lectura [[strong-consistency|strongly consistent]]** → **siempre el líder**: lo último escrito, costo normal. Se pide con **`ConsistentRead: true`** en `GetItem`, `Query` o `Scan`.

![[Pasted image 20261023174212.png]]

| Necesitás… | Lectura |
|---|---|
| Stock crítico, datos médicos, leer lo recién escrito | **Strong** |
| Tolerás un retraso mínimo y querés ahorrar | **Eventual** ([[eventual-consistency]]) |

> ⚠️ **Los GSI y DynamoDB Streams no admiten strong consistency; los LSI sí.** Global tables: strong solo en la región donde se escribió.

### Escrituras

| Operación | Qué hace | Detalle de examen |
|---|---|---|
| **`PutItem`** | Crea o **reemplaza entero** | Pisa el item existente con la misma key |
| **`UpdateItem`** | Modifica solo los atributos indicados (crea si no existe) | Consume WCU según el **mayor** tamaño (antes/después) |
| **`DeleteItem`** | Borra | — |
| **Conditional write** | `ConditionExpression` (ej. `attribute_not_exists(catID)`) | Si no se cumple → `ConditionalCheckFailedException`, **y consume WCU igual** |
| **[[optimistic-locking\|Optimistic locking]]** | Atributo de **versión**; la escritura exige la versión leída y la incrementa | Evita que dos clientes se pisen; si falla, releer y reintentar |
| **Atomic counter** | `SET visitas = visitas + :uno` (o `ADD`) sin leer antes | **No es [[idempotency\|idempotente]]**: un reintento puede contar dos veces |
| **`BatchWriteItem`** | Hasta **25** Put/Delete (no Update), **16 MB** | **No atómico**: lo que falla vuelve en **`UnprocessedItems`** → reintentar con [[exponential-backoff]] (igual `UnprocessedKeys` en `BatchGetItem`) |
| **`TransactWriteItems` / `TransactGetItems`** | Hasta **100 acciones / 4 MB**, una o varias tablas, **ACID todo o nada** | Cuestan el **doble** de capacidad |

## Patrones comunes

| Querés… | Usá… |
|---|---|
| No pisar un item existente al crearlo | `PutItem` + `attribute_not_exists` |
| Que dos clientes no se pisen los cambios | **Optimistic locking** |
| Garantizar unicidad de un atributo que no es la PK (email) | Otra tabla/item con ese valor como PK + escritura condicional, en una **transacción** (un GSI **no** garantiza unicidad) |
| Actualizar varios items todo o nada | **`TransactWriteItems`** |
| Cargar muchos items rápido | **`BatchWriteItem`** + reintento de `UnprocessedItems` |
| Que un scan no afecte a la app | `Limit` chico y pausas, **parallel scan** fuera de hora, o **export a S3 + [[Athena]]** |

## Preguntas de examen frecuentes

- **"Leer lo recién escrito"** → `ConsistentRead: true` (no sirve en un GSI).
- **"El Query no devuelve todo"** → paginar con **`LastEvaluatedKey`**.
- **"Buscar en toda la tabla por un atributo"** → scan (caro) o, mejor, un **GSI**.
- **"Todo o nada"** → transacciones. **"Muchos de una vez"** → batch (no atómico).
- **"Contador que no debe duplicarse ante reintentos"** → el atomic counter no es idempotente: condición o transacción con token.

> 📖 Lectura profunda: [[18.06 Query y Scan]] · [[18.07 Consistency model]] · [[18.09 Operaciones de escritura]]
