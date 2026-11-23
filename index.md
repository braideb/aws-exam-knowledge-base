# Index — AWS Knowledge Base

> El LLM mantiene este archivo actualizado en cada ingest. Leer primero al responder queries.

**Total de páginas:** 273 (114 de conocimiento + 156 términos de glosario + 3 de examen)
**Fuentes ingestadas:** notas del curso **completas (301/301 secciones, módulos 01–19)** + 135 clippings de doc oficial (1 descartado, ver abajo)
**Última actualización:** 2026-11-16

---

## Servicios (`wiki/services/`)

| Página | Servicio | Cubre |
|--------|----------|-------|
| [[S3]] | Simple Storage Service | Buckets/objects, seguridad, versioning, performance, replication, presigned URLs, CORS, events, object lock |
| [[IAM]] | Identity and Access Management | Users, groups, roles, STS, access keys, federación, límites |
| [[EC2]] | Elastic Compute Cloud | Hub del tema: arquitectura y hosts, ciclo de vida, estados, ENI/IPs/DNS, Elastic IP, AMI y lifecycle, status checks, key pairs, bootstrapping, placement groups, enhanced networking / EBS optimized |
| [[EBS]] | Elastic Block Store | Volúmenes, tipos, snapshots incrementales, lazy restore/FSR, cifrado con DEK por volumen |
| [[EFS]] | Elastic File System | NFSv4 para Linux, mount targets por AZ (SG 2049), Regional vs One Zone, performance/throughput modes, Standard/IA/Archive, access points, Lambda + EFS |
| [[FSx]] | FSx for Windows / for Lustre | Windows: SMB, Active Directory, Single/Multi-AZ, VSS, DFS. Lustre: HPC, Scratch vs Persistent, repositorio S3 con lazy load, MDT/OST, baseline por TiB |
| [[VPC]] | Virtual Private Cloud | Default vs custom, CIDR/IPv6, subnets, DNS/DHCP, route tables, IGW, SGs y NACLs, NAT Gateway (zonal/regional), NAT64 |
| [[KMS]] | Key Management Service | KMS keys, DEKs, envelope encryption, key policies, rotación |
| [[Organizations]] | AWS Organizations | Estructura, consolidated billing, SCPs |
| [[Route53]] | Route 53 | Hub DNS: registrar vs hosting, public/private hosted zones, split-view, Resolver endpoints, records, TTL, alias, health checks; delega las routing policies en [[route53-routing-policies]] |
| [[wiki/services/CloudFormation]] | CloudFormation | Hub IaC: templates y stacks, lifecycle, StackSets, DeletionPolicy, stack roles (PassRole), change sets, custom resources; delega en los 3 conceptos y la comparación de abajo |
| [[CloudWatch]] | CloudWatch | Arquitectura (endpoint público, agent), namespaces, metrics, dimensions, resolution y retención, statistics, alarms (M of N, high resolution) |
| [[CloudWatchLogs]] | CloudWatch Logs | Log groups/streams, CloudWatch Agent en EC2, metric filters, retención, export a S3, subscriptions, agregación multi-cuenta |
| [[SSMParameterStore]] | Systems Manager Parameter Store | String/StringList/SecureString (KMS), jerarquías, versionado, tiers, parámetros públicos, referencia a Secrets Manager |
| [[SecretsManager]] | AWS Secrets Manager | Secretos cifrados con KMS, rotación con Lambda o *managed*, single vs alternating users, integración con RDS/Aurora, costo |
| [[RDS]] | Relational Database Service | DB instance en VPC, DB subnet group, costos, Multi-AZ instance vs cluster, read replicas, backups/PITR/restore, cifrado y TDE, IAM DB auth, RDS Proxy |
| [[Aurora]] | Amazon Aurora | Cluster con storage compartido (6 copias), 15 replicas, tiers, endpoints, I/O-Optimized, backtrack, fast clone, Serverless v2 (ACU, auto-pause), Global Database, Data API |
| [[XRay]] | AWS X-Ray | Distributed tracing: trace/segments/subsegments, service map, integración por servicio, annotations vs metadata |
| [[CloudTrail]] | CloudTrail | Event history, trails, tipos de evento, global service events |
| [[ECS]] | Elastic Container Service | Cluster, task/container definitions, service, los 3 roles, scaling en dos capas, placement, rolling vs blue/green |
| [[ECR]] | Elastic Container Registry | Registry/repository/tag, tag immutability, repository policy, scanning (Inspector), lifecycle policies, push |
| [[EKS]] | Elastic Kubernetes Service | Kubernetes 101 (pods, control plane, nodes), nodes self-managed/managed/Fargate, IRSA/Pod Identity, arquitectura de red |
| [[CloudFront]] | CloudFront | Hub CDN: arquitectura (edge, regional edge cache), behaviours, origins y origin groups, OAC/OAI, HTTPS y SNI, geo restriction, field-level encryption; delega caching, contenido privado y lógica en el edge |
| [[ACM]] | AWS Certificate Manager | Generado vs importado (renovación), DNS validation, regional + us-east-1 para CloudFront, servicios integrados (no EC2) |
| [[Lambda]] | AWS Lambda | Hub serverless: ciclo de vida y cold starts, handler/event/context, límites, env vars, monitoring/logging/tracing, layers, container images, ALB y Function URLs; delega invocación, concurrencia, versiones, red y permisos |
| [[SAM]] | Serverless Application Model | Transform de CFN, recursos `AWS::Serverless::*`, comandos `sam`, `AutoPublishAlias` + `DeploymentPreference` |
| [[CodeCommit]] | AWS CodeCommit | Repos Git administrados, autenticación (Git credentials / SSH / GRC), proteger `main`, notification rules vs triggers |
| [[CodeBuild]] | AWS CodeBuild | Build as a service, `buildspec.yml` (fases, env, artifacts, reports, cache), VPC, local agent, privileged mode |
| [[CodeDeploy]] | AWS CodeDeploy | Application/deployment group/config/revision, EC2/on-prem/Lambda/ECS, appspec, hooks, agent, rollback |
| [[CodePipeline]] | AWS CodePipeline | Orquestador: stages/actions, artifacts en S3, EventBridge, V1 vs V2, manual approval, cross-account |
| [[EventBridge]] | EventBridge | Event router: buses (default, custom, partner), reglas de patrón y schedule, `PutEvents`, sintaxis de patterns, input transformer, permisos de targets, reintentos y DLQ, archive/replay, schema registry, API destinations, Scheduler, Pipes, integración con S3 |
| [[APIGateway]] | Amazon API Gateway | Hub de APIs: resources/methods/stages, endpoint types, throttling, caching, CORS, monitoreo (`Latency` vs `IntegrationLatency`), custom domains, OpenAPI, códigos de error; delega tipos de API, integraciones, stages y seguridad |
| [[ElasticBeanstalk]] | AWS Elastic Beanstalk | Hub PaaS: application/version/environment/tier, worker tier, plataformas (y las retiradas), blue/green con CNAME swap, RDS fuera del environment, roles, secretos, cloning, EB CLI, Docker; delega deployment policies y personalización |
| [[DynamoDB]] | Amazon DynamoDB | Hub NoSQL: tablas/items/claves, 400 KB, acceso y cifrado, backups y PITR, global tables, TTL; delega capacidad, operaciones, índices, streams y DAX |
| [[ElastiCache]] | Amazon ElastiCache | Caché en memoria (Redis/Valkey, Memcached): read-heavy, sesiones off-host, requiere cambios de código, Serverless; delega estrategias y motores |
| [[SQS]] | Simple Queue Service | Hub de colas: visibility timeout, APIs (`ReceiptHandle`), short vs long polling y costo por request, retención, cifrado, queue policy, delay queues, DLQ y redrive, Extended Client Library, métricas; delega Standard vs FIFO |
| [[SNS]] | Simple Notification Service | Pub/sub: topics, publishers y subscribers, filter policies, fanout SNS → SQS (queue policy, KMS, raw delivery), FIFO topics, reintentos y DLQ por suscripción, tamaño de mensaje |
| [[StepFunctions]] | AWS Step Functions | State machines: por qué existen (límites de Lambda), Standard vs Express, estados, ASL, Retry/Catch y errores `States.*`, JSONPath, patrones de integración (`.sync`, `.waitForTaskToken`), Distributed Map, la demo Pet-Cuddle-O-Tron |
| [[Kinesis]] | Amazon Kinesis | Hub de streaming: Data Streams (shards, partition key, `ProvisionedThroughputExceededException`, resharding, KPL/KCL, enhanced fan-out, Lambda como consumidor), Firehose y Data Analytics en resumen; delega las comparaciones |
| [[Cognito]] | Amazon Cognito | User pools (tokens, app clients, Lambda triggers, planes) e identity pools (roles, trust policy, carpeta por usuario en S3), las tres arquitecturas, la demo de web identity federation |
| [[Athena]] | Amazon Athena | SQL serverless sobre S3, schema-on-read, Glue Data Catalog, costo por TB escaneado (Parquet/particiones), logs de AWS, Federated Query |

