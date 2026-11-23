---
title: Lambda en una VPC
category: concept
tags: [lambda, vpc, networking, serverless, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/05 Virtual private cloud (VPC) Basics/05.11 Lambda en una VPC.md", "raw/doc oficial/Using Amazon RDS Proxy with AWS Lambda.md", "raw/doc oficial/Using the Amazon RDS Data API.md", "raw/notas curso mejorado/11 Advanced Storage/11.02 EFS — Performance, Throughput y Storage Classes.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.06 Demostración - Lambda en VPC con EFS (TheCatAPI).md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.03 Lambda — Networking (public y VPC).md"]
updated: 2026-11-16
---

# Lambda en una VPC

> ⚠️ **Fuente pendiente de revisión:** la sección del curso [[05.11 Lambda en una VPC]] está marcada por el humano como *"(Pendiente a revisar)"* (2026-09-23) y esta página todavía **no se contrastó con doc oficial** (no hay clippings del tema en `raw/doc oficial/`). Tratar los datos finos con cautela hasta cerrar esa revisión.

> ✅ **Actualización 2026-10-18:** la demo del módulo 14 ([[14.06 Demostración - Lambda en VPC con EFS (TheCatAPI)]]) confirma lo central de esta página: ENIs en subnets privadas, salida por NAT, `AWSLambdaVPCAccessExecutionRole` y Hyperplane ENIs. La sección 05.11 sigue marcada como pendiente de revisión por el humano.

> ✅ **Actualización 2026-11-16:** la clase de networking del módulo 19 ([[19.03 Lambda — Networking (public y VPC)]]) vuelve a confirmar lo central: public networking por defecto, "una Lambda en VPC obedece todas las reglas de la VPC", NAT + IGW para internet, endpoints para servicios de AWS y la arquitectura Hyperplane (abajo).

> Esta página cubre **el ángulo de red** de Lambda. El resto del servicio (ciclo de vida, concurrencia, layers, destinations, versiones) vive en el hub [[Lambda]].

## Definición

Por defecto, una función **Lambda corre en una VPC gestionada por AWS** y tiene salida a internet, pero **no** puede ver los recursos privados de tu [[VPC]] (por ejemplo, una base [[RDS]] en una subnet privada).

Cuando la configurás para conectarse a **tu** VPC, Lambda crea [[eni|ENIs]] en las subnets que le indiques y, a través de ellas, alcanza esos recursos. Le das **subnets y un security group**.

## Cómo aplica en AWS

### Las tres configuraciones posibles

| Configuración | ¿Ve recursos privados de tu VPC? | ¿Sale a internet? |
|---|---|---|
| Lambda **sin** VPC (default) | No | **Sí**, directo |
| Lambda en VPC, **subnets privadas sin NAT** | Sí | **No** (solo vía [[vpc-endpoints\|VPC Endpoints]]) |
| Lambda en VPC, **subnets privadas con ruta al NAT Gateway** | Sí | Sí, por el NAT |

El punto clave: al conectarla a la VPC, la Lambda **pierde el acceso directo a internet**. Si además necesita salir, hay que ponerla en subnets privadas y enrutar la salida por un **NAT Gateway** ([[nat-gateway-vs-nat-instance]]). Si solo necesita hablar con servicios de AWS, lo ideal son los **VPC endpoints**.

### La trampa: la subnet pública no le da internet

Una subnet es [[public-subnet|pública]] porque sus recursos tienen IPv4 pública y hay ruta al Internet Gateway. Como la ENI de la Lambda **nunca recibe IP pública**, ponerla en una subnet pública no sirve de nada: el tráfico llega al IGW y muere ahí.

> La salida a internet de una Lambda en VPC **siempre** es subnet privada + NAT Gateway.

### Permisos

El [[execution-role|execution role]] necesita permisos de EC2 para crear y borrar las ENIs: `ec2:CreateNetworkInterface`, `ec2:DescribeNetworkInterfaces` y `ec2:DeleteNetworkInterface`. La policy gestionada que los trae es **`AWSLambdaVPCAccessExecutionRole`**. Sin ellos la función queda en error de configuración al intentar arrancar en la VPC.

### Límite de escalado

Las ENIs y, sobre todo, las **IPs libres de las subnets**, son un recurso finito. Si la subnet se queda sin direcciones disponibles, las invocaciones fallan con errores del estilo **`ENILimitReached`**. Por eso conviene darle subnets con espacio de sobra y en **varias AZs**.

> Dato fino: desde 2019 Lambda usa **[[hyperplane-eni|Hyperplane ENIs]]** compartidas por combinación de subnet y security group, así que conectar una función a una VPC ya casi no agrega latencia de arranque (antes sí era un problema conocido).

| | **Forma vieja** | **Forma nueva (Hyperplane)** |
|---|---|---|
| ENIs | **Una por invocación** de cada función, en la VPC del cliente | **Una por combinación única de subnet + security group**, compartida por todas las funciones de la cuenta en la región |
| Cuándo se crean | En cada invocación → **demora** el arranque | **Al configurar** la red de la función (~**90 s**, una sola vez) → sin demora en las invocaciones |
| Escala | Mal: más concurrencia = más ENIs e IPs | Bien: la concurrencia no suma ENIs |

![[Pasted image 20261115045801.png]]

**Public networking (default):** la función corre en la red pública de AWS, con el **mejor rendimiento** (sin red por cliente). Llega a servicios públicos de AWS ([[SQS]], DynamoDB) y a internet, pero **no** a nada privado de la VPC (Aurora, EC2, EFS) salvo que tenga direccionamiento público.

### "¿Corre dentro de la VPC o se conecta?"

La función **sigue corriendo en la infraestructura de Lambda**: se **conecta** a la VPC mediante ENIs, y su tráfico sale **desde las subnets** configuradas. Por eso, al guardar la config de red, la consola muestra *Updating the function…* mientras asigna las ENIs (*curso, demo 14.06*).

### EFS montado en la función (demo TheCatAPI)

La demo del curso: una función `catdownloader` conectada a las subnets privadas de una VPC con NAT Gateways. Baja imágenes de TheCatAPI a un **[[EFS]]** compartido con dos servidores web EC2, invocada por un **schedule de [[EventBridge]] cada 2 minutos**.

1. Crear un **EFS access point**: identidad [[posix|POSIX]] fija (UID/GID 1000) para todas las operaciones, y permisos `0777` con los que se crea el directorio raíz si no existe.
2. Conectar la función a la VPC: subnets privadas + security group.
3. *Add file system* con el access point y un **local mount path** absoluto bajo `/mnt/` (ej. `/mnt/efs`).
4. Escribir en `/mnt/efs/…` desde el código.

> **Cleanup:** las ENIs `AWS Lambda VPC ENI-…` pueden tardar en borrarse solas (bug conocido de Lambda en VPC), y eso puede trabar el borrado de la stack.

![[Pasted image 20261018162803.png]]

## Patrones comunes

```
Lambda en VPC
   ├── necesita RDS privada      → subnets privadas + SG; el SG de RDS permite al SG de la Lambda
   ├── necesita DynamoDB/S3      → Gateway Endpoint (gratis)
   ├── necesita otro servicio AWS→ Interface Endpoint
   └── necesita una API pública  → subnets privadas + ruta al NAT Gateway
```

## Preguntas de examen frecuentes

- *"Mi Lambda tiene que leer una RDS en subnet privada"* → configurarla **en la VPC** (subnets + SG), y el SG de RDS tiene que permitir **al SG de la Lambda** (referencia lógica entre security groups, ver [[security-groups-vs-nacls]]).
- *"Mi Lambda en VPC ya no puede llamar a una API pública"* → le falta salida: subnets privadas con ruta a un **NAT Gateway**.
- *"Mi Lambda en VPC tiene que llegar a [[DynamoDB]] sin internet"* → **Gateway Endpoint** de DynamoDB.
- *"La puse en una subnet pública y sigue sin internet"* → esperado: la ENI nunca recibe IP pública.
- *"Las invocaciones fallan con `ENILimitReached`"* → la subnet se quedó sin IPs libres; subnets más grandes y en más AZs.
- *"Con mucha concurrencia, la Lambda agota las conexiones de RDS"* → **RDS Proxy** ([[connection-pooling]]): mismo VPC que la base, y la Lambda se conecta al proxy ([[RDS]]).
- *"Mi Lambda necesita storage persistente y compartido, más que `/tmp`"* → montar **[[EFS]]**. *(Complemento, doc de Lambda)*: exige **conectarla a la VPC** del file system, un **access point**, una ruta bajo `/mnt/`, el puerto **2049** abierto en los SGs de la función y del mount target, y los permisos de VPC en el [[execution-role]].
- *"Consultar Aurora desde Lambda sin meterla en la VPC ni manejar conexiones"* → **RDS Data API** (HTTPS, credenciales en [[SecretsManager]]) ([[Aurora]]).

## Demos del curso

- Acceso a recursos privados de una VPC con TheCatAPI (Lambda + EFS + NAT + EventBridge): [parte 1](https://learn.cantrill.io/courses/1101194/lectures/30169430) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/30169431) — [[14.06 Demostración - Lambda en VPC con EFS (TheCatAPI)|pasos del lab y código]]

> 📖 Lectura profunda: [[05.11 Lambda en una VPC]] · [[14.06 Demostración - Lambda en VPC con EFS (TheCatAPI)]] · [[19.03 Lambda — Networking (public y VPC)]]

## Ver también

[[Lambda]] · [[VPC]] · [[vpc-endpoints]] · [[nat-gateway-vs-nat-instance]] · [[execution-role]] · [[hyperplane-eni]] · [[EFS]] · [[dva-development]]
