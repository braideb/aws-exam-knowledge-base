---
title: "DVA-C02 · Dominio 1: Development with AWS Services"
category: domain
tags: [dva-c02, development, serverless, apis, sdk]
exam: [DVA-C02]
sources: ["https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html"]
updated: 2026-11-16
---

# DVA-C02 · Dominio 1 — Development with AWS Services

## Peso en el examen

**32%** — el dominio más pesado del examen.

## Resumen de lo que el examen evalúa

Desarrollar código para aplicaciones hospedadas en AWS: arquitecturas event-driven (donde la [[idempotency|idempotencia]] es clave), uso de APIs/SDK/CLI, patrones [[serverless]] (Lambda), y uso de data stores desde el código ([[DynamoDB]], S3, [[ElastiCache]]).

## Task statements oficiales (exam guide)

**Task 1 — Desarrollar código para apps en AWS**: patrones de arquitectura (event-driven, microservicios, fanout, coreografía/orquestación), stateful vs stateless, acoplamiento fuerte vs débil, sync vs async, crear/extender APIs (validación, transformaciones), unit tests ([[SAM]]), messaging, SDKs/APIs de AWS, streaming, EventBridge para event-driven, resiliencia ante terceros (retries, circuit breakers). Incluye **Amazon Q Developer** como asistente.

**Task 2 — Desarrollar código para Lambda**: acceso a recursos privados en VPC, configuración (memoria, concurrency, timeout, runtime, handler, layers, extensions, triggers, destinations), ciclo de vida de eventos y errores (Destinations, DLQ), testing, integraciones, tuning de performance, procesamiento near real-time.

**Task 3 — Usar data stores**: partition keys de alta cardinalidad, modelos de consistencia (strong vs eventual), query vs scan, keys e índices de DynamoDB, serialización, lifecycle de datos, caching, stores especializados (OpenSearch).

## Temas clave — cobertura actual

| Tema | Página | Estado |
|---|---|---|
| S3 desde el código: [[multipart-upload\|multipart]], [[presigned-url\|presigned URLs]], CORS | [[S3]] | ✅ |
| **Patrones de arquitectura** (Task 1): monolito → tiers → colas → event-driven, [[loose-coupling\|acoplamiento fuerte vs débil]], sync vs async, [[fanout]], coreografía vs orquestación | [[event-driven-architecture]] | ✅ curso (módulo 19) |
| Arquitecturas event-driven con S3 Events / **EventBridge**: buses, patrones, input transformer, archive/replay, Scheduler, Pipes, API destinations | [[S3]], [[EventBridge]] | ✅ curso + agregado DVA (módulo 19) |
| **Messaging** (Task 1): colas SQS ([[visibility-timeout\|visibility timeout]], [[long-polling\|long polling]], Standard vs FIFO, DLQ, delay queues, Extended Client) y [[pub-sub\|pub/sub]] con SNS (filter policies, fanout, raw delivery) | [[SQS]], [[sqs-standard-vs-fifo]], [[SNS]] | ✅ curso + agregado DVA (módulo 19) |
| **Orquestación** de flujos largos: Step Functions (Standard vs Express, estados, Retry/Catch, `.waitForTaskToken`, Distributed Map) | [[StepFunctions]] | ✅ curso + agregado DVA (módulo 19) |
| **Streaming y procesamiento near real-time** (Task 1 y 2): Kinesis Data Streams ([[shard\|shards]], partition key, KPL/KCL, EFO), Firehose, Data Analytics; elegir entre SQS y Kinesis | [[Kinesis]], [[kinesis-data-streams-vs-firehose]], [[sqs-vs-kinesis]] | ✅ curso + agregado DVA (módulo 19) |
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
| **Crear y extender APIs** (Task 1): resources/methods/stages, REST vs HTTP vs WebSocket, validación (models), transformación con mapping templates, Lambda proxy (formato de respuesta, 502), integraciones directas sin Lambda | [[APIGateway]], [[rest-vs-http-vs-websocket-api]], [[api-gateway-integrations]] | ✅ curso + agregado DVA (módulo 16) |
| Patrones **sync vs async** con APIs: timeout de 29 s → encolar en SQS / Step Functions; archivos grandes con presigned URL; WebSocket para tiempo real | [[api-gateway-integrations]] | ✅ agregado DVA |
| **DynamoDB desde el código** (Task 3): partition keys de [[high-cardinality\|alta cardinalidad]] y [[hot-partition\|hot partitions]], RCU/WCU, on-demand vs provisioned | [[DynamoDB]], [[dynamodb-capacity-and-partitions]] | ✅ curso + agregado DVA (módulo 18) |
| **Query vs scan**, strong vs eventual (`ConsistentRead`), paginación, escrituras condicionales, [[optimistic-locking]], batch (`UnprocessedItems`) y transacciones | [[dynamodb-operations]] | ✅ |
| **Keys e índices** de DynamoDB: LSI vs GSI, proyecciones, [[sparse-index\|sparse]], GSI que throttlea la tabla | [[lsi-vs-gsi]] | ✅ |
| **Lifecycle de datos**: TTL, PITR, backups, export a S3, global tables | [[DynamoDB]] | ✅ |
| **Event-driven** con DynamoDB Streams + Lambda (view types, [[event-source-mapping]], errores por shard) | [[dynamodb-streams]] | ✅ curso + demo |
| **Caching** (Task 3): DAX vs ElastiCache, lazy loading / write-through / TTL, sesiones off-host, Redis vs Memcached | [[dax-vs-elasticache]], [[caching-strategies]], [[ElastiCache]], [[redis-vs-memcached]] | ✅ curso + agregado DVA |
| Consultar datos en S3 sin cargarlos (logs, exports): [[Athena]] | [[Athena]] | ✅ curso |

