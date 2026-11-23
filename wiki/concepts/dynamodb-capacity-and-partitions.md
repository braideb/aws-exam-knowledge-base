---
title: DynamoDB — Capacidad y particiones
category: concept
tags: [dynamodb, rcu, wcu, on-demand, provisioned, burst, hot-partition, write-sharding, adaptive-capacity]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.02 DynamoDB Tables.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.03 Particiones, hot partitions y write sharding.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.05 Modos de capacidad y burst capacity.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.08 Cálculo de WCU y RCU.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.21 Extra para el DVA.md"]
updated: 2026-10-26
---

# DynamoDB — Capacidad y particiones

> ⚠️ Los modos y el cálculo de RCU/WCU son del curso. Particiones, hot partitions, write sharding, adaptive capacity y los datos de precio de 2024 son **agregados DVA** de las notas, sin clippings oficiales.

## Definición

En [[DynamoDB]] **capacidad = velocidad** (lecturas y escrituras por segundo), no espacio. Se paga por capacidad aprovisionada o por request, y se **reparte entre las particiones** físicas de la tabla, que es donde aparecen los cuellos de botella.

## Cómo aplica en AWS

### Unidades

| Operación | 1 unidad cubre |
|---|---|
| **Escritura estándar** | **1 WCU** = 1 escritura de hasta **1 KB**/s |
| **Escritura transaccional** | 2 WCU por KB |
| **Lectura [[strong-consistency\|strongly consistent]]** | **1 RCU** = 1 lectura de hasta **4 KB**/s |
| **Lectura eventually consistent** | 1 RCU = **2** lecturas de 4 KB (la mitad del costo) |
| **Lectura transaccional** | 2 RCU por 4 KB |

- **Todo se redondea hacia arriba, por item**: leer 100 bytes consume 1 RCU; un item de 400 KB consume 100 RCU.
- **Cualquier operación trabaja sobre el item entero** → minimizar el tamaño de los items.

### Cálculo (el que cae en el examen)

1. Pasar todo **a por segundo** ("60 items por minuto" = 1/s).
2. Unidades por item = **⌈tamaño / 1 KB⌉** (escritura) o **⌈tamaño / 4 KB⌉** (lectura).
3. × items por segundo. Eventual → **÷ 2**; transaccional → **× 2**.

| Escenario | Cálculo | Resultado |
|---|---|---|
| Escribir 10 items/s de 2,5 KB | ⌈2,5⌉ = 3 × 10 | **30 WCU** |
| Leer 10 items/s de 2,5 KB (strong) | ⌈0,625⌉ = 1 × 10 | **10 RCU** (eventual: **5**) |
| Leer 20 items/s de 6 KB | ⌈1,5⌉ = 2 × 20 | **40 RCU** strong · 20 eventual · 80 transaccional |
| Escribir 20 items/s de 6 KB | 6 × 20 | **120 WCU** |

> ⚠️ **El redondeo es por item, no sobre el total:** 10 `GetItem` de 1 KB = **10 RCU**; un solo `Query` que devuelve esos 10 KB = **3 RCU** (⌈10/4⌉).

### On-demand vs provisioned

| Criterio | On-demand | Provisioned |
|---|---|---|
| **Carga** | Desconocida, impredecible, con picos o tabla nueva | Estable y predecible |
| **Administración** | Ninguna | Definir RCU/WCU (con o sin auto scaling) |
| **Costo** | Por request (el curso dice "hasta ~5×"; en nov. 2024 bajó 50%) | Por capacidad, la uses o no; más barato bien dimensionado |
| **Throttling** | Raro (hot partitions o picos > 2× el máximo previo) | Al superar lo aprovisionado y agotar el burst |

- **Auto scaling** (provisioned): Application Auto Scaling con [[target-tracking-scaling|target tracking]] (default **70%**) entre un mínimo y un máximo; **no es instantáneo**.
- Cambio de modo: con límite de frecuencia (históricamente, **una vez cada 24 h**).
- On-demand: se le puede fijar un **máximo de throughput** (costo acotado) y pre-calentar con **warm throughput** antes de un lanzamiento.
- **Table classes:** Standard y **Standard-IA** (storage más barato, I/O más caro) para tablas grandes poco consultadas.

### Burst capacity

DynamoDB guarda la capacidad **no usada** hasta **300 segundos** (100 RCU usando 50 → hasta 30.000 RCU guardadas) y la gasta en picos cortos. **No está garantizada** (también la usa para mantenimiento): dimensioná para el promedio sostenido. Agotada → **`ProvisionedThroughputExceededException`** ([[throttling]]) → [[exponential-backoff]] (los SDK lo hacen) o más capacidad.

### Particiones

- La **partition key pasa por un hash** que decide la partición; todos los items con la misma PK van **a la misma** (ordenados por SK). Por eso Query es eficiente.
- **Techo por partición: 3.000 RCU, 1.000 WCU y 10 GB**, independiente de lo aprovisionado en la tabla. La capacidad de la tabla **se reparte**, no es un pozo común.
- **[[hot-partition|Hot partition]]**: una tabla con 10.000 WCU donde todas las escrituras usan la PK `"2026-10-25"` → una sola partición, máximo 1.000 WCU → throttling con el 90% sin usar.

> **Analogía de la nota:** un super con 10 cajas y todos en la fila de la caja 3. Hay capacidad, mal repartida; la partition key decide la caja.

## Patrones comunes

### Elegir la partition key: [[high-cardinality|alta cardinalidad]] + acceso parejo

| Partition key | ¿Buena? | Por qué |
|---|---|---|
| `userId`, `deviceId`, `orderId` | ✅ | Millones de valores, tráfico parecido |
| Estado (`PENDING`/`SHIPPED`/`DELIVERED`) | ❌ | 3 valores → 3 particiones como mucho |
| Fecha del día | ❌ | Todas las escrituras de hoy al mismo valor |
| Booleano | ❌ | 2 valores |
| País | Depende | Si el 80% es de un país, se calienta |

Alta cardinalidad sola no alcanza: un usuario famoso con la mitad de las lecturas es una **hot key**.

### Write sharding

Un valor lógico muy escrito (votos de `candidatoA`) se divide en varios físicos con **sufijo**: `candidatoA#1` … `#10`. Sufijo **aleatorio** (reparte al máximo, no sabés dónde quedó cada item) o **calculado** (hash del votante mod 10: sabés dónde buscar). Costo: leer el total exige **10 queries** y sumar en el código.

### Adaptive capacity

DynamoDB **presta capacidad** sobrante a la partición caliente (siempre dentro del techo de 3.000/1.000) y puede **dividir** una partición caliente sostenida. Ayuda con desequilibrios moderados, **no** con un único item o PK que supera el techo.

## Preguntas de examen frecuentes

- **"Throttling aunque la tabla tiene capacidad de sobra"** → **hot partition**: mejorar la PK o write sharding, **no** subir capacidad.
- **"`ProvisionedThroughputExceededException`"** → backoff, más capacidad, auto scaling u on-demand.
- **"Carga impredecible / tabla nueva sin historial"** → **on-demand**.
- **Cálculos de RCU/WCU** → a segundos, redondeo por item, ÷2 eventual, ×2 transaccional.
- **"Las escrituras se frenan pero la tabla tiene WCU"** → puede ser un **GSI sin capacidad** ([[lsi-vs-gsi]]).

> 📖 Lectura profunda: [[18.02 DynamoDB Tables]] · [[18.03 Particiones, hot partitions y write sharding]] · [[18.05 Modos de capacidad y burst capacity]] · [[18.08 Cálculo de WCU y RCU]]
