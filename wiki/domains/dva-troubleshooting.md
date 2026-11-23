---
title: "DVA-C02 · Dominio 4: Troubleshooting and Optimization"
category: domain
tags: [dva-c02, troubleshooting, optimization, monitoring, logging]
exam: [DVA-C02]
sources: ["https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html"]
updated: 2026-11-16
---

# DVA-C02 · Dominio 4 — Troubleshooting and Optimization

## Peso en el examen

**18%**

## Resumen de lo que el examen evalúa

Diagnosticar y resolver problemas de aplicaciones: observabilidad (métricas, logs, trazas), análisis de fallos, y optimización de rendimiento y costos.

## Task statements oficiales (exam guide)

**Task 1 — Root cause analysis**: debuggear código, interpretar métricas/logs/**traces**, consultar logs, métricas custom (**CloudWatch Embedded Metric Format**), dashboards e insights, troubleshooting de fallos de deployment, debug de integraciones entre servicios.

**Task 2 — Instrumentar código para observabilidad**: logging vs monitoring vs **observability**, estrategia de logging efectiva, emitir métricas custom desde el código, **annotations para tracing** (X-Ray), alertas por acciones específicas, structured logging, health checks y readiness probes.

**Task 3 — Optimizar aplicaciones**: definir **concurrency**, profiling, memoria/cómputo mínimos, subscription filter policies para messaging, cache por request headers, **caching a nivel de aplicación**, optimizar uso de recursos, identificar cuellos de botella desde los logs.

## Temas clave — cobertura actual

| Tema | Página | Estado |
|---|---|---|
| Métricas, dimensions, alarms | [[CloudWatch]] | ✅ fuerte |
| Logs centralizados, [[metric-filter\|metric filters]] | [[CloudWatchLogs]] | ✅ fuerte |
| Auditoría de API, quién-hizo-qué | [[CloudTrail]] | ✅ fuerte |
| Resolution, retención, [[percentile\|percentiles]], alarms high resolution y "M out of N" | [[CloudWatch]] | ✅ fuerte |
| Métricas custom desde el código (`PutMetricData`, agent) | [[CloudWatch]], [[custom-metric]] | ✅ |
| **Tracing distribuido**: segments, service map, annotations vs metadata, daemon + IAM | [[XRay]] | ⚠️ solo curso, sin doc oficial |
| Sacar logs en vivo: [[subscription-filter\|subscription filters]], export a S3, agregación multi-cuenta | [[CloudWatchLogs]] | ✅ |
| Reaccionar a eventos (remediación): reglas, reintentos (185 veces en 24 h) y DLQ por target, archive y replay para reprocesar | [[EventBridge]] | ✅ curso + agregado DVA (módulo 19) |
| Optimización de performance en S3 (multipart, TA) | [[S3]] | ✅ |
| Optimización de costos de storage (lifecycle, classes) | [[s3-storage-classes]] | ✅ |
| Optimización de costos de observabilidad (ingesta de logs, cardinalidad) | [[observability-costs]] | ✅ |
| Resiliencia y recuperación | [[ha-ft-dr]] | ✅ |
| Fallas de conectividad: route tables, security groups, NACLs ([[ephemeral-port\|ephemeral ports]]), NAT, DNS de la VPC | [[VPC]], [[security-groups-vs-nacls]] | ✅ |
| **Diagnosticar tráfico rechazado con evidencia** (`action = REJECT`) | [[vpc-flow-logs]] | ✅ fuerte |
| Instancia que no responde: System vs Instance status check, auto-recovery | [[EC2]] | ✅ |
| Instancia `running` con 2/2 checks pero mal configurada: **user data fallido** (EC2 no lo valida; solo corre en el primer launch) | [[ec2-bootstrapping]] | ✅ |
| **Deploy de CloudFormation que falla**: `CREATE_COMPLETE` no implica "la app anda" (falta [[cfn-init-and-signals\|cfn-signal]] + CreationPolicy); un update destructivo se anticipa con **change sets** (ve el *replacement* antes de aplicar); logs del bootstrap en `cloud-init-output.log` y `cfn-init-cmd.log` | [[cfn-init-and-signals]], [[wiki/services/CloudFormation]] | ✅ solo curso |
| Métricas de **memoria/disco** y logs del SO: CloudWatch Agent + rol + config en Parameter Store | [[CloudWatchLogs]], [[CloudWatch]] | ✅ |
| La CLI usa otras credenciales aunque la instancia tenga rol (keys en disco **pisan** al [[instance-profile\|instance profile]]) | [[IAM]], [[aws-cli]] | ✅ |
| `AccessDenied` al leer un SecureString (falta `kms:Decrypt`) | [[SSMParameterStore]] | ✅ |
| Rendimiento de red entre instancias: [[enhanced-networking]], placement groups | [[placement-groups]] | ✅ |
| Volumen que "se puso lento": [[burst-credit\|créditos]] agotados de gp2 | [[ebs-volume-types]] | ✅ |
| Volumen restaurado que rinde poco al principio | [[lazy-restore]], [[EBS]] | ✅ |
| **EFS que no monta**: el SG del mount target no permite **TCP 2049** desde el cliente; Lambda sin conexión a la VPC; on-premises montando por DNS en vez de la IP del mount target | [[EFS]], [[lambda-in-vpc]] | ✅ solo curso (+ doc de Lambda) |
| Optimización de costo y rendimiento de file storage: Elastic vs Provisioned, lifecycle a IA/Archive (con retrieval fee), One Zone; Lustre Scratch vs Persistent | [[EFS]], [[FSx]] | ✅ solo curso |
| [[iops\|IOPS]] aprovisionadas que no se alcanzan (tope por instancia) | [[ebs-optimized]], [[instance-store-vs-ebs]] | ✅ |
| Lambda en VPC que falla con `ENILimitReached` o pierde internet | [[lambda-in-vpc]] | ✅ |
| Optimización de costo de cómputo | [[ec2-purchase-options]] | ✅ |
| **Task de ECS que no arranca**: no hace pull de la image o no manda logs (task [[execution-role\|execution role]]), falta capacidad en EC2 mode ([[capacity-provider]]), health checks que fallan con [[dynamic-port-mapping]] | [[ECS]], [[ecs-ec2-vs-fargate]] | ✅ solo curso |
| Tracing en containers: daemon de X-Ray como [[sidecar]] | [[XRay]], [[ECS]] | ✅ |
| Optimización de costo de containers: right-sizing de la task, Fargate Spot, `binpack` | [[ecs-ec2-vs-fargate]] | ✅ |
| **Base de datos**: `too many connections` desde Lambda (RDS Proxy), app que no vuelve tras un [[failover]] (cache de DNS), lecturas desactualizadas en una réplica ([[replication-lag]]), failover lento (lag o Aurora sin replicas) | [[RDS]], [[Aurora]], [[rds-ha-options]] | ✅ curso + doc oficial |
| Rotación de Secrets Manager que falla (la Lambda en la VPC sin endpoint ni NAT) | [[SecretsManager]], [[vpc-endpoints]] | ✅ |
| Optimización de costo de bases: Aurora Serverless v2 / auto-pause, I/O-Optimized vs Standard | [[Aurora]] | ✅ |
| **Lambda que falla o tarda**: Throttles (no cuentan como Errors), 429, cold starts (Init Duration en la línea REPORT), timeout de 3 s por defecto, logs que no aparecen (AWSLambdaBasicExecutionRole) | [[Lambda]], [[lambda-concurrency]] | ✅ curso + agregado DVA |
| **Instrumentar Lambda** (Task 2): métricas por dimensión (Executed Version), Lambda Insights, **EMF**, active tracing + annotations | [[Lambda]], [[XRay]] | ✅ curso |
| [[event-driven-architecture\|Event-driven]] que se traba: IteratorAge creciente, lote que bloquea un [[shard]], mensajes SQS duplicados ([[visibility-timeout\|visibility timeout]]) | [[lambda-invocation-models]] | ✅ agregado DVA |
| **Mensajería que falla** (módulo 19): mensajes SQS duplicados o perdidos (visibility timeout, retención de la DLQ), [[fanout]] que no llega (queue policy), `NumberOfEmptyReceives` ([[long-polling\|long polling]]), `ApproximateAgeOfOldestMessage` | [[SQS]], [[SNS]] | ✅ agregado DVA |
| **Streams que se atrasan**: `ProvisionedThroughputExceededException` (hot shard, backoff), `IteratorAge`, consumidores que se pisan (EFO), KCL con más workers que shards | [[Kinesis]] | ✅ agregado DVA |
| **Workflows que fallan**: `Retry`/`Catch`, `States.Timeout` y heartbeats, historial de Express solo en CloudWatch Logs | [[StepFunctions]] | ✅ agregado DVA |
| **Optimizar** (Task 3): memoria = CPU, concurrency, inicialización fuera del handler | [[Lambda]], [[lambda-concurrency]] | ✅ curso |
| **CloudFront**: cache hit ratio bajo (cache key, TTL, Origin Shield), usuarios con la versión vieja, 502 por certificado del origin, 403 de S3/OAC/geo restriction | [[cloudfront-caching]], [[CloudFront]] | ✅ curso |
| **DNS**: health checks de recursos privados (CloudWatch Alarm), private hosted zone que no resuelve, NS que no propagan | [[Route53]] | ✅ curso |
| **Deploys que fallan**: *buildspec.yml does not exist*, agent de CodeDeploy caído, instance profile sin S3, timeout de hooks, pipeline que no arranca (regla de EventBridge), action fallida (service role) | [[CodeBuild]], [[CodeDeploy]], [[CodePipeline]] | ✅ solo curso |
| **Errores de [[APIGateway\|API Gateway]]**: 400 (validación), 401/403 (authorizer, API key, "Missing Authentication Token"), 429 (throttling), **502** (respuesta de Lambda proxy mal formada), **504** (timeout de 29 s); `Latency` vs `IntegrationLatency`; execution vs access logs; CORS con Lambda proxy | [[APIGateway]], [[api-gateway-integrations]] | ✅ agregado DVA (módulo 16) |
| **Optimizar APIs**: caching por stage (cache keys, TTL, invalidación), throttling por stage/method, HTTP API más barata | [[APIGateway]], [[rest-vs-http-vs-websocket-api]] | ✅ |
| **[[DynamoDB]] que throttlea**: hot partition, burst agotado (`ProvisionedThroughputExceededException` → [[exponential-backoff]]), **GSI sin WCU** (`WriteThrottleEvents`), cálculo de RCU/WCU | [[dynamodb-capacity-and-partitions]], [[lsi-vs-gsi]] | ✅ curso + agregado DVA (módulo 18) |
| Optimización de lecturas: query en vez de scan, proyecciones, eventual (mitad de RCU), DAX / [[ElastiCache]], TTL para no pagar datos viejos | [[dynamodb-operations]], [[dax-vs-elasticache]], [[caching-strategies]] | ✅ |
| Streams que se traban (lote que bloquea el shard, IteratorAge) | [[dynamodb-streams]] | ✅ |
| **[[ElasticBeanstalk\|Beanstalk]]**: worker que procesa dos veces (visibility timeout), "Too many application versions", setting de `.ebextensions` que no se aplica (precedencia), logs que se borran a los 15 min | [[ElasticBeanstalk]], [[elastic-beanstalk-customization]] | ✅ curso + agregado DVA (módulo 17) |
| Analizar logs archivados en S3 con SQL (CloudTrail, VPC Flow Logs, ALB) | [[Athena]] | ✅ curso |

## Servicios más importantes para este dominio

[[CloudWatch]], [[CloudWatchLogs]], [[XRay]], [[CloudTrail]], [[EventBridge]], [[Lambda]] — todos con página. Con el módulo 19 se suman [[SQS]], [[Kinesis]] y [[StepFunctions]] como objeto de diagnóstico. Se suman [[EC2]] y [[EBS]] como objeto de diagnóstico, y [[ECS]] para containers.

> **Las tres patas de la observabilidad:** métricas ([[CloudWatch]]: *cuánto*), logs ([[CloudWatchLogs]]: *qué pasó*) y trazas ([[XRay]]: *por dónde pasó la request y cuánto tardó cada tramo* — [[distributed-tracing]]). "Quién hizo qué" no es ninguna de las tres: es auditoría, [[CloudTrail]].

> **El razonamiento de troubleshooting que más rinde:** los [[vpc-flow-logs|flow logs]] dicen *que* se bloqueó, no *quién*. Si se ve el **request ACCEPT y la respuesta REJECT**, corta la **NACL** (le falta la regla outbound de ephemeral ports); si se ve **solo el request REJECT**, puede ser el SG o la NACL de entrada. Y para ver el **contenido** de los paquetes no sirven los flow logs: hace falta [[traffic-mirroring|Traffic Mirroring]].

> ⚠️ **Huecos pendientes de ingest** (actualizado 2026-10-26): clippings de doc oficial de **X-Ray**, **Lambda**, **API Gateway** y **DynamoDB**, CloudWatch **Logs Insights**, ServiceLens. *Los errores de API Gateway quedaron cubiertos con el módulo 16; los de Lambda ([[throttling]], cold starts, logs faltantes, IteratorAge) y EMF, con el 14.*

> **Lo que aporta el ingest de los módulos 16–18:** dos tablas de códigos que conviene saber de memoria. En **API Gateway**: 502 = la respuesta de la Lambda está mal formada, 504 = pasaron los 29 s, 429 = throttling, y el 403 "Missing Authentication Token" suele ser una ruta que no existe. En **DynamoDB**: si hay throttling con capacidad de sobra, es una **hot partition** o un **GSI sin WCU**, no falta de capacidad en la tabla.

> **Lo que aporta el módulo 19:** tres métricas que resuelven la mayoría de los escenarios de mensajería. **`ApproximateAgeOfOldestMessage`** (SQS) sube → los consumidores no dan abasto o están trabados. **`IteratorAge`** (Lambda sobre Kinesis o DynamoDB Streams) sube → la función se atrasa respecto del stream. **`NumberOfEmptyReceives`** alto → falta long polling. Y "procesado dos veces" casi siempre es un **visibility timeout** corto.
