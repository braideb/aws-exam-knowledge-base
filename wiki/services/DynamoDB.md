---
title: Amazon DynamoDB
category: service
tags: [dynamodb, nosql, key-value, serverless, global-tables, ttl, backups, pitr, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.01 DynamoDB — Conceptos.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.02 DynamoDB Tables.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.04 Backups y consideraciones para el examen.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.16 DynamoDB Global Tables.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.17 Time to Live (TTL).md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.21 Extra para el DVA.md"]
updated: 2026-10-26
---

# Amazon DynamoDB

> **Hub.** El mapa del servicio. Los clusters densos tienen página propia:
> - [[dynamodb-capacity-and-partitions]]: particiones, hot partitions, on-demand vs provisioned, burst, cálculo de RCU/WCU.
> - [[dynamodb-operations]]: query vs scan, consistencia, escrituras condicionales, batch y transacciones.
> - [[lsi-vs-gsi]]: índices secundarios.
> - [[dynamodb-streams]]: streams, view types y triggers con Lambda.
> - [[dax-vs-elasticache]]: la caché propia (DAX) vs la genérica.

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 18) y de sus **agregados DVA**. No hay clippings de DynamoDB. Datos recientes que conviene cruzar: baja del 50% en on-demand (nov. 2024), PITR configurable de 1 a 35 días (ene. 2025), warm throughput y máximo de throughput on-demand (2024), multi-Region [[strong-consistency|strong consistency]] en global tables (2025).

## ¿Qué es?

Base de datos [[nosql|NoSQL]] **key-value / wide column**, entregada como **[[dbaas|database-as-a-service]]** (más precisamente, *table-as-a-service*): no hay servidores ni instancias, a diferencia de [[RDS]] o [[Aurora]] (*database server as a service*). Es un **servicio público** (se llega por internet o por un **gateway VPC endpoint**), replica en **varias AZs** por defecto, corre sobre SSD con latencia de **milisegundos de un dígito** y se integra por eventos ([[dynamodb-streams]]).

## Casos de uso

- Backend de aplicaciones **serverless** y a escala web: [[APIGateway|API Gateway]] → Lambda → DynamoDB.
- Datos **key-value** o documentos con acceso por clave conocida (perfiles, carritos, sesiones, catálogos).
- **Session store** serverless con TTL ([[stateless]]).
- Aplicaciones **globales multi-región** con escritura local (global tables).
- **Reaccionar a cambios** de datos con Lambda (triggers).

## Características clave

### Tablas, items y claves

- **Tabla** = agrupación de **items** (≈ filas) con la misma **primary key**; cantidad de items ilimitada.
- **Primary key**: **simple** (solo partition key, PK) o **compuesta** (PK + **sort key**, SK). Tiene que ser **única** (la combinación, si es compuesta): es la **única restricción** de DynamoDB.
- **Sin esquema** de atributos: cada item puede tener atributos distintos.
- **Item máximo: 400 KB**, contando claves, valores **y nombres** de atributos → nombres cortos en tablas grandes; lo pesado, a [[S3]] con la key en DynamoDB.
- Tipos: scalar (`S`, `N`, `B`, `BOOL`, Null), document (`M`, `L`) y sets (`SS`, `NS`, `BS`). **Las claves solo pueden ser `S`, `N` o `B`**.
- **"Capacidad" significa velocidad**, no espacio: **1 WCU = 1 KB/s de escritura**, **1 RCU = 4 KB/s de lectura** (strong). Modos y cálculo → [[dynamodb-capacity-and-partitions]].

![[Pasted image 20261023144358.png]]

### Acceso, cifrado y desarrollo local

- **Gateway VPC endpoint** (gratis): instancias en subnets privadas llegan a DynamoDB **sin internet ni NAT** ([[vpc-endpoints]]).
- **Cifrado en reposo siempre activo**: AWS owned key (default, gratis), AWS managed key (`aws/dynamodb`, auditable en CloudTrail) o customer managed key ([[KMS]]). En tránsito, HTTPS.
- Control de acceso fino: **IAM con la condición `dynamodb:LeadingKeys`** → cada usuario solo accede a los items cuya PK es su ID.
- **DynamoDB Local** (descargable o Docker) y **NoSQL Workbench** para modelar y probar sin AWS.
- Se accede por **consola, CLI o API/SDK**, **no con SQL**. Facturación por tabla: capacidad + almacenamiento + features.

### Backups

| Tipo | Cómo | Restaura |
|---|---|---|
| **On-demand backup** | Copia completa manual (≈ snapshot manual de RDS); se conserva hasta que la borres | Misma u otra región, con o sin índices, cambiando el cifrado |
| **[[point-in-time-recovery\|PITR]]** | **Habilitar por tabla** (off por default); flujo continuo de cambios | Cualquier **segundo** de la ventana (**35 días**; desde 2025 configurable 1–35) |

