---
title: "DVA-C02 · Dominio 1: Development with AWS Services"
category: domain
tags: [dva-c02, development, serverless, apis, sdk]
exam: [DVA-C02]
sources: ["https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html"]
updated: 2026-10-18
---

# DVA-C02 · Dominio 1 — Development with AWS Services

## Peso en el examen

**32%** — el dominio más pesado del examen.

## Resumen de lo que el examen evalúa

Desarrollar código para aplicaciones hospedadas en AWS: arquitecturas event-driven (donde la [[idempotency|idempotencia]] es clave), uso de APIs/SDK/CLI, patrones [[serverless]] (Lambda), y uso de data stores desde el código (DynamoDB, S3, ElastiCache).

## Task statements oficiales (exam guide)

**Task 1 — Desarrollar código para apps en AWS**: patrones de arquitectura (event-driven, microservicios, fanout, coreografía/orquestación), stateful vs stateless, acoplamiento fuerte vs débil, sync vs async, crear/extender APIs (validación, transformaciones), unit tests ([[SAM]]), messaging, SDKs/APIs de AWS, streaming, EventBridge para event-driven, resiliencia ante terceros (retries, circuit breakers). Incluye **Amazon Q Developer** como asistente.

**Task 2 — Desarrollar código para Lambda**: acceso a recursos privados en VPC, configuración (memoria, concurrency, timeout, runtime, handler, layers, extensions, triggers, destinations), ciclo de vida de eventos y errores (Destinations, DLQ), testing, integraciones, tuning de performance, procesamiento near real-time.

**Task 3 — Usar data stores**: partition keys de alta cardinalidad, modelos de consistencia (strong vs eventual), query vs scan, keys e índices de DynamoDB, serialización, lifecycle de datos, caching, stores especializados (OpenSearch).

## Temas clave — cobertura actual

| Tema | Página | Estado |
|---|---|---|
| S3 desde el código: [[multipart-upload\|multipart]], [[presigned-url\|presigned URLs]], CORS | [[S3]] | ✅ |
| Arquitecturas event-driven con S3 Events / EventBridge | [[S3]], [[EventBridge]] | ✅ (EventBridge inicial) |
| Uso de CLI, perfiles y credenciales | [[aws-cli]], [[IAM]] | ✅ |
| Cifrado desde la app ([[envelope-encryption\|envelope encryption]], [[data-encryption-key\|DEKs]]) | [[KMS]], [[s3-encryption]] | ✅ |
| **Lambda con acceso a recursos privados en VPC**: private subnets, security groups, salida por NAT Gateway, EFS montado | [[lambda-in-vpc]] | ✅ curso (05.11 + demo 14.06) |
| Permisos con que corre el código (execution role vs resource policy) | [[execution-role]] | ✅ |
| Acceso privado a S3/DynamoDB/SQS desde el código, sin internet | [[vpc-endpoints]], [[gateway-vs-interface-endpoint]] | ✅ |
| Credenciales del SDK dentro de una instancia | [[ec2-instance-metadata]], [[IAM]] (instance roles) | ✅ |
| Leer configuración desde el código o la CLI: `get-parameters`, `get-parameters-by-path`, jerarquías | [[SSMParameterStore]] | ✅ solo curso |
| Requisitos de recursos (memoria, cores) al elegir dónde corre el código | [[ec2-instance-types]] | ✅ |
| Apps [[stateless\|stateless]] y sesiones off-host | [[horizontal-vs-vertical-scaling]] | ✅ |
| Microservicios en containers: task definition, services, [[sidecar\|sidecars]], credenciales del SDK vía [[task-role\|task role]] | [[containers]], [[ECS]] | ✅ solo curso |
| **Data stores relacionales desde el código** (Task 3): conectar por el **endpoint DNS**, leer de réplicas por el reader endpoint, tolerar el [[replication-lag\|lag]] de una réplica asíncrona | [[RDS]], [[Aurora]], [[rds-ha-options]] | ✅ curso + doc oficial |
| Conexiones desde Lambda: **RDS Proxy** ([[connection-pooling]]) o la **RDS Data API** por HTTPS | [[RDS]], [[Aurora]], [[lambda-in-vpc]] | ✅ |
| Leer credenciales de la base en runtime con el SDK | [[SecretsManager]] | ✅ |
| **Storage compartido y persistente** para Lambda (más allá de `/tmp`) y containers: EFS con access points; elegir entre EFS, FSx y S3 según protocolo y caso de uso | [[EFS]], [[FSx]], [[efs-vs-fsx]] | ✅ solo curso (+ doc de Lambda) |
| **Lambda — configuración** (Task 2): handler/event/context, memoria (= CPU), timeout, `/tmp`, env vars, límites, layers, container images, ALB y Function URLs | [[Lambda]] | ✅ solo curso (módulo 14) |
| **Ciclo de vida de eventos y errores**: sync / async / event source mappings, reintentos, **DLQ vs Destinations**, `ReportBatchItemFailures`, bisect batch, [[idempotency\|idempotencia]] | [[lambda-invocation-models]] | ✅ agregado DVA, sin doc oficial |
| **Concurrency y tuning**: [[cold-start\|cold starts]], reserved vs provisioned, SnapStart, throttling (429) | [[lambda-concurrency]] | ✅ agregado DVA, sin doc oficial |
| Permisos de la función: qué invoca a quién | [[execution-role-vs-resource-policy]] | ✅ curso |
| Contenido estático y privado desde el código: firmar signed URLs/cookies con el SDK, cache por request headers | [[signed-urls-vs-signed-cookies]], [[cloudfront-caching]] | ✅ curso |