---

## Conceptos (`wiki/concepts/`)

| Página | Concepto |
|--------|----------|
| [[global-infrastructure]] | Regions, AZs, edge locations, zonas de red, niveles de resiliencia |
| [[aws-account]] | AWS Account, root user, MFA, multi-account |
| [[shared-responsibility-model]] | Responsabilidad AWS vs cliente por modelo de servicio |
| [[ha-ft-dr]] | High Availability vs Fault Tolerance vs Disaster Recovery, RPO/RTO |
| [[iam-policy-evaluation]] | Anatomía de policies, Deny>Allow>Default, combinación de los 9 tipos |
| [[arn]] | Formato ARN, wildcards, bucket vs objects |
| [[aws-cli]] | CLI v2, named profiles, cadena de credenciales, acceso programático |
| [[observability-costs]] | Qué es gratis y qué se cobra en gobierno/observabilidad, los 3 motores de costo, cómo controlarlos |
| [[vpc-design]] | Sizing y estructura de una VPC: rangos a evitar, AZs × tiers, tamaños de VPC, plan por region/cuenta |
| [[vpc-endpoints]] | Acceso privado a servicios AWS: gateway vs interface, PrivateLink, endpoint policy, private DNS |
| [[vpc-flow-logs]] | Metadatos del tráfico IP, formato del record, ejemplo ICMP, cómo deducir si cortó el SG o la NACL, criterio de destino |
| [[vpc-peering]] | Unir dos VPCs: no transitivo, CIDRs sin solapar, los tres pasos, qué NO hace |
| [[lambda-in-vpc]] | Las tres configuraciones de red de una función, la trampa de la subnet pública, ENILimitReached |
| [[storage-types]] | DAS vs NAS, block/file/object, efímero vs persistente, IOPS × block size = throughput |
| [[virtualization]] | De la binary translation a SR-IOV y Nitro; por qué el cifrado de EBS no pesa |
| [[ec2-instance-types]] | Las cinco categorías y el esquema de nombres `R5dn.8xlarge` |
| [[ec2-instance-metadata]] | IMDS, `169.254.169.254`, credenciales del role, IMDSv1 vs IMDSv2 y el SSRF |
| [[ec2-bootstrapping]] | User data (solo en el primer launch, 16 KB, no seguro), boot time to service time, bootstrapping vs AMI baking |
| [[containers]] | VM vs container, image = layers read-only + R/W layer, Dockerfile, registry |
| [[databases-on-ec2]] | Base de datos self-managed en EC2: monolito vs split, cuándo se justifica, por qué no, migración a RDS |
| [[cloudformation-template]] | Anatomía de una template portable: parameters, pseudo parameters, Mappings, Conditions, Outputs, DependsOn |
| [[cloudformation-intrinsic-functions]] | `!Ref` vs `!GetAtt`, `!Join`/`!Split`, `!GetAZs`/`!Select`, `!Sub`/`!Base64`, `!Cidr`, `!FindInMap`, `!ImportValue` |
| [[cfn-init-and-signals]] | CreationPolicy/WaitCondition/cfn-signal, cfn-init (desired state), cfn-hup; por qué `CREATE_COMPLETE` miente |
| [[route53-routing-policies]] | Las 8 routing policies (simple, failover, multi-value, weighted, latency, geolocation, geoproximity, IP-based), árbol de decisión y confusiones típicas |
| [[cloudfront-caching]] | TTL (default/min/max, `max-age` vs `s-maxage`), invalidations y su costo, versioned file names, cache key y las 3 policies |
| [[lambda-invocation-models]] | Síncrono / asíncrono / event source mappings: reintentos, DLQ vs Destinations, SQS y Kinesis en detalle, idempotencia |
| [[lambda-concurrency]] | Cold starts, throttling (429), reserved vs provisioned, SnapStart, métricas |
| [[lambda-versions-and-aliases]] | `$LATEST`, versiones inmutables, qualified vs unqualified ARN, aliases, weighted routing, traffic shifting con CodeDeploy |
| [[ci-cd]] | Branches y pipelines, etapas code/build/test/deploy, herramientas Code*, destinos de deploy, la demo CatPipeline |
| [[api-gateway-integrations]] | Method vs integration (4 fases), MOCK/HTTP/HTTP_PROXY/AWS/AWS_PROXY, Lambda proxy y el 502, mapping templates (VTL, SOAP), integraciones directas, VPC Link, timeout de 29 s |
| [[api-gateway-stages-and-deployments]] | Deployments inmutables, stages, rollback, stage variables + aliases de Lambda (`add-permission` por alias), canary del stage |
| [[api-gateway-security]] | IAM, resource policies, Lambda authorizers (TOKEN/REQUEST, caché), Cognito/JWT, API keys y usage plans (no son seguridad), mTLS |
| [[elastic-beanstalk-customization]] | `.ebextensions` (option_settings, Resources, commands vs container_commands), `.platform` hooks, Procfile, precedencia de opciones, HTTPS |
| [[dynamodb-capacity-and-partitions]] | RCU/WCU y su cálculo, on-demand vs provisioned, burst, particiones, hot partitions, write sharding, adaptive capacity |
| [[dynamodb-operations]] | Query vs scan, paginación, modelo de consistencia (líder, strong vs eventual), PutItem/UpdateItem, condicionales, optimistic locking, batch, transacciones |
| [[dynamodb-streams]] | View types, triggers con Lambda (event source mapping), errores por shard, Kinesis Data Streams for DynamoDB, la demo `cat-adoption` |
| [[caching-strategies]] | Lazy loading vs write-through vs TTL, eviction, sesiones off-host, dónde se cachea en AWS |
| [[event-driven-architecture]] | Monolito → tiers → colas → microservicios → event-driven (Catube), qué servicio para qué, fanout, coreografía vs orquestación |

