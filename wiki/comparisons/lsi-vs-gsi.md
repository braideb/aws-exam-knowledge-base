---
title: LSI vs GSI (DynamoDB)
category: comparison
tags: [dynamodb, indexes, lsi, gsi, projections, sparse-index, consistency]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.10 Local Secondary Indexes (LSI).md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.11 Global Secondary Indexes (GSI).md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.12 Comparativa - LSI vs GSI.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.14 Demostración - DynamoDB triggers con Lambda.md"]
updated: 2026-10-26
---

# LSI vs GSI (DynamoDB)

Los índices secundarios de [[DynamoDB]] dan una **vista alternativa** de la tabla para que un **Query** pueda resolver patrones de acceso que la primary key no cubre, sin caer en un scan ([[dynamodb-operations]]).

> ⚠️ La teoría de LSI/GSI es del curso. Los "Detalles de GSI" (backfilling, escrituras que consumen WCU del índice, unicidad) son **agregados DVA**, sin clippings oficiales.

## Tabla comparativa

| Aspecto | **LSI** (Local) | **GSI** (Global) |
|---|---|---|
| **Claves** | **Misma partition key**, otra sort key | **Otra partition key** y, opcionalmente, otra sort key |
| **Cuándo se crea** | **Solo al crear la tabla** | **En cualquier momento** (backfilling) |
| **Cantidad** | Hasta **5** por tabla | Hasta **20** por tabla ([[soft-limit\|ampliable]]) |
| **Capacidad** | **Comparte** la de la tabla | **Propia** (RCU/WCU) en provisioned |
| **Consistencia** | Eventual **o fuerte** | **Solo eventual** (replicación asíncrona) |
| **Límite de tamaño** | **10 GB por valor de PK** (item collection, tabla + LSI) | Sin límite |
| **Requisito** | Tabla con primary key **compuesta**; SK escalar | — |
| **Unicidad de claves** | — | **No exige** claves únicas |

En los dos se elige la **proyección**: `ALL`, `KEYS_ONLY` o `INCLUDE`. Los dos son **[[sparse-index|sparse]]**: solo entran los items que **tienen** el atributo de la nueva clave.

![[Pasted image 20261023221512.png]]

### Ejemplos del curso (estaciones meteorológicas)

- **LSI**: misma PK (ID de estación) + SK = atributo "día soleado" → "los días soleados de la estación 1" con un Query. Si el atributo solo existe cuando fue soleado, el índice contiene **solo esos días** (incluso un scan del índice es barato).
- **GSI**: PK = atributo "alarma", SK = estación → "todos los items con alarma" de cualquier estación con un Query.
- **Demo**: GSI `adopted-index` (PK `adopted`) sobre `cat-adoption` → `--index-name adopted-index` para listar los gatos no adoptados sin scan.

### Detalles de GSI que se preguntan

- **Por dentro es una segunda tabla** que DynamoDB mantiene sola, con sus particiones y su capacidad, actualizada **asíncronamente**.
- **Backfilling**: al crearlo sobre una tabla con datos, queda en **`CREATING`** (no consultable) hasta llenarse → **`ACTIVE`**. La tabla sigue funcionando. Borrarlo no toca la tabla base.
- **Se consulta con `Query`/`Scan` + `IndexName`** sobre la tabla base; la `KeyConditionExpression` usa las **claves del índice**. **No admite `GetItem`.**
- **Cada escritura en la tabla que afecta al índice consume WCU del GSI** (cambiar la clave del índice = 2 escrituras; item sin la clave = nada). `ALL` copia el item entero; `KEYS_ONLY` es mucho más barato.
- ⚠️ **Un GSI sin WCU frena la tabla base**: en provisioned, si el índice no da abasto, DynamoDB **throttlea las escrituras de la tabla** para que no se atrase. Si proyectás todo y casi todos los items entran al índice, el GSI necesita **al menos la WCU de la tabla**. Se ve en `WriteThrottleEvents` del índice.
- **No garantiza unicidad**: dos items pueden tener la misma clave de GSI.

## Cuándo usar X vs Y

| Escenario | Respuesta |
|---|---|
| Buscar por un atributo que no es la clave, **tabla ya creada** | **GSI** |
| Misma PK, otro orden/filtro, **y** la tabla todavía no existe | LSI (o GSI) |
| Consultar un índice con **lectura fuertemente consistente** | **LSI** |
| Patrón de acceso de otro equipo (seguridad, data science) sobre los mismos datos | **GSI** con la proyección justa |
| Ante la duda | **GSI** (AWS lo recomienda por defecto; LSI solo si necesitás [[strong-consistency\|strong consistency]]) |

## Trampa típica del examen

- **"Agregar un LSI a una tabla existente"** → imposible: o se recrea la tabla, o se usa un **GSI**.
- **"Escrituras throttleadas pero la tabla no usa toda su WCU"** → falta **WCU en el GSI**.
- **"Consistencia fuerte sobre un GSI"** → no existe.
- **Proyección**: si pedís un atributo no proyectado, funciona pero va a buscarlo a la tabla base (lento y caro). Proyectar `ALL` en un índice muy escrito multiplica el costo de escritura.

> 📖 Lectura profunda: [[18.10 Local Secondary Indexes (LSI)]] · [[18.11 Global Secondary Indexes (GSI)]] · [[18.12 Comparativa - LSI vs GSI]]