- **Todo restore crea una tabla nueva.** No se copian auto scaling, policies de IAM, alarmas, tags, stream ni TTL.
- Los backups **no consumen capacidad** ni afectan el rendimiento. Se gestionan también con **AWS Backup**.
- **Export to S3** (DynamoDB JSON o Ion) **sin consumir RCU**, requiere PITR → analizar con [[Athena]]. **Import from S3** crea una tabla nueva sin consumir WCU.

![[Pasted image 20261023150106.png]]

### Global tables

- **Multi-master**: réplicas en varias regiones, **todas** leen y escriben; replicación **[[asynchronous-replication|asíncrona]]**, generalmente **< 1 segundo**.
- **Conflictos: last writer wins.**
- **Strong consistency solo en la región donde se escribió**; entre regiones, **eventual** ([[eventual-consistency]]). Desde 2025 existe **multi-Region strong consistency (MRSC)**, a costa de latencia de escritura; para el examen, la respuesta clásica es "eventual entre regiones".
- Usan **DynamoDB Streams** (`NEW_AND_OLD_IMAGES`) por detrás; se puede agregar una réplica a una tabla con datos. Los cambios replicados disparan los triggers de cada región.
- Para HA global, rendimiento global y DR/BC ([[ha-ft-dr]]). Análogo NoSQL de [[Aurora]] Global Database, pero multi-master.

![[Pasted image 20261024003732.png]]

### Time to Live (TTL)

- Elegís **un atributo Number con el vencimiento en segundos desde el epoch**; un proceso por partición marca los items vencidos como **expirados** y otro los **borra** (también de índices, con un *delete* en el stream marcado como hecho por el servicio).
- **Gratis y sin consumir WCU**; no afecta el rendimiento.
- **No es inmediato**: puede tardar **días**. Mientras tanto el item sigue apareciendo → filtrar con una `FilterExpression`.
- Si el atributo es String, está en milisegundos o el vencimiento quedó **más de 5 años** atrás → **se ignora**.
- Patrón: stream + Lambda que filtra los borrados del servicio y **archiva en S3**. Usos: sesiones, tokens, carritos abandonados, datos temporales. Mismo concepto que el [[ttl]] de DNS y cachés, aplicado a items.

![[Pasted image 20261024010538.png]]

### Cuándo DynamoDB es (y no es) la respuesta

- **NoSQL** o **key-value** en el enunciado (y DynamoDB entre las opciones) → casi seguro DynamoDB.
- **Relacional**, joins, SQL → **no** es DynamoDB ([[RDS]] / [[Aurora]]).

## Integración con otros servicios

- [[Lambda]] — triggers vía streams ([[event-source-mapping|event source mapping]]) → [[dynamodb-streams]].
- [[APIGateway]] — backend típico, o integración directa (`PutItem`, `Query`); en WebSocket, guardar los `connectionId`.
- [[dax-vs-elasticache|DAX]] — caché en memoria integrada, latencia de microsegundos.
- [[S3]] / [[Athena]] — export/import y analítica sin tocar la tabla.
- [[vpc-endpoints]] — gateway endpoint.
- [[KMS]], [[CloudTrail]], [[CloudWatch]] — cifrado, auditoría, métricas (`ThrottledRequests`, `WriteThrottleEvents` por índice).

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Throttling aunque la tabla tiene capacidad de sobra" | **Hot partition** → mejor partition key o write sharding ([[dynamodb-capacity-and-partitions]]) |
| "Carga impredecible o tabla nueva" | **On-demand** |
| "Buscar por un atributo que no es la clave sin scan" | **GSI** ([[lsi-vs-gsi]]) |
| "Leer lo recién escrito" | `ConsistentRead: true` (no en un GSI) ([[dynamodb-operations]]) |
| "Todo o nada sobre varios items" | **`TransactWriteItems`** |
| "Reaccionar a cada cambio" | **Streams + Lambda** |
| "Lecturas repetidas en microsegundos con mínimos cambios de código" | **DAX** |
| "Cada usuario solo accede a sus propios items" | IAM con **`dynamodb:LeadingKeys`** |
| "Borrar datos viejos sin costo" | **TTL** (Number, segundos desde el epoch) |
| "Restaurar la tabla a como estaba hace 2 horas" | **PITR** → tabla nueva |
| "Acceder desde una subnet privada sin internet" | **Gateway VPC endpoint** |
| "Baja latencia de escritura en varios continentes y sobrevivir a la caída de una región" | **Global tables** |
| "Analizar los datos sin afectar el rendimiento" | **Export to S3 + Athena** |

## Demos del curso

- [DynamoDB triggers using Lambda](https://learn.cantrill.io/courses/1101194/lectures/45004541) — tabla `cat-adoption` con GSI `adopted-index`, stream `NEW_IMAGE` y Lambda que publica en [[SNS]] → [[dynamodb-streams]].

> 📖 Lectura profunda: [[18.00 NoSQL Databases y DynamoDB — Índice|Módulo 18 completo (18.01–18.21)]]

## Ver también

[[dynamodb-capacity-and-partitions]] · [[dynamodb-operations]] · [[lsi-vs-gsi]] · [[dynamodb-streams]] · [[dax-vs-elasticache]] · [[ElastiCache]] · [[Athena]] · [[dva-development]]