## Servicios más importantes para este dominio

Presentes en la wiki: [[Lambda]], [[S3]], [[EventBridge]], [[KMS]], [[EC2]], [[EBS]], [[ECS]], [[SSMParameterStore]], [[RDS]], [[Aurora]], [[SecretsManager]], [[EFS]], [[FSx]], [[CloudFront]].

> **Lo que aporta el módulo 10 (bases SQL):** la app nunca se conecta a una IP, sino al **endpoint**, que sigue al [[failover]]. Lee de las réplicas, que van atrasadas, y escribe en la primary. Con Lambda, el riesgo es agotar `max_connections`: la respuesta es **RDS Proxy**, o la **Data API** para Aurora. Ver [[databases-cheat-sheet]].

> **Lo que aporta el ingest de VPC al Task 2 (Lambda):** las tres configuraciones posibles de una función respecto a la red, la trampa de la subnet pública (la [[eni|ENI]] de una Lambda **nunca** recibe IP pública), los permisos de `AWSLambdaVPCAccessExecutionRole` y el error `ENILimitReached` por agotamiento de IPs. Ver [[lambda-in-vpc]].

> ⚠️ **Huecos grandes pendientes de ingest** (el curso aún no los cubrió): ~~Lambda~~ *(cubierta por el módulo 14, 2026-10-18)*, **API Gateway**, **DynamoDB** (las bases relacionales ya están, con [[RDS]] y [[Aurora]]), **SQS/SNS**, **Step Functions**, **ElastiCache**, SDK patterns (reintentos, backoff, paginación). Son el corazón de este dominio — prioridad alta para próximos ingest.

> **Lo que aporta el módulo 14 (Lambda):** el Task 2 pasa de "solo red" a cubierto. Lo más rentable para el examen es el **modelo de invocación**, porque decide reintentos y permisos: síncrono → reintenta el cliente; asíncrono → 2 reintentos + DLQ/Destinations + resource policy; polling → execution role + batch. También la memoria como única palanca de CPU, las conexiones fuera del handler y la **concurrencia**: reserved es gratis y pone techo; provisioned cuesta y mata los cold starts. Ver [[Lambda]].