---

## Glosario (`wiki/glossary/`)

Un archivo por **término**: definición corta y atómica de la jerga que aparece suelta en el resto de la wiki. No duplica páginas existentes — si el término ya es un servicio o concepto, se linkea esa página. Convenciones y criterio de corte en `CLAUDE.md` → *Páginas de glosario*.

**Resiliencia e infraestructura**
[[globally-resilient]] · [[region-resilient]] · [[az-resilient]] · [[edge-location]] · [[blast-radius]] · [[fault-domain]] · [[single-point-of-failure]] · [[data-sovereignty]] · [[multi-az]] · [[failover]] · [[sla]] · [[rpo]] · [[rto]]

**Modelos de servicio**
[[iaas]] · [[paas]] · [[saas]] · [[serverless]] · [[hypervisor]] · [[dbaas]]

**Planos de operación**
[[control-plane]] · [[data-plane]]

**Identidad y acceso**
[[principal]] · [[active-directory]] · [[trust-policy]] · [[permissions-boundary]] · [[least-privilege]] · [[federation]] · [[temporary-credentials]] · [[confused-deputy]] · [[instance-profile]] · [[execution-role]] · [[abac]] · [[service-linked-role]] · [[break-glass]] · [[cross-account]] · [[external-id]] · [[sigv4]] · [[jwt]]

**Cifrado y certificados**
[[envelope-encryption]] · [[data-encryption-key]] · [[encryption-context]] · [[role-separation]] · [[encryption-at-rest]] · [[transparent-data-encryption]] · [[certificate-authority]] · [[sni]]