## Servicios más importantes para este dominio

Presentes en la wiki: [[Lambda]], [[APIGateway]], [[DynamoDB]], [[ElastiCache]], [[S3]], [[EventBridge]], [[SQS]], [[SNS]], [[StepFunctions]], [[Kinesis]], [[KMS]], [[EC2]], [[EBS]], [[ECS]], [[SSMParameterStore]], [[RDS]], [[Aurora]], [[SecretsManager]], [[EFS]], [[FSx]], [[CloudFront]], [[Athena]].

> **Lo que aporta el módulo 10 (bases SQL):** la app nunca se conecta a una IP, sino al **endpoint**, que sigue al [[failover]]. Lee de las réplicas, que van atrasadas, y escribe en la primary. Con Lambda, el riesgo es agotar `max_connections`: la respuesta es **RDS Proxy**, o la **Data API** para Aurora. Ver [[databases-cheat-sheet]].

> **Lo que aporta el ingest de VPC al Task 2 (Lambda):** las tres configuraciones posibles de una función respecto a la red, la trampa de la subnet pública (la [[eni|ENI]] de una Lambda **nunca** recibe IP pública), los permisos de `AWSLambdaVPCAccessExecutionRole` y el error `ENILimitReached` por agotamiento de IPs. Ver [[lambda-in-vpc]].

> ⚠️ **Huecos pendientes de ingest** (actualizado 2026-11-16): ~~Lambda~~ *(módulo 14)*, ~~API Gateway~~ *(módulo 16)*, ~~DynamoDB~~ y ~~ElastiCache~~ *(módulo 18)*, ~~SDK patterns: reintentos, backoff, paginación~~ *([[exponential-backoff]], [[dynamodb-operations]])*, ~~SQS/SNS~~, ~~Step Functions~~ y ~~Kinesis~~ *(módulo 19)*. Siguen pendientes **OpenSearch**, **circuit breakers** y resiliencia ante terceros, y **Amazon Q Developer**. Ninguna página del módulo 19 tiene contraste con doc oficial.

> **Lo que aporta el módulo 19 (Application Services):** el Task 1 queda cubierto. La decisión que más rinde es **qué servicio de mensajería**: desacoplar o worker pool → **SQS**; un evento a muchos → **SNS** (fanout); ruteo por contenido y eventos de AWS → **EventBridge**; ingesta masiva con varios consumidores y replay → **Kinesis**; flujo con pasos y esperas → **Step Functions**. En SQS, casi todo se responde con el **visibility timeout**, el **long polling**, la **DLQ** y **FIFO vs Standard**. Ver [[sqs-vs-kinesis]] y [[event-driven-architecture]].

> **Lo que aporta el módulo 16 (API Gateway):** el Task 1 gana "crear y extender APIs". Lo más rentable: elegir **REST vs HTTP vs WebSocket** (REST si hay API keys, caching, WAF, validación o private; si no, HTTP), el **formato exacto de Lambda proxy** (body string → si no, 502), **method = cliente / integration = backend**, que **nada se publica sin desplegar en un stage**, y el timeout de **29 s** que obliga a patrones asíncronos. Ver [[APIGateway]].

> **Lo que aporta el módulo 18 ([[nosql|NoSQL]]):** el Task 3 queda cubierto casi entero. DynamoDB se entiende con tres ideas: **capacidad = velocidad** que se reparte entre particiones (de ahí las hot partitions y la cardinalidad), **query por clave vs scan de toda la tabla**, y **eventual por default** (strong cuesta el doble y no existe en GSI). Para caché: **DAX** si es DynamoDB y no querés tocar código; **ElastiCache** para todo lo demás, sabiendo que exige programar lazy loading / write-through. Ver [[DynamoDB]] y [[caching-strategies]].

> **Lo que aporta el módulo 14 (Lambda):** el Task 2 pasa de "solo red" a cubierto. Lo más rentable para el examen es el **modelo de invocación**, porque decide reintentos y permisos: síncrono → reintenta el cliente; asíncrono → 2 reintentos + DLQ/Destinations + resource policy; polling → execution role + batch. También la memoria como única palanca de CPU, las conexiones fuera del handler y la **concurrencia**: reserved es gratis y pone techo; provisioned cuesta y mata los cold starts. Ver [[Lambda]].