**Almacenamiento y datos**
[[object-storage]] · [[durability]] · [[availability]] · [[eventual-consistency]] · [[strong-consistency]] · [[delete-marker]] · [[multipart-upload]] · [[prefix]] · [[worm]] · [[etag]] · [[presigned-url]] · [[ephemeral-storage]] · [[lazy-restore]] · [[lazy-loading]] · [[nfs]] · [[smb]] · [[posix]]

**Cómputo y virtualización**
[[nitro]] · [[enhanced-networking]] · [[ebs-optimized]] · [[host-affinity]] · [[golden-ami]] · [[cloud-init]] · [[hpc]]

**Serverless**
[[cold-start]] · [[hyperplane-eni]] · [[dead-letter-queue]] · [[event-source-mapping]]

**Mensajería, eventos y streaming**
[[visibility-timeout]] · [[long-polling]] · [[pub-sub]] · [[fanout]] · [[event-bus]] · [[at-least-once-delivery]] · [[poison-pill]] · [[shard]]

**Containers**
[[task-role]] · [[sidecar]] · [[dynamic-port-mapping]] · [[capacity-provider]] · [[irsa]]

**Bases de datos**
[[db-subnet-group]] · [[synchronous-replication]] · [[asynchronous-replication]] · [[replication-lag]] · [[point-in-time-recovery]] · [[connection-pooling]] · [[copy-on-write]] · [[high-watermark]] · [[acu]] · [[nosql]] · [[hot-partition]] · [[sparse-index]] · [[optimistic-locking]] · [[schema-on-read]]

**Caching**
[[write-through]] · [[sticky-sessions]]

**Arquitectura**
[[idempotency]] · [[stateless]] · [[loose-coupling]] · [[vendor-lock-in]] · [[topology-aware]]

**Deployment, CI/CD y scaling**
[[rolling-deployment]] · [[blue-green-deployment]] · [[canary-deployment]] · [[artifact]] · [[target-tracking-scaling]]

**IaC / CloudFormation**
[[desired-state-configuration]] · [[pass-role]]

**Redes y DNS**
[[cidr]] · [[zone-apex]] · [[ttl]] · [[split-horizon-dns]] · [[registrar]] · [[registry]] · [[public-subnet]] · [[longest-prefix-match]] · [[eni]] · [[elastic-ip]] · [[ip-masquerading]] · [[egress-only-internet-gateway]] · [[bastion-host]] · [[dedicated-tenancy]] · [[privatelink]] · [[prefix-list]] · [[endpoint-policy]] · [[transit-gateway]] · [[edge-to-edge-routing]] · [[traffic-mirroring]]

**Seguridad de red**
[[stateful-firewall]] · [[stateless-firewall]] · [[ephemeral-port]] · [[implicit-deny]] · [[ssrf]]

**Observabilidad y costos**
[[dimension]] · [[high-cardinality]] · [[metric-filter]] · [[custom-metric]] · [[high-resolution-metric]] · [[percentile]] · [[subscription-filter]] · [[near-real-time]] · [[distributed-tracing]]

**Límites y performance**
[[throttling]] · [[iops]] · [[throughput]] · [[burst-credit]] · [[cache-hit-ratio]] · [[soft-limit]] · [[exponential-backoff]]

### Backlog de términos pendientes

Identificados en las páginas actuales, todavía sin entrada — se van agregando en los próximos ingests:

`registrant` · `fqdn` · `role-chaining` · `zone-of-trust` · `session-policy` · `write-forwarding` · `session-pinning` · `origin-shield` · `write-sharding` · `item-collection` · `cname-swap` · `task-token` · `enhanced-fan-out`

> Ingest del 2026-11-16 (módulo 19): **10 términos nuevos** (`visibility-timeout`, `long-polling`, `pub-sub`, `fanout`, `event-bus`, `at-least-once-delivery`, `poison-pill`, `shard`, `loose-coupling` y `jwt`). Se suman al backlog `task-token` (hoy en [[StepFunctions]]) y `enhanced-fan-out` (en [[Kinesis]]). Ninguno del backlog anterior se cerró.

> Cerrados en el ingest del 2026-10-26: `strong-consistency`, `soft-limit` y `event-source-mapping`, con entrada propia. Se suman al backlog `write-sharding` e `item-collection` (hoy explicados en [[dynamodb-capacity-and-partitions]] y [[lsi-vs-gsi]]) y `cname-swap` (en [[ElasticBeanstalk]]).

> Cerrados en el ingest del 2026-10-18: `registrar`, `registry` y `hyperplane-eni`, con entrada propia. `registrant` sigue en el backlog: se explica dentro de [[Route53]]. Se suman `origin-shield` y `event-source-mapping`, que hoy se explican dentro de [[CloudFront]] y [[lambda-invocation-models]].

> Cerrados en el ingest del 2026-10-03: `rpo`, `rto` y `sigv4`, con entrada propia. Se suman al backlog `write-forwarding` (Aurora Global Database) y `session-pinning` (RDS Proxy), que hoy se explican dentro de [[Aurora]] y [[connection-pooling]].

> Cerrado en el ingest del 2026-09-30: `placement-group` **sin** entrada, porque lo cubre la comparación [[placement-groups]].

> Cerrados en el ingest del 2026-09-22: `golden-ami` (con entrada propia); `block-storage` y `file-storage` **sin** entrada, porque los cubre [[storage-types]] — la regla de `CLAUDE.md` dice linkear la página existente en vez de crear un stub duplicado.

---

## Dominios del examen (`wiki/domains/`)

### DVA-C02 — AWS Certified Developer – Associate *(examen en foco)*

| Página | Dominio | Examen | Peso | Cobertura actual |
|--------|---------|--------|------|------------------|
| [[dva-development]] | Development with AWS Services | DVA-C02 | 32% | ✅ Fuerte — Lambda, [[APIGateway]], [[DynamoDB]], caching, relacionales, containers y, con el módulo 19, **mensajería y eventos** ([[SQS]], [[SNS]], [[EventBridge]]), **[[StepFunctions]]** y **[[Kinesis]]**; falta OpenSearch |
| [[dva-security]] | Security | DVA-C02 | 26% | ✅ Fuerte — autorización de APIs ([[api-gateway-security]]), `dynamodb:LeadingKeys`, roles de Beanstalk y, con el módulo 19, **[[Cognito]]** (user pools vs identity pools) |
| [[dva-deployment]] | Deployment | DVA-C02 | 24% | ✅ Fuerte — CI/CD completo, **[[ElasticBeanstalk]]** y sus [[beanstalk-deployment-policies\|deployment policies]], **stages de API Gateway**, aliases de Lambda, SAM, CloudFormation; faltan CDK, AppConfig y Amplify |
| [[dva-troubleshooting]] | Troubleshooting and Optimization | DVA-C02 | 18% | ✅ Fuerte — códigos de API Gateway (502/504/429), throttling de DynamoDB, Beanstalk, Athena y, con el módulo 19, mensajería y streams que fallan (visibility timeout, `IteratorAge`, hot shards); faltan Logs Insights |

### DOP-C02 — AWS Certified DevOps Engineer – Professional

| Página | Dominio | Examen | Peso |
|--------|---------|--------|------|
| *pendiente* | SDLC Automation | DOP-C02 | 22% |
| *pendiente* | Configuration Management and IaC | DOP-C02 | 17% |
| *pendiente* | Resilient Cloud Solutions | DOP-C02 | 15% |
| *pendiente* | Monitoring and Logging | DOP-C02 | 15% |
| *pendiente* | Incident and Event Response | DOP-C02 | 14% |
| *pendiente* | Security and Compliance | DOP-C02 | 17% |

---

## Comparaciones (`wiki/comparisons/`)

| Página | Compara |
|--------|---------|
| [[s3-storage-classes]] | Standard / IA / One Zone-IA / Glacier x3 / Intelligent-Tiering + Lifecycle |
| [[s3-encryption]] | Client-Side vs SSE-C vs SSE-S3 vs SSE-KMS + Bucket Keys |
| [[alias-vs-cname]] | ALIAS records vs CNAME en Route 53 |
| [[security-groups-vs-nacls]] | Stateful vs stateless, SG vs NACL: nivel, allow/deny, orden de evaluación, trampas |
| [[nat-gateway-vs-nat-instance]] | NAT Gateway vs NAT instance + NAT GW zonal vs regional |
| [[gateway-vs-interface-endpoint]] | Los dos tipos de VPC endpoint: servicios, costo, seguridad, on-premises |
| [[ebs-volume-types]] | gp2 / gp3 / io1 / io2 / io2 Block Express / st1 / sc1 |
| [[instance-store-vs-ebs]] | Efímero vs persistente + la escalera de IOPS hasta el corte de los 260.000 |
| [[ec2-purchase-options]] | On-Demand / Spot / Reserved / Savings Plans / Dedicated / Capacity Reservations |
| [[horizontal-vs-vertical-scaling]] | Downtime, techo, granularidad y el requisito de sesiones off-host |
| [[placement-groups]] | Cluster vs Spread vs Partition: AZs, límites de 7, 10 Gbps single-stream, apps topology-aware |
| [[parameter-store-vs-secrets-manager]] | Rotación automática, costo, tipos, cuándo usar cada uno |
| [[ecs-ec2-vs-fargate]] | Los dos modos de cluster de ECS: qué administrás, qué pagás, placement, `awsvpc` vs `bridge`, cuándo elegir cada uno |
| [[rds-ha-options]] | Multi-AZ instance vs Multi-AZ cluster vs read replicas vs Aurora replicas vs Global Database: lecturas, failover, RPO |
| [[rds-vs-aurora]] | Storage por instancia vs cluster volume, réplicas, failover, endpoints, restore, costos, motores |
| [[rds-automated-backups-vs-snapshots]] | Retención, PITR vs punto fijo, compartir, cross-region, restore = endpoint nuevo |
| [[efs-vs-fsx]] | EFS vs FSx for Windows vs FSx for Lustre: protocolo, SO, permisos, resiliencia, palabras disparadoras |
| [[nested-stacks-vs-cross-stack-references]] | Reutilizar la template (nested) vs reutilizar la stack (cross-stack); ciclo de vida; `!ImportValue`; misma región/cuenta |
| [[signed-urls-vs-signed-cookies]] | CloudFront signed URL vs signed cookie vs S3 presigned URL: alcance, URLs, quién firma, restricciones |
| [[cloudfront-functions-vs-lambda-edge]] | Triggers, runtime, límites, red/body, costo y casos; despliegue de Lambda@Edge |
| [[execution-role-vs-resource-policy]] | Qué puede hacer la función vs quién la invoca; servicios, event source mappings, misma cuenta vs cross-account |
| [[buildspec-vs-appspec]] | CodeBuild vs CodeDeploy: nombre, ubicación, estructura, fases vs hooks, secciones por plataforma |
| [[rest-vs-http-vs-websocket-api]] | Los tres tipos de API Gateway: features, autorización, costo, cuándo cada uno; WebSocket en un vistazo |
| [[beanstalk-deployment-policies]] | All at once / Rolling / Rolling + batch / Immutable / Traffic splitting / Blue/green: downtime, capacidad, costo, rollback; configuration updates y managed updates |
| [[lsi-vs-gsi]] | Claves, cuándo se crean, cantidad, capacidad, consistencia, límite de 10 GB; backfilling y GSI que throttlea la tabla |
| [[dax-vs-elasticache]] | Caché integrada de DynamoDB (item/query cache, write-through, solo eventual) vs caché genérica que se programa |
| [[redis-vs-memcached]] | Estructuras, Multi-AZ, backups, multi-threading, transacciones; escenarios (rankings, HA) |
| [[sqs-standard-vs-fifo]] | Entrega, orden, throughput, `.fifo`, `MessageGroupId`, deduplicación de 5 min, message timers, DLQ, Lambda |
| [[sqs-vs-kinesis]] | Cola vs stream (la lente: ¿ingesta o desacople?), y la tabla SQS / SNS / EventBridge / Kinesis |
| [[kinesis-data-streams-vs-firehose]] | Data Streams vs Firehose vs Data Analytics: latencia, persistencia, destinos, capacidad, costo |
| [[cognito-user-pools-vs-identity-pools]] | JWT vs credenciales de AWS, fuentes de identidad, integración con API Gateway, las tres arquitecturas |

---

## Exámenes (`wiki/exams/`)

Material de **repaso rápido**: no reemplaza a las páginas, condensa lo que más se pregunta para la última pasada.

| Página | Cubre |
|--------|-------|
| [[vpc-cheat-sheet]] | Redes: números de memoria, escenario→respuesta, los errores más repetidos |
| [[ec2-cheat-sheet]] | Cómputo y almacenamiento: la escalera de IOPS, purchase options, IMDSv2, EFS/FSx |
| [[databases-cheat-sheet]] | Bases SQL: Multi-AZ vs réplicas, backups, cifrado, IAM DB auth, Aurora, Secrets Manager |

---

## Fuentes en `raw/`

### raw/notas curso mejorado/ (ingestadas 2026-07-18; segmentadas por sección desde 2026-07-18)

Estructura: un archivo por sección (`NN.MM Título.md`) con navegación, + índice por módulo (`NN.00 … — Índice.md`) + [[00 Índice general]].

- `01 Fundamentos de AWS/` (15 secciones) — Global Infra, VPC, EC2, S3 basics, CFN, CloudWatch, Shared Responsibility, HA/FT/DR, Route 53, DNS
- `02 Fundamentos y cuenta AWS/` (5 secciones) — Account, root user, MFA, IAM basics, access keys, CLI
- `03 IAM ACCOUNTS y AWS Organization/` (14 secciones) — IAM en profundidad, STS, Organizations, SCPs, CloudWatch Logs, CloudTrail, **precios/costos (03.14, ingestada 2026-07-24)**
- `04 S3/` (17 secciones) — S3 en profundidad, KMS, encryption, storage classes, lifecycle, replication, presigned URLs, CORS, object lock
- `05 Virtual private cloud (VPC) Basics/` (13 secciones) — VPC sizing, custom VPC, subnets, routing e IGW, stateful vs stateless, NACLs, security groups, NAT Gateway *(05.01–05.08, ingestadas 2026-09-19)*; VPC endpoints, flow logs, Lambda en VPC, peering y cheat sheet *(05.09–05.13, ingestadas 2026-09-22)*
- `06 Elastic Compute Cloud (EC2)/` (24 secciones, segmentadas e **ingestadas 2026-09-22**) — virtualización, arquitectura y resiliencia, instance types, storage refresh, EBS y sus tipos de volumen, instance store, snapshots y FSR, cifrado, ENI/IPs/DNS, Elastic IP, AMI, purchase options, status checks, scaling, IMDS, + 2 demos con comandos
- `07 Monitoring and logging/` (8 secciones, segmentadas e **ingestadas 2026-09-24**) — arquitectura de CloudWatch, namespace/datapoint/metric/dimensions, resolution/retention/statistics, alarms, arquitectura de CloudWatch Logs, subscriptions y agregación, X-Ray, VPC Flow Logs
- `08 Containers, ECS y ECR/` (10 secciones, segmentadas e **ingestadas 2026-09-28**) — virtualización vs containers, images/layers/registry, demo de Docker en EC2, ECS concepts y cluster types, EC2 vs ECS vs Fargate, demo de Fargate, ECR, Kubernetes 101, EKS
- `09 Advanced EC2/` (13 secciones, segmentadas e **ingestadas 2026-09-30**) — bootstrapping con user data, boot time to service time y AMI baking, instance roles e instance profiles, SSM Parameter Store (+ demo), CloudWatch Agent (+ demo), placement groups (overview, cluster, spread, partition), enhanced networking, EBS optimized
- `10 Databases (SQL)/` (17 secciones, segmentadas el 2026-10-02 e **ingestadas 2026-10-03**) — bases en EC2 (+ demo), RDS architecture y costos (+ demo de migración), Multi-AZ instance y cluster, backups y restore, read replicas (+ demo), seguridad y TDE, IAM DB auth, Aurora (architecture, restore/clone/backtrack, Serverless, Global Database), Secrets Manager
- `11 Advanced Storage/` (8 secciones, segmentadas e **ingestadas 2026-10-05**) — EFS (arquitectura, performance/throughput/storage classes, + demo), FSx for Windows (+ key features), FSx for Lustre (conceptos; storage, performance y arquitectura), comparativa EFS vs FSx
- `12 CloudFormation/` (18 secciones, segmentadas e **ingestadas 2026-10-10**) — physical/logical resources y lifecycle, template portable (parameters/pseudo parameters, Mappings, Conditions, Outputs, DependsOn), funciones intrínsecas, CreationPolicy/WaitConditions/cfn-signal, cfn-init, cfn-hup (+ demo con 3 templates), nested stacks, cross-stack references, StackSets, DeletionPolicy, stack roles, change sets, custom resources
- `13 R53 y CloudFront/` (25 secciones, segmentadas e **ingestadas 2026-10-18**) — hosted zones públicas/privadas, CNAME vs alias, health checks, las routing policies, interoperabilidad, arquitectura de CloudFront, behaviours, TTL e invalidations, SSL/TLS y SNI, origins, ACM, OAI/OAC, signed URLs/cookies, geo restriction, field-level encryption, Lambda@Edge, extra DVA
- `14 Lambda en profundidad/` (11 secciones, segmentadas e **ingestadas 2026-10-18**) — handler y ciclo de vida (modelos de invocación, concurrencia), versions, aliases, env vars, monitoring/logging/tracing, demo de Lambda en VPC con EFS, layers, container images, ALB, resource policies, extra DVA (SAM)
- `15 AWS Developer Tools CICD/` (7 secciones, segmentadas e **ingestadas 2026-10-18**) — CI/CD con AWS Code, CodeCommit, CodePipeline, CodeBuild, CodeDeploy, demo CatPipeline (stages 0–5), extra DVA
- `16 APIs y API Gateway/` (17 secciones, segmentadas e **ingestadas 2026-10-26**) — methods/resources, tipos de API, integrations y sus tipos, mapping templates, stages y stage variables, OpenAPI, seguridad, throttling, caching, CORS, monitoreo, custom domains, códigos de error, demo Mock/Lambda/SNS, extra DVA
- `17 Elastic Beanstalk/` (20 secciones, segmentadas e **ingestadas 2026-10-26**) — arquitectura, plataformas, conceptos y worker tier, blue/green, roles y secretos, presets y EB CLI, las 6 deployment policies, configuration updates, RDS, `.ebextensions`, HTTPS, cloning, Docker, extra DVA
- `18 NoSQL Databases y DynamoDB/` (21 secciones, segmentadas e **ingestadas 2026-10-26**) — DynamoDB (conceptos, tablas, particiones, backups, capacidad, query/scan, consistencia, RCU/WCU, escrituras, LSI, GSI, streams + demo, DAX, global tables, TTL), ElastiCache (×2), Athena, extra DVA
- `19 Application Services, Event-Driven y Serverless/` (38 secciones, segmentadas e **ingestadas 2026-11-16**) — event-driven architecture, Lambda in-depth (8 secciones), EventBridge, SNS (×2), SQS (×7), Step Functions (×4), API Gateway 101 (×5), demo Pet-Cuddle-O-Tron, Kinesis Data Streams, SQS vs Kinesis, Firehose, Data Analytics, Cognito (×3), demo de web identity federation, extra DVA

> ✅ **Las 301 secciones están ingestadas.** El módulo **19** (Application Services, Event-Driven y Serverless) se ingestó el **2026-11-16**; los módulos **16, 17 y 18** (API Gateway, Elastic Beanstalk, NoSQL y DynamoDB) se ingestaron el **2026-10-26**; los **13, 14 y 15** (R53 y CloudFront, Lambda, CI/CD) se ingestaron el **2026-10-18**; el **12** (CloudFormation), el **2026-10-10**; el **11**, el **2026-10-05**; el **10**, el **2026-10-03**; el **09**, el **2026-09-30**; el **08**, el **2026-09-28**; el **07**, el **2026-09-24**. El ingest del **2026-09-22** saldó las dos deudas que quedaban: VPC 05.09–05.13 y el módulo 06 completo. Antes: el módulo **05 (05.01–05.08)** se ingestó el 2026-09-19; los módulos **02, 03 y 04** fueron expandidos por el humano el 2026-07-23/24 e ingestados el 2026-07-25; el módulo 01 se ingestó el 2026-07-23. El próximo material tiene que venir de módulos nuevos del curso (20+; `raw/notas curso/Scaling, Load Balancing & High Availability.md` todavía es transcripción cruda sin segmentar) o de clippings nuevos. `raw/definiciones/` existe pero está **vacía**.

Cada página wiki cita en `sources` los **segmentos específicos** que la alimentan.

### raw/doc oficial/ (136 archivos de doc oficial AWS, curados)

Complementan las notas con límites numéricos, permisos exactos y features no cubiertas por el curso. Citados en el frontmatter `sources` de cada página que los usa.

- 28 clippings ingestados 2026-07-18 (primer lote).
- 21 clippings ingestados 2026-07-19 (segundo lote): S3 Access Points (6), Block Public Access, condition keys de bucket policies, MFA Delete, Versioning, Batch Operations, KMS Grants y Multi-Region keys, IAM permissions boundaries / STS / Access Analyzer, SCPs y su evaluación, CloudTrail events + log file integrity, metric filters de CloudWatch Logs.
- 37 clippings ingestados 2026-09-19 (tercer lote, **Amazon VPC**): qué es y cómo funciona, connectivity options, CIDR blocks/IP addressing/subnets, DNS (Route 53 Resolver, atributos), DHCP option sets (3), route tables y prioridad de rutas, internet gateway, NAT devices/NAT gateways/regional NAT/NAT64/NAT instance, comparativa NAT, security groups (8), NACLs, infrastructure security.
- 49 clippings ingestados 2026-10-03 (cuarto lote, **bases de datos SQL**): RDS (qué es, Multi-AZ, read replicas cross-region, PITR, cifrado, snapshots cifrados, IAM DB auth ×5, RDS Proxy ×3, conexión con Lambda, guía de HA), Aurora (qué es ×2, storage, 256 TiB, endpoints ×4, backtrack, cloning ×2, Serverless ×5, Global Database, Data API ×3, promote de réplicas), Secrets Manager (managed rotation, single/alternating users, multi-user, password management de RDS), Prescriptive Guidance (RDS, WKLD.03) y **Parameter Store**.
  - **Descartado:** `AWS Prescriptive Guidance.md` no tiene contenido técnico (es el índice de "Industry solutions"). Hay **2 duplicados**: `What is Amazon Aurora 1.md` y `Connect to an RDS PostgreSQL instance using IAM authentication 1.md`, idénticos a sus pares sin "1".
  - **Correcciones al curso que trajo este lote:** read replicas **15** (no 5), Aurora hasta **256 TiB** con *dynamic resizing* (la high watermark quedó vieja), IAM DB auth solo en MySQL/MariaDB/PostgreSQL, Multi-AZ cluster solo MySQL/PostgreSQL, Data API también en clusters provisioned, motor **Db2** en RDS.

> ⚠️ **No hay clippings de EC2 ni EBS.** [[ec2-bootstrapping]] y [[placement-groups]] (módulo 09) salen solo del curso. Systems Manager ya tiene uno: el de Parameter Store, ingestado el 2026-10-03 en [[SSMParameterStore]]. El ingest del 2026-09-22 se apoyó **solo en las notas del curso**, sin contraste contra doc oficial. Las páginas de EC2/EBS marcan con `⚠️ Outdated` lo que se sabe desactualizado (IMDSv2, cobro de IPv4 públicas, auto-recovery por defecto, generaciones de instance types), pero conviene traer clippings de Amazon EC2 y EBS para cruzar límites numéricos.

> ⚠️ **Tampoco hay clippings de ECS, ECR ni EKS:** [[ECS]], [[ECR]], [[EKS]] y [[ecs-ec2-vs-fargate]] salen solo del curso (módulo 08) y marcan aparte lo que no viene de la nota.

> ⚠️ **Tampoco hay clippings de EFS ni de FSx:** [[EFS]], [[FSx]] y [[efs-vs-fsx]] salen del curso (módulo 11). Los complementos (access points, Lambda + EFS, rendimiento actual de FSx for Windows, Lustre Persistent_2) se contrastaron con doc oficial online y se citan con link en la página, no con clipping en `raw/`.

> ⚠️ **Tampoco hay clippings de X-Ray, ni de las subscriptions/export de CloudWatch Logs.** [[XRay]] sale solo del curso (07.07); los complementos que no vienen de la slide (daemon UDP 2000, sampling, annotations) están marcados como tales.

> ⚠️ **Tampoco hay clippings de CloudFormation.** [[wiki/services/CloudFormation]] y sus conceptos ([[cloudformation-template]], [[cloudformation-intrinsic-functions]], [[cfn-init-and-signals]], [[nested-stacks-vs-cross-stack-references]]) salen **solo del curso** (módulo 12). El dato "**500 recursos por stack**" conviene cruzarlo contra doc oficial cuando entren clippings de CloudFormation.

> ⚠️ **Tampoco hay clippings de Lambda, SAM, ACM ni de las Developer Tools (CodeCommit/Build/Deploy/Pipeline).** Las páginas de los módulos 13–15 salen del curso y de los **agregados DVA** de las notas, que el humano integró como texto normal. Hay datos recientes que conviene cruzar con doc oficial: certificados exportables de ACM (2025), estado de CodeCommit (2024/2025), payload asíncrono de 1 MB (2025) y SnapStart para Python/.NET (2024). De CloudFront y Route 53 sí hay clippings (OAC, alias, record types), ya citados.

> ⚠️ **Tampoco hay clippings de SQS, SNS, Step Functions, Kinesis, Cognito ni de EventBridge** (fuera de su integración con S3). Las 10 páginas nuevas del módulo 19 salen del curso y de los agregados DVA. Datos recientes que conviene cruzar: mensajes de 1 MiB en SQS (2025) y SNS (2026), evento de 1 MB en EventBridge (2026), registros de 10 MiB en Kinesis (2025), discontinuación de Kinesis Data Analytics for SQL (2025–2026), JSONata en Step Functions (2024), managed login y planes de Cognito (2024).

> ⚠️ **Tampoco hay clippings de API Gateway, Elastic Beanstalk, DynamoDB, ElastiCache ni Athena.** Las 18 páginas de los módulos 16–18 salen del curso y de los agregados DVA. Datos recientes que conviene cruzar: VPC Link V2 y aumento del timeout de 29 s en API Gateway, plataformas retiradas y Cluster Mode de Beanstalk, precio de on-demand y PITR configurable en DynamoDB, multi-Region strong consistency, Valkey y el precio de Athena.

Los task statements oficiales citados en las 4 páginas de `wiki/domains/` vienen del [AWS Certified Developer - Associate (DVA-C02) — Exam Guide oficial](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html).
