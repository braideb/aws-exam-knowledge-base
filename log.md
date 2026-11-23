# Log — AWS Knowledge Base

> Append-only. Formato de cabecera: `## [YYYY-MM-DD] tipo | descripción`
> Tipos: `setup` | `ingest` | `query` | `lint` | `update`

---

## [2026-06-13] setup | Inicialización de la knowledge base

- Creada estructura de carpetas: `raw/`, `wiki/services/`, `wiki/concepts/`, `wiki/domains/`, `wiki/comparisons/`, `wiki/exams/`
- Creado `CLAUDE.md` con schema, convenciones y flujos de trabajo
- Creado `index.md` (catálogo vacío)
- Creado `log.md` (este archivo)
- Examen en foco: **DOP-C02** — AWS Certified DevOps Engineer – Professional
- Próximos exámenes en cola: SAA-C03, DVA-C02
- Estado: wiki vacía, lista para primer ingest

---

## [2026-09-19] ingest | Módulo 05 VPC + 37 clippings de doc oficial de Amazon VPC

**Fuentes:**
- `raw/notas curso mejorado/05 Virtual private cloud (VPC) Basics/` — 8 secciones nuevas (05.01–05.08), segmentadas el mismo día desde `raw/notas curso/Virtual private cloud (VPC) Basics.md`.
- `raw/doc oficial/` — 37 clippings nuevos de Amazon VPC (tercer lote; total 86).
- Chequeo de modificados: ninguna fuente ya ingestada cambió (los mtime de 01.00/01.01/01.04 se movieron, pero `git diff` no muestra cambios).

**Páginas nuevas (3):** [[vpc-design]] (concept), [[security-groups-vs-nacls]] y [[nat-gateway-vs-nat-instance]] (comparisons).

**Páginas actualizadas:** [[VPC]] (reescrita y ampliada de 82 a ~270 líneas: CIDR/IPv6, subnets, DNS/DHCP, routing, IGW, bastion, SGs, NACLs, NAT GW zonal/regional, NAT64, demos), [[EC2]] (integración), [[dva-development]] (Lambda en VPC), [[dva-troubleshooting]] (fallas de conectividad).

**Glosario (+12):** [[ephemeral-port]] · [[stateful-firewall]] · [[stateless-firewall]] · [[implicit-deny]] · [[eni]] · [[elastic-ip]] · [[public-subnet]] · [[bastion-host]] · [[longest-prefix-match]] · [[ip-masquerading]] · [[egress-only-internet-gateway]] · [[dedicated-tenancy]]. Backlinks actualizados en [[cidr]], [[az-resilient]], [[region-resilient]], [[multi-az]], [[single-point-of-failure]].

**Contradicciones curso ↔ doc (resueltas a favor de la doc, marcadas `⚠️ Outdated` en [[VPC]]):**
- IPv6: el curso dice "un único `/56` por VPC"; la doc admite hasta 5 CIDRs IPv6 (el Amazon-provided sigue siendo `/56`).
- Local route: el curso dice que no se modifica; la doc permite rutas más específicas (CIDR completo de una subnet → NAT GW/ENI/GWLB endpoint) y reemplazar su target.
- NAT Gateway: 45 Gbps (curso) → 5 Gbps escalando a 100 Gbps (doc); existe el modo **regional** (nov-2025); hace **NAT64** con IPv6; el NAT GW no es el único que usa Elastic IPs.

**Otros:** [[index]] (96 páginas), [[guia-estudio]] (Bloque 3 → "Redes (VPC) y DNS", 6 páginas), [[demos]] (+5 demos de VPC, total 27).

## [2026-09-19] lint | Revisión completa post-ingest VPC

**Sin problemas:** 0 links rotos, 0 páginas huérfanas, las 96 páginas de `wiki/` están en [[index]], frontmatter completo y `category` coherente con la carpeta en todas.

**Corregido:**
- **Links de glosario faltantes (primera aparición sin link):** 30 en 17 páginas. En las comparaciones de VPC recién creadas: bastion, public subnet, AZ/region resilient, failover, ENI. En páginas viejas: [[S3]] (data plane, control plane, soberanía, deny implícito, serverless), [[KMS]] (confused deputy, trust policy), [[CloudFront]] (confused deputy, presigned URL), [[iam-policy-evaluation]], [[permissions-boundary]], [[s3-encryption]] (envelope encryption), [[s3-storage-classes]] (WORM), [[global-infrastructure]] (blast radius, Multi-AZ), [[Organizations]] (least privilege), [[EC2]], [[wiki/services/CloudFormation]] y [[EventBridge]] (serverless), [[multipart-upload]] (ETag), [[VPC]] (throttling), [[dva-development]] (idempotencia), [[dva-troubleshooting]] (ephemeral ports).
- **"Ver también" recíprocos:** [[least-privilege]] → [[abac]]; [[confused-deputy]] → [[cross-account]].
- **Dato desactualizado por el ingest:** [[global-infrastructure]] listaba "NAT Gateway" como AZ resilient sin matiz → ahora "NAT Gateway zonal" + mención del modo regional.

**Contradicciones:** ninguna. Se cruzaron cifras repetidas entre páginas (throughput S3 por prefijo, throttling KMS, duración STS, límites IAM, CIDR de VPC, ancho de banda NAT GW, storage classes) y coinciden.

**Pendiente (sugerencias, no aplicado):**
- Páginas viejas que no siguen la plantilla de `CLAUDE.md`: los concepts [[arn]], [[aws-account]], [[aws-cli]], [[iam-policy-evaluation]], [[observability-costs]] no tienen "Cómo aplica"/"Patrones comunes" ([[global-infrastructure]], [[ha-ft-dr]], [[shared-responsibility-model]] no tienen "Patrones comunes"); los services [[CloudTrail]], [[CloudWatch]], [[CloudWatchLogs]], [[Organizations]] no tienen "Casos de uso".
- Servicios muy mencionados sin página: **Lambda** (22 páginas), RDS, DynamoDB (12), VPC endpoints/PrivateLink, ELB (11), SNS, SQS, API Gateway, EBS. Lambda, DynamoDB, API Gateway, SQS/SNS son además huecos del DVA-C02.
- 3 entradas de "Dónde aparece" son relaciones temáticas sin mención literal en la página destino ([[object-storage]] ← [[EC2]] y [[s3-storage-classes]], [[availability]] ← [[Route53]]); se dejaron así.
- Backlog de glosario sin cambios (15 términos).

## [2026-09-19] update | Segmentación del contenido nuevo de VPC (05.09–05.13)

**Fuente:** `raw/notas curso/Virtual private cloud (VPC) Basics.md`, ampliada por el humano con 5 temas nuevos al final (líneas 680–792): VPC Endpoints, VPC Flow Logs, Lambda en una VPC, VPC Peering y el cheat sheet del módulo. Se verificó que el resto del archivo (líneas 1–679) coincide con lo ya segmentado en 05.01–05.08.

**Secciones nuevas en `raw/notas curso mejorado/05 Virtual private cloud (VPC) Basics/` (5):**
- `05.09 VPC Endpoints` — + cómo se ve la ruta con prefix list, DNS privado vs nombre propio del endpoint, nota de endpoints dualstack (`Revisar`), mención del Gateway Load Balancer Endpoint.
- `05.10 VPC Flow Logs` — + alcance y ciclo de vida (no retroactivos, inmutables, intervalo 10/1 min), tabla de campos, cómo deducir si bloqueó el SG o la NACL leyendo ACCEPT/REJECT, criterio de destino (CloudWatch Logs vs S3 vs Firehose).
- `05.11 Lambda en una VPC` — + tabla de las tres configuraciones posibles, trampa de la subnet pública, permisos `AWSLambdaVPCAccessExecutionRole`, límite de IPs libres (`ENILimitReached`).
- `05.12 VPC Peering` — + los tres pasos (aceptar, rutas en ambos lados, SG/NACL), por qué no pueden solapar los CIDRs, qué NO hace (sin edge-to-edge routing, DNS a habilitar), fórmula N×(N-1)/2.
- `05.13 Resumen para el examen (cheat sheet)` — cheat sheet con link a la sección de cada punto, tabla de números de memoria, tabla “escenario → respuesta” y los cuatro errores más repetidos.

**Actualizados:** navegación de `05.08 NAT y NAT Gateway` (ahora enlaza a 05.09), `05.00 Índice` del módulo y `00 Índice general` (módulo 05: 8 → 13 secciones). 0 links rotos.

**Pendiente:** este contenido todavía **no está ingestado en `wiki/`** — faltan VPC Endpoints, Flow Logs y Peering en [[VPC]], y los términos de glosario que introducen (privatelink, vpc-endpoint, transit-gateway, traffic-mirroring).

## [2026-09-22] update | Segmentación del módulo 06 — EC2

**Fuente:** `raw/notas curso/Elastic Compute Cloud EC2 Basics.md` (1057 líneas), módulo nuevo del curso que no tenía versión segmentada. Es la fuente más larga hasta ahora.

**Secciones nuevas en `raw/notas curso mejorado/06 Elastic Compute Cloud (EC2)/` (24):**
- **Fundamentos (06.01–06.04):** Virtualization 101 (binary translation, para-virtualization, hardware-assisted, SR-IOV/Enhanced Networking, Nitro), EC2 Architecture and Resilience (shared vs dedicated hosts, AZ-resilient, ciclo de vida stop/start vs reboot), Instance Types (5 categorías + esquema de nombres), Storage Refresh (DAS/NAS, block/file/object, IOPS × block size = throughput).
- **EBS (06.05–06.13):** basics, los tres tipos de volumen en archivo propio (gp2/gp3 con el sistema de créditos y el umbral de 1 TB · io1/io2/Block Express con el ratio IOPS/GB y el tope por instancia · st1/sc1 con bloques de 1 MB), Instance Store, la comparación Instance Store vs EBS, snapshots + lazy restore + FSR, la demo de 3 partes con sus comandos, y EBS Encryption (envelope encryption con DEK por volumen).
- **Red (06.14–06.16):** ENI y el zoológico de direcciones IP, DNS split-horizon, Elastic IP, y la demo de instalación manual de WordPress.
- **AMI y compra (06.17–06.21):** AMI lifecycle y baking; Purchase Options repartidas en On-Demand+Spot, Reserved+Savings Plans, Dedicated Hosts+Instances y Capacity Reservations.
- **Operación (06.22–06.24):** status checks y auto recovery, horizontal vs vertical scaling, Instance Metadata.

**Correcciones al original:** bloque duplicado en Instance Store (se repetía casi palabra por palabra, incluido el "Resumen mental"); párrafo de Elastic IP duplicado (callout + prosa); typos de encabezado (`Priovisioned` → `Provisioned`, `BS Snapshots` huérfano, `### ###` en la demo de WordPress); Status Checks / Scaling / Instance Metadata venían como `###` siendo temas de primer nivel.

**Agregado respecto al curso (marcado como callout separado):**
- **IMDSv2** (06.24) — la fuente solo cubre IMDSv1. Se agrega el flujo token-based (`PUT /latest/api/token` + `X-aws-ec2-metadata-token`), por qué corta el SSRF que la propia nota describe, y `HttpTokens: required`. Es material de examen y era un hueco.
- **Cobro de IPv4 públicas** (06.15) — el curso dice que se cobra la Elastic IP *ociosa*; desde feb-2024 se cobra **toda** IPv4 pública, en uso o no.
- **Auto-recovery por defecto** (06.22) — el curso lo presenta como configurable; desde 2022 viene habilitado por defecto.
- **Generaciones de instance types** (06.03) — la tabla del curso se deja intacta con una nota de que las familias siguen valiendo aunque las generaciones avanzaron.

**Solapamiento con el módulo 01 (resuelto apuntando, sin duplicar):** 06.17 AMI remite a [[01.06 Amazon Machine Image (AMI)]] para permisos/root volume/block device mapping y desarrolla solo lifecycle, baking, Marketplace y demos; 06.10 remite a la tabla de [[01.05 Elastic Compute Cloud (EC2) — Basics]] y agrega los escenarios de decisión y la escalera de IOPS.

**Actualizados:** `06.00 Índice` del módulo (nuevo) y `00 Índice general` (se agrega el bloque del módulo 06, 24 secciones). 0 links rotos, las 35 imágenes referenciadas resuelven contra `raw/assets/`.

**Pendiente:** este contenido todavía **no está ingestado en `wiki/`**. La deuda de ingest es ahora doble: VPC 05.09–05.13 (endpoints, flow logs, Lambda en VPC, peering, cheat sheet) y el módulo 06 completo — que además abre temas sin página propia: EBS, instance store, snapshots, instance types, purchase options, IMDS y scaling.

## [2026-09-22] ingest | VPC 05.09–05.13 + módulo 06 (EC2) completo

**Fuentes:** `raw/notas curso mejorado/05 …/05.09`–`05.13` (5 secciones, segmentadas el 2026-09-19) y `raw/notas curso mejorado/06 Elastic Compute Cloud (EC2)/06.01`–`06.24` (24 secciones, segmentadas hoy). Saldadas las dos deudas que arrastraba el log. Sin clippings nuevos en `doc oficial/`: **este ingest es solo de notas del curso**, sin contraste contra doc oficial.

**Páginas nuevas de conocimiento (14):**
- **VPC (5):** [[vpc-endpoints]] y [[gateway-vs-interface-endpoint]] (gateway vs interface, PrivateLink, endpoint policy, private DNS), [[vpc-flow-logs]] (metadatos, campos, cómo deducir si cortó el SG o la NACL), [[vpc-peering]] (no transitivo, CIDRs sin solapar, los 3 pasos, N×(N-1)/2), [[lambda-in-vpc]] (las 3 configuraciones, la trampa de la subnet pública, `ENILimitReached`).
- **EC2 (9):** [[EBS]] como servicio, [[ebs-volume-types]], [[instance-store-vs-ebs]], [[ec2-purchase-options]], [[horizontal-vs-vertical-scaling]], [[storage-types]], [[ec2-instance-types]], [[ec2-instance-metadata]], [[virtualization]].

**Páginas de examen (2), estrena `wiki/exams/`:** [[vpc-cheat-sheet]] (adaptado de 05.13, relinkeado a la wiki) y [[ec2-cheat-sheet]] (destilado propio del módulo 06 — el curso no lo trae).

**Decisiones de estructura:**
- **[[EC2]] reescrita como hub.** Pasó de 110 a ~210 líneas sumando arquitectura y hosts, ciclo de vida, ENI/IPs/DNS y split-horizon, Elastic IP, AMI lifecycle y status checks — y **delegando** los 9 subtemas grandes en vez de desarrollarlos, para no convertirla en una página de 600 líneas.
- **Lambda va como concept, no como service.** La fuente solo cubre el ángulo de red; abrir `services/Lambda.md` con eso sería un stub que miente sobre la cobertura. Sigue siendo el hueco #1 de [[dva-development]].
- **[[storage-types]] como página bisagra** entre EBS, S3 y EC2: cierra `block-storage` y `file-storage` del backlog de glosario **sin** entrada propia, aplicando la regla de `CLAUDE.md` de linkear la página existente en vez de duplicar un stub.

**Glosario (+18, total 83):** [[privatelink]] · [[prefix-list]] · [[endpoint-policy]] · [[transit-gateway]] · [[traffic-mirroring]] · [[edge-to-edge-routing]] · [[execution-role]] · [[iops]] · [[throughput]] · [[burst-credit]] · [[ephemeral-storage]] · [[lazy-restore]] · [[ebs-optimized]] · [[enhanced-networking]] · [[nitro]] · [[host-affinity]] · [[golden-ami]] · [[stateless]]. Backlinks actualizados en 18 entradas existentes ([[eni]], [[elastic-ip]], [[instance-profile]], [[envelope-encryption]], [[hypervisor]]…). Backlog: `golden-ami`, `block-storage` y `file-storage` cerrados; se suman `hyperplane-eni` y `placement-group`.

**Páginas actualizadas:** [[VPC]] (la sección "Conectividad con otras redes" pasó de 6 bullets sueltos a contenido real + 7 gotchas nuevos), [[KMS]], [[S3]], [[IAM]], [[CloudWatch]], [[CloudWatchLogs]], [[vpc-design]], [[security-groups-vs-nacls]] (tabla de cómo leer un REJECT), [[nat-gateway-vs-nat-instance]] (endpoints como tercera opción), [[global-infrastructure]], [[ha-ft-dr]] (snapshots como DR), [[observability-costs]] (costos de cómputo y red).

**Dominios:** [[dva-security]] ✅ reforzada (IMDSv2/SSRF, cifrado EBS, endpoint policies) · [[dva-troubleshooting]] ✅ reforzada (flow logs, status checks, créditos de gp2, lazy restore, `ENILimitReached`) · [[dva-deployment]] ❌→⚠️ (AMI baking vs user data; ya no está vacía) · [[dva-development]] ⚠️ (Lambda en VPC con página propia; el resto del dominio sigue siendo el hueco grande).

**Actualizaciones posteriores al curso (marcadas aparte del texto del curso):**
- **IMDSv2** — la fuente solo cubre IMDSv1. Es la mitigación del SSRF que la propia nota describe; `HttpTokens: required`.
- **Cobro de toda IPv4 pública** desde feb-2024 (el curso dice solo las Elastic IP ociosas) → [[EC2]] y [[observability-costs]].
- **Auto-recovery por defecto** desde 2022 → [[EC2]].
- **Endpoints dualstack** (el curso dice "solo TCP sobre IPv4") → [[vpc-endpoints]].
- **Scheduled Reserved Instances** discontinuadas y **gp3 como default de AWS** → [[ec2-purchase-options]], [[ebs-volume-types]].
- **Generaciones de instance types** — nota sin reescribir la tabla del curso, porque lo que se evalúa es el esquema de nombres.

**Otros:** [[index]] (96 → **130** páginas: 45 de conocimiento + 83 de glosario + 2 de examen), [[guia-estudio]] (**dos reordenamientos reales**: [[storage-types]] se adelanta del bloque de S3 al de cómputo por ser prerequisito de ambos, y el Bloque 4 deja de ser una página para pasar a ser el más largo de la guía con 10), [[demos]] (+12 demos de EC2, total 27 → **39**; 05.09–05.13 no trae ninguna).

**Lint incidental:** el chequeo de escapes encontró **8 pipes de alias sin escapar dentro de tablas** en 6 páginas viejas ([[s3-storage-classes]], [[global-infrastructure]], [[ha-ft-dr]], [[iam-policy-evaluation]], [[observability-costs]], [[S3]]) — Obsidian los interpretaba como separador de celda y rompía el render. Corregidos. El lint del 2026-09-19 no los había detectado porque buscaba links faltantes, no escapes.

**Pendiente:** no hay **ningún clipping de doc oficial de EC2 ni de EBS**, así que los límites numéricos del módulo 06 están sin cruzar contra la doc — conviene traer ese lote. Huecos de contenido que siguen: **Lambda** (página de servicio), API Gateway, DynamoDB, SQS/SNS, X-Ray, Cognito, Secrets Manager y todo el stack de Code*/SAM/Beanstalk.

## [2026-09-23] ingest | Ingest profundo: re-verificación de fuentes modificadas después del 09-22

**Detección** (según el ⚠️ del flujo de Ingest): 0 archivos nunca citados (salvo los índices de módulo, que no se ingestan), pero **31 fuentes con mtime posterior al `updated:` de las páginas que las citan**. Triage:
- **01.xx / 02.xx / 03.xx / clippings de IAM, Route 53, CloudTrail, ARN** → `git diff HEAD` vacío: **idénticos al commit del 08-13**. El mtime reciente fue un touch sin cambio. Igual se abrieron y se compararon contra [[shared-responsibility-model]], [[aws-account]], [[Route53]], [[alias-vs-cname]], [[arn]], [[aws-cli]], [[CloudTrail]] e [[IAM]]: todo cubierto. Se les actualizó `updated:` para que el detector no las vuelva a marcar.
- **05.01–05.04, 05.08–05.12 y 06.16** → editados por el humano el 2026-09-23 entre 00:39 y 01:26. Entraron a git como `A`, así que git no muestra el cambio: se leyeron completos y se compararon a mano.

**Cambios reales encontrados e ingestados:**
- **05.02** — ahora dice que el IPv6 es "5 CIDRs, ampliable a 50" (antes: "un único `/56`"). **Verificado contra [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)**: es correcto. La misma página reveló un **error de la wiki**: los 5 CIDRs IPv4 **incluyen el primario** (4 secundarios por defecto, ampliable a 50); [[VPC]], [[cidr]] y [[vpc-design]] decían "hasta 5 secundarios". Corregido. También se corrigió en la tabla Default vs Custom "Muchas" → "5 por region (soft limit)".
- **05.03** — fórmula `usables = 2^(32−p) − 5` y por qué el mínimo es `/28` → [[vpc-design]]; caso de uso del DHCP option set (DNS de Active Directory) y "no hay DNS distinto por subnet" → [[VPC]].
- **05.04** — receta del IGW ahora en **6 pasos**; los **dos casos de override de la local route** (ruta más específica en una subnet route table vs reemplazar el target en una **gateway route table**) como tabla con ejemplos; **checklist de 5 pasos** para "la instancia en subnet pública no tiene internet"; bastion vs **Session Manager** (por qué es mala práctica + requisitos: SSM Agent y rol IAM) → [[VPC]] y [[bastion-host]].
- **05.08** — el cuerpo ya dice 100 Gbps y dejó de decir "único servicio con Elastic IPs"; la tabla todavía dice 45 Gbps → se reescribieron los callouts "Outdated" de [[VPC]] y [[nat-gateway-vs-nat-instance]] para reflejarlo. Se sumó la regla de decisión "servicios de AWS → endpoint, no NAT".
- **05.09–05.12** — sin contenido nuevo: el humano las marcó **"(Pendiente a revisar)"**. Se agregó un aviso ⚠️ en [[vpc-endpoints]], [[gateway-vs-interface-endpoint]], [[vpc-flow-logs]], [[lambda-in-vpc]] y [[vpc-peering]]: salen de esas secciones y **no están contrastadas con doc oficial**.
- **06.16** — solo arregla comandos de la demo de WordPress (faltaban `$` en las variables). Sin impacto en la wiki: [[EC2]] y [[demos]] solo linkean la demo.
- **Clippings de IAM** (sin cambios, pero con detalles que faltaban) → [[IAM]]: un user creado por CLI/API nace sin credenciales, `aws login`, "service account" sin keys en el código, server certificates → ACM, y que role chaining con `DurationSeconds` > 3600 falla.
- **01.12** — faltaba la columna *DC Hosted* en la tabla de [[shared-responsibility-model]].
- **Extra de la doc de cuotas**: 60 reglas por SG, 5 SGs por ENI (hasta 16), 20 reglas por NACL (hasta 40) → [[VPC]].

**Sin páginas nuevas** → [[index]] y [[guia-estudio]] sin cambios (no hubo que reubicar ni reordenar nada). Sin demos nuevas.

## [2026-09-23] lint | Revisión completa post-ingest

**Estructura:** 0 links rotos · 0 imágenes rotas · 0 páginas huérfanas · las 130 páginas en [[index]] · todas las páginas que no son glosario en [[guia-estudio]] · 0 pipes de alias sin escapar en tablas (el chequeo del 09-22 sigue sirviendo) · 0 contradicciones en los datos numéricos revisados en varias páginas (NAT GW, límites de S3, duración de STS, retención de CloudTrail, reglas de NACL, access keys).

**Corregido:**
- [[vpc-cheat-sheet]] tenía **un solo link entrante** (desde [[ec2-cheat-sheet]]); ni [[VPC]] ni [[EC2]] linkeaban a su cheat sheet. Ahora las dos lo hacen desde "Gotchas".
- **47 entradas de glosario** con backlinks reales que no figuraban en "Dónde aparece" (sobre todo desde los cheat sheets, las páginas de dominio y las páginas nuevas de EC2/VPC). Se agregó una línea "También en: …" a cada una, sin tocar las líneas escritas a mano.

**Pendiente (no se tocó; decide el humano):**
- **53 entradas de glosario con `sources: []`** — son las anteriores al 09-19. Completarlas implica rastrear de qué fuente sale cada término.
- **El log no tiene entradas entre el 06-13 y el 09-19**: los ingests de los módulos 01–04 nunca se registraron. Como el log es append-only, no se reconstruyen.
- **Problemas en `raw/` (el LLM no los edita):** (1) en 05.09, 05.12 y 05.13 el ancla `[[05.04 …#Prioridad de las routes]]` está rota — el encabezado real es "Route Tables: prioridad de routes"; (2) 05.02 línea 52 tiene un `**` suelto ("5 CIDR block IPv6 /56**"); (3) la tabla de 05.08 todavía dice "45 Gbps"; (4) 05.01: "para le ejemplo" y doble negación en "No se recomienda no usar direcciones que empiecen con 10.0".
- **Temas sin página propia, por cantidad de páginas que los mencionan:** STS (42, cubierto dentro de [[IAM]]), **Lambda (32)**, RDS (23), **DynamoDB (22)**, ELB/ALB (17), SNS (14), SQS (13), **API Gateway (10)**, Systems Manager/Session Manager (8), Direct Connect (8), Auto Scaling (5). Para DVA-C02 las prioridades siguen siendo Lambda, DynamoDB y API Gateway; Session Manager ya tiene material suficiente para una entrada de glosario o de concepto.
- **Sin clippings de doc oficial** para endpoints, flow logs, peering, Lambda en VPC, ni para EC2/EBS: los datos del curso quedan sin contrastar (sobre todo 05.09–05.12, que el humano marcó para revisar).

## [2026-09-24] ingest | Módulo 07 — Monitoring and logging (07.01–07.08)

**Fuente:** `raw/notas curso mejorado/07 Monitoring and logging/`, segmentado ese mismo día a partir de `raw/notas curso/Monitoring and logging.md` (por pedido explícito del humano). 8 secciones: arquitectura de CloudWatch, namespace/datapoint/metric/dimensions, resolution/retention/statistics, alarms, arquitectura de CloudWatch Logs, subscriptions y agregación, X-Ray, VPC Flow Logs.

**Página nueva (1):** [[XRay]] — distributed tracing, trace/segment/subsegment, service map, cómo se habilita por servicio, permisos IAM. Lleva ⚠️ de "sin contraste con doc oficial" y marca aparte los complementos que no vienen de la slide (daemon UDP 2000, sampling por defecto, annotations vs metadata, migración a OpenTelemetry).

**Páginas actualizadas:**
- [[CloudWatch]] — arquitectura (endpoint público, IGW vs interface endpoint, integración nativa vs agent, custom metrics), identidad de una métrica (Namespace + MetricName + Dimensions), agregación por dimensions solo en métricas nativas, tabla standard vs high resolution, parámetros de alarm (Period / Evaluation Periods / Datapoints to Alarm / Condition), high resolution alarms de 10/30 s, EventBridge como alarm action. +4 gotchas. Se eliminó un bullet de [[EC2]] que estaba **duplicado** en "Integración".
- [[CloudWatchLogs]] — las dos caras (ingestion/subscription), excepción regional de Route 53 → `us-east-1`, cifrado KMS por log group, tabla export a S3 vs subscription, subscriptions (componentes, destinos por latencia, máx 2 por log group), agregación multi-cuenta (destination + destination policy). +4 gotchas.
- [[vpc-flow-logs]] — "desde el punto de captura hacia abajo", ACCEPTED/REJECTED/ALL, Amazon Time Sync (`169.254.169.123`) en lo no registrado, formato del record, ejemplo ICMP (ACCEPT de entrada + REJECT de respuesta = NACL), Athena no es destino. El ⚠️ de fuente pendiente se mantiene: 07.08 confirma lo central, pero sigue siendo material del curso.
- [[dva-troubleshooting]] — 4 filas nuevas de cobertura, las "tres patas de la observabilidad", X-Ray fuera de los huecos (queda pendiente su doc oficial; se suman Logs Insights y EMF).
- [[observability-costs]], [[high-cardinality]] — links a los términos nuevos.

**Actualizaciones posteriores al curso:** export a S3 ahora admite **SSE-KMS** (el curso dice solo SSE-S3) → `⚠️ Outdated` en [[CloudWatchLogs]]; Elasticsearch → **OpenSearch**, Kinesis Data Firehose → **Amazon Data Firehose**; flow logs también a Firehose; X-Ray → OpenTelemetry/ADOT.

**Glosario (+6, total 89):** [[custom-metric]] · [[high-resolution-metric]] · [[percentile]] · [[subscription-filter]] · [[near-real-time]] · [[distributed-tracing]]. Actualizadas: [[dimension]] y [[metric-filter]] (datos nuevos y `sources` completados, que estaban vacíos), [[execution-role]], [[instance-profile]], [[cross-account]] (backlinks).

**Otros:** [[index]] (130 → **137** páginas; notas del curso 88 → **96** secciones, módulos 01–07; aviso de que no hay clippings de X-Ray), [[guia-estudio]] (**[[XRay]] entra al Bloque 6 entre Logs y CloudTrail**: métricas → logs → trazas, y recién después auditoría; lectura profunda del módulo 07 en los Bloques 3 y 6), [[demos]] (+1: Lambda & X-Ray, total **40**).

**Pendiente:** clippings de doc oficial de X-Ray y de subscriptions/export de CloudWatch Logs; Logs Insights y Embedded Metric Format (task statements del dominio 4, sin fuente todavía).

## [2026-09-24] lint | Revisión post-ingest del módulo 07

**Estructura:** 0 links rotos (el único hit, en la entrada del 09-23 de este log, es texto entre backticks que cita un ancla rota de `raw/`; es un falso positivo) · 0 imágenes rotas · 0 páginas huérfanas · las 137 páginas en [[index]] · todas las páginas que no son glosario en [[guia-estudio]] · 0 pipes de alias sin escapar en tablas (uno se detectó y se corrigió en [[observability-costs]] durante el ingest) · frontmatter completo en todas.

**Contradicciones:** ninguna. Se cruzaron la tabla de retención de métricas, basic/detailed monitoring, destinos de flow logs (CloudWatch Logs / S3 / Firehose en [[VPC]], [[vpc-cheat-sheet]] y [[vpc-flow-logs]]), la latencia de flow logs y el cifrado del export de Logs.

**Corregido:** 6 backlinks faltantes en "Dónde aparece" que venían de páginas nuevas o editadas ([[execution-role]] e [[instance-profile]] ← [[XRay]]; [[custom-metric]], [[percentile]] y [[subscription-filter]] ← [[dva-troubleshooting]]; [[cross-account]] ← [[CloudWatchLogs]] con descripción). Primera aparición linkeada de `custom metrics` y `percentile` en [[CloudWatchLogs]].

**Pendiente (no se tocó; decide el humano):**
- **51 entradas de glosario con `sources: []`** (eran 53: este ingest completó [[dimension]] y [[metric-filter]]).
- **~35 links glosario → glosario** que no figuran en "Dónde aparece" del término destino (ej. [[least-privilege]] ← 10 términos). Por convención de hecho se tratan como "Ver también" y no como backlinks; si se quieren listar, es una pasada mecánica.
- **Temas sin página propia** que ahora pesan más: **Lambda** (sigue siendo el hueco #1: X-Ray, subscriptions y Lambda en VPC la mencionan), **Kinesis/Firehose** (aparece en 5 páginas como destino, sin página), SNS, Auto Scaling.
- **Imágenes sin usar en `raw/assets/`**: 6 capturas del 2026-09-23/24 (`…022643`, `…202850`, `…203416`, `…231906`, `…235801`, `…000304`) que no aparecen en ninguna nota. Probablemente eran para el módulo 07.

## [2026-09-24] lint | Lint profundo previo al commit

Además de lo estructural (links, imágenes, huérfanas, índice, guía, pipes en tablas), esta pasada chequeó: frontmatter completo y válido (`category` coherente con la carpeta, `exam` con valores válidos, fechas ISO, **cada path de `sources` existe**), convención de nombres de archivo, code fences y tablas con columnas consistentes, **frescura** (mtime de cada fuente vs `updated:`), fuentes de `raw/` sin citar, **regla de primera aparición del glosario** y backlinks.

**Resultado final:** 0 links rotos · 0 imágenes rotas · 0 huérfanas · 0 pipes sin escapar · 0 errores de frontmatter · 0 tablas rotas · 0 fuentes sin citar · 0 páginas desactualizadas contra su fuente · backlinks convergentes (0 pendientes).

**Frescura: 8 páginas con fuente más nueva que su `updated:`** ([[aws-account]], [[aws-cli]], [[arn]], [[Route53]], [[alias-vs-cname]], [[global-infrastructure]], [[S3]], [[ip-masquerading]]). Las fuentes no cambiaron desde el commit del 08-13 (o del 09-23 en el caso de 05.08), pero varias páginas eran anteriores a ese commit, así que se abrió cada fuente y se comparó a mano. Casi todo estaba cubierto; lo que faltaba se agregó:
- [[IAM]] — prevención de filtraciones de access keys (`.gitignore`, `git-secrets`, escaneo pre-commit) y el rollback de la rotación (reactivar la key vieja si algo se rompe).
- [[Route53]] — **por qué** el CNAME está prohibido en el apex (tiene que convivir con SOA/NS) y que el PTR de una Elastic IP se pide por soporte.
- [[alias-vs-cname]] — filas "qué ve el cliente" y "health checks / routing policies".
- [[S3]] — renombrar una "carpeta" = copiar y borrar cada objeto.

**Glosario — primera aparición:** 30 términos que aparecían sin link en páginas que nunca los linkeaban (ej. [[throughput]] en [[EBS]], [[S3]] y [[CloudWatch]]; [[saas]] y [[serverless]] en [[IAM]]; [[cidr]] y [[prefix-list]] en [[security-groups-vs-nacls]]). En 18 casos (13 páginas) el link no estaba en la **primera** aparición: en 10 se movió, y en 8 se agregó en la primera aparición conservando el link posterior porque estaba en una lista de links (ej. [[transit-gateway]] y [[traffic-mirroring]] en [[VPC]], [[trust-policy]] en [[IAM]]). Se ignoraron los títulos (no se linkea dentro de un heading) y los falsos positivos: "principal" como adjetivo, "Availability" dentro de "Availability Zone", "prefix" dentro de "prefix list", "stateless" en contexto de firewall (ahí va [[stateless-firewall]], ya linkeado) y la "subscription filter policy" de SNS en [[dva-troubleshooting]], que es otro concepto.

**Glosario — backlinks:** se completaron las líneas "También en:" de "Dónde aparece". **Criterio fijado:** un término "aparece" en una página si ella lo linkea **fuera** de su propia sección "Dónde aparece". Una primera versión del script contaba también esas listas, y eso generaba recíprocos espurios ("A lista a B porque B linkea a A"); se revirtieron.

**Glosario — `sources`:** de 51 entradas con `sources: []` quedan **2**. Criterio: candidatas = fuentes de las páginas no-glosario listadas en "Dónde aparece"; se quedan las que mencionan el término literalmente (máx. 3, por cantidad de menciones). Las dos que quedan vacías, [[confused-deputy]] e [[idempotency]], **no aparecen en ninguna fuente de `raw/`**: entraron desde conocimiento general. Se dejan vacías a propósito, en vez de inventarles una fuente.

**Notas para el commit:**
- `raw/doc oficial/Transitioning objects using Amazon S3 Lifecycle…` figura como modificado en git, pero el diff normalizado está vacío: es un cambio de finales de línea hecho fuera del LLM (mtime 2026-09-24 02:30). Sin impacto en [[s3-storage-classes]].
- El único "link roto" que reporta el script está en la entrada del 2026-09-23 de este log: es texto entre backticks que cita un ancla rota de `raw/`. Es un falso positivo.
- `.obsidian/graph.json` y `.obsidian/workspace.json` son estado de la UI de Obsidian.

**Sigue pendiente (no es de lint):** clippings de doc oficial de X-Ray, EC2/EBS, endpoints/flow logs/peering; páginas de Lambda y Kinesis/Firehose; las 6 imágenes sin usar en `raw/assets/` (`…022643`, `…202850`, `…203416`, `…231906`, `…235801`, `…000304`).

## [2026-09-28] update | Segmentación del módulo 08 — Containers, ECS y ECR

**Fuente:** `raw/notas curso/Containers, ECS & ECR.md` (392 líneas, 16 imágenes), módulo nuevo del curso que no tenía versión segmentada. Se segmentó por pedido explícito del humano.

**Secciones nuevas en `raw/notas curso mejorado/08 Containers, ECS y ECR/` (10):**
- **Containers (08.01–08.03):** virtualización vs containerization (duplicación del guest OS, densidad), anatomía de image y container (Dockerfile → layers read-only + R/W layer, tabla instrucción → layer), registry y key concepts, y la demo de container of cats en EC2 con sus comandos.
- **ECS (08.04–08.07):** concepts (container definition vs task definition, sidecar/X-Ray, tabla de los **tres roles**: task / task execution / container instance, service, service auto scaling, rolling vs blue/green), cluster types (management compartido, EC2 mode con ASG y capacity provider, placement strategies/constraints, Fargate con inyección de ENI, `awsvpc`/target `ip` vs `bridge`/dynamic port mapping, costos y Fargate Spot, tabla EC2 mode vs Fargate), la tabla de decisión EC2 vs ECS (EC2) vs Fargate y la demo de Fargate.
- **ECR (08.08):** estructura registry → repository → image → tag, tag immutability, público vs privado, repository policy, scanning basic/enhanced (Inspector), lifecycle policies, comandos de push y CodeBuild con privileged mode.
- **Kubernetes y EKS (08.09–08.10):** estructura del cluster, pods, componentes del control plane y del node, resumen; EKS (dónde corre, control plane y etcd managed multi-AZ, tipos de nodes, IRSA / EKS Pod Identity, storage providers, arquitectura con ENIs inyectadas y public endpoint).

**Correcciones al original:** encabezado duplicado `## Elasti## Elastic Kubernetes Service (EKS) 101`; `**` suelto al final del párrafo del capacity provider; nota de edición "(el bloque de código también es nuevo)" en ECR; `## summary kubernetes` pasa a ser `### Resumen` de 08.09; el "Ejemplo visual" de EKS pasa a tabla + bloque "Qué muestra".

**Agregado desde los slides (no estaba en el texto):** los detalles del kube-scheduler (affinity/anti-affinity, data locality); los tipos de node de EKS (Windows, GPU, Inferentia, Bottlerocket, Outposts, Local Zones); FSx for Lustre y FSx for NetApp ONTAP como storage providers. Van en los bloques "Qué muestra".

**Imágenes:** las 16 capturas nuevas estaban en la raíz del vault. Se movieron con `git mv` a `raw/assets/`, junto al resto. Las 16 resuelven.

**Actualizados:** `08.00 Índice` del módulo (nuevo) y `00 Índice general` (bloque del módulo 08, 10 secciones). 0 links rotos (119 destinos verificados), 0 pipes de alias sin escapar en tablas.

**Pendiente:**
- La demo de Fargate (08.07) solo tiene el link de la lección, sin pasos ni comandos.
- **Todavía no está ingestado en `wiki/`**. Abre temas sin página propia: **ECS** (service), **ECR** (service), **EKS**, containers/Docker (concept) y la comparación EC2 mode vs Fargate. Para DVA-C02 lo importante es ECS: task role vs execution role, deploys y ECR.

## [2026-09-28] ingest | Módulo 08 — Containers, ECS y ECR (08.01–08.10)

**Fuente:** `raw/notas curso mejorado/08 Containers, ECS y ECR/`, segmentado hoy (ver entrada anterior). Sin clippings de doc oficial de ECS/ECR/EKS: **este ingest es solo de notas del curso**.

**Detección (según el ⚠️ del flujo de Ingest):** 10 archivos nunca citados (las 10 secciones del módulo 08). 14 fuentes marcadas como "modificadas", todas **falsos positivos**. Diez son fuentes de 01.xx/02.xx/03.xx y clippings de IAM, S3 y ARN con un solo commit y sin diff en el worktree; son las mismas que el ingest del 09-23 ya había verificado. Las otras cuatro son la URL del exam guide citada por las páginas de dominio, que no es un archivo. Se tratan en el lint de hoy.

**Páginas nuevas (5):**
- [[ECS]] (service) — building blocks (cluster, container definition vs task definition, task, service), **los tres roles** (task / task execution / container instance), cluster types, **scaling en dos capas** (service auto scaling vs capacity provider), placement strategies/constraints, rolling vs blue/green con CodeDeploy, 8 gotchas.
- [[ECR]] (service) — estructura registry → repository → image → tag, tag immutability, público vs privado, repository policy, scanning basic/enhanced (Inspector), lifecycle policies, push, CodeBuild con privileged mode.
- [[EKS]] (service) — incluye **Kubernetes 101** como sección (sin página propia: el curso lo da como base de EKS, no como tema independiente), nodes self-managed / managed / Fargate, IRSA / EKS Pod Identity, arquitectura de red.
- [[containers]] (concept) — VM vs container, image = layers read-only + R/W layer, Dockerfile, registry, comandos de la demo.
- [[ecs-ec2-vs-fargate]] (comparison) — qué administrás, qué pagás, placement, `awsvpc` + target `ip` vs `bridge` + dynamic port mapping, tabla de decisión del curso.

Las cuatro páginas de servicio/comparación llevan ⚠️ "sin contraste con doc oficial". Lo que **no viene del curso** está marcado aparte: el log driver `awslogs`, los estados `PROVISIONING`/`PENDING`, el ejemplo 100/200 de rolling, y las acciones `ecr:GetAuthorizationToken` / `ecr:BatchGetImage`.

**Glosario (+9, total 98):** [[task-role]] · [[sidecar]] · [[dynamic-port-mapping]] · [[capacity-provider]] · [[target-tracking-scaling]] · [[rolling-deployment]] · [[blue-green-deployment]] · [[vendor-lock-in]] · [[irsa]]. Backlinks agregados en 16 entradas existentes ([[eni]], [[ephemeral-port]], [[execution-role]], [[instance-profile]], [[temporary-credentials]], [[serverless]], [[control-plane]]…). No se crearon entradas para `pod` ni para los demás términos de Kubernetes: se definen en la tabla de [[EKS]], que ya es la página que los desarrolla.

**Páginas actualizadas:**
- [[IAM]] — el "mismo patrón con nombres distintos" ahora linkea [[task-role]], [[ECS]], [[irsa]] y [[EKS]].
- [[XRay]] — la fila de ECS linkea [[sidecar]] y el task role.
- [[EC2]] — ECS en integración (container instances; Fargate como alternativa).
- [[aws-cli]] — el paso 5 de la cadena de credenciales linkea [[task-role]].
- [[virtualization]] — [[containers]] como paso siguiente.
- [[ec2-purchase-options]] — Fargate linkea [[ecs-ec2-vs-fargate]].
- Glosario: [[paas]], [[serverless]], [[instance-profile]] y [[execution-role]].

**Dominios:**
- [[dva-deployment]] pasa de "mínima" a "parcial": images como artefacto, build + push en CI/CD y el primer material real de **rolling vs blue/green (canary/linear)**.
- [[dva-security]] suma los tres roles de ECS e IRSA, más la seguridad de images en ECR.
- [[dva-troubleshooting]] suma tasks que no arrancan (execution role, capacidad, dynamic port mapping), el sidecar de X-Ray y los costos de containers.
- [[dva-development]] suma los microservicios en containers.

**Otros:**
- [[index]]: 137 → **151** páginas (51 de conocimiento + 98 de glosario + 2 de examen); nuevas categorías de glosario "Containers" y "Deployment y scaling".
- [[guia-estudio]]: **bloque nuevo, 7 — Containers**, ubicado entre observabilidad e IaC, porque ECS reusa roles, ENIs/SGs, EC2, CloudWatch Logs y X-Ray. IaC pasa a ser el bloque 8.
- [[demos]]: +2 demos, 40 → **42**.

**Pendiente:** clippings de doc oficial de **ECS** (es lo más preguntado del módulo para DVA: roles, deploys, network modes) y de ECR. CodeBuild y CodeDeploy siguen sin página propia; hoy solo aparecen por su rol en ECS/ECR.

## [2026-09-28] lint | Revisión completa post-ingest del módulo 08

**Estructura:**
- 0 links rotos y 0 imágenes rotas en `wiki/`, `raw/notas curso mejorado/`, [[index]], [[guia-estudio]], [[demos]] y este log (el chequeo ignora código entre backticks).
- 0 páginas huérfanas; las 149 páginas de `wiki/` figuran en [[index]], y todas las que no son glosario figuran en [[guia-estudio]].
- 0 pipes de alias sin escapar en tablas.
- 0 contradicciones en los datos numéricos que se repiten entre páginas (NAT Gateway 5→100 Gbps, retención de Event History 90 días, límites de S3 5 TB / 5 GB, 4 KB de KMS, bloques de 16 KB / 1 MB, escalera de IOPS 3.000 / 64.000 / 256.000 / ~260.000, Savings Plans 66% / 72%, CIDR `/16`–`/28`).

**Corregido:**
- **Backlinks de glosario:** 10 links reales desde páginas que no son de glosario no figuraban en "Dónde aparece": [[task-role]] ← [[ECR]] · [[XRay]] · [[dva-development]] · [[dva-security]]; [[sidecar]] ← [[dva-development]] · [[dva-troubleshooting]]; [[capacity-provider]] y [[dynamic-port-mapping]] ← [[dva-troubleshooting]]; [[irsa]] ← [[dva-security]]; [[elastic-ip]] ← [[Route53]] (este es viejo). Se agregaron en la línea "También en".
- **Detector de modificados:** [[arn]], [[aws-account]], [[global-infrastructure]] y [[s3-storage-classes]] seguían marcadas porque el log del 09-23 las dio por verificadas pero su `updated:` nunca se actualizó ([[aws-cli]] se actualizó hoy por el ingest). Se re-verificó con git que sus fuentes no cambiaron (un solo commit, worktree limpio) y se les puso `updated: 2026-09-28`. El detector queda en **0 fuentes pendientes**. Las 4 páginas de dominio citan la URL del exam guide, que el detector no puede fechar: es esperado.

**Pendiente (no se tocó; decide el humano):**
- **97 links entre términos del glosario** que no figuran en el "Dónde aparece" del término linkeado (por ejemplo, [[least-privilege]] linkea a [[principal]]). Por convención esas relaciones van en "Ver también" y no en "Dónde aparece", así que no se consideran huecos. Si se prefiere listarlas, es un cambio masivo sobre 60+ entradas.
- **[[confused-deputy]] e [[idempotency]] siguen con `sources: []`**. Ninguna fuente de `raw/` menciona esos términos: salen del conocimiento general, no del curso ni de la doc curada. El lint del 09-23 contaba 53 entradas así; hoy quedan 2.
- **Temas sin página propia, por cantidad de páginas que los mencionan:** Lambda (38), RDS (25), DynamoDB (25), ELB/ALB (24, más relevante ahora que ECS y EKS se apoyan en él), SQS (15), SNS (15), API Gateway (11), Systems Manager / Parameter Store (9), Auto Scaling (9), Direct Connect (8), EFS (6), CodeBuild / CodeDeploy / Beanstalk (3–4). Para DVA-C02 la prioridad sigue siendo **Lambda, DynamoDB y API Gateway**; con el módulo 08, **ELB** pasa a ser el hueco más citado entre las páginas de cómputo.
- **Sin clippings de doc oficial** para ECS, ECR, EKS, X-Ray, EC2/EBS ni endpoints/flow logs/peering.
- Los problemas en `raw/` que reportó el lint del 09-23 (anclas rotas en 05.09/05.12/05.13, `**` suelto en 05.02, "45 Gbps" en la tabla de 05.08, typos de 05.01) siguen ahí: el LLM no edita `raw/` salvo pedido explícito.

## [2026-09-28] lint | Limpieza de imágenes sin usar en `raw/assets/`

**Pedido del humano:** eliminar todas las imágenes que no se usan.

**Método:** para cada imagen de `raw/assets/` se buscó su nombre (tal cual, URL-encoded y sin extensión) en todos los `.md`, `.canvas` y `.json` de `Knowledge Bases/`, no solo de `AWS/`, porque Obsidian resuelve los embeds por nombre. No cuentan como uso `workspace.json`, `graph.json` y este log, que solo las nombra como texto.

**Resultado:** 239 imágenes, 199 en uso y **40 sin ninguna referencia**. Ninguna de las 40 estaba referenciada tampoco en el último commit (`git grep` en `HEAD`), así que no es una referencia borrada por accidente. Son capturas que se pegaron y nunca se embebieron, de 2026-06-27 a 2026-09-24. Incluyen las 6 que el lint del 09-24 ya había detectado (`…022643`, `…202850`, `…203416`, `…231906`, `…235801`, `…000304`). Aquel lint contaba menos porque no cubría las carpetas de `raw/`.

**Eliminadas con `git rm`** (40): quedan **199 imágenes, todas en uso**. 0 embeds rotos después de borrar. Se pueden recuperar desde git mientras no se reescriba la historia (`git checkout HEAD -- "raw/assets/<nombre>"`).

## [2026-09-30] update | Versión mejorada del módulo 09 — Advanced EC2

**Pedido del humano:** crear la versión mejorada de `raw/notas curso/Advanced EC2.md` con el formato de los módulos anteriores.

- Nueva carpeta `raw/notas curso mejorado/09 Advanced EC2/` con el índice del módulo y **13 secciones** (09.01–09.13), con navegación, links a la wiki y callouts de examen. El contenido no se resumió: se reorganizó en tablas. Se corrigieron typos ("desafiado" → "descifrado", "AMI banking" → "AMI baking") y se agregó una nota CMK → KMS key.
- [[00 Índice general]] suma el módulo 09.

## [2026-09-30] ingest | Módulo 09 — Advanced EC2 (09.01–09.13)

**Fuentes:** las 13 secciones de `raw/notas curso mejorado/09 Advanced EC2/`. Sin clippings de doc oficial: lo que no viene del curso queda marcado como complemento.

**Páginas nuevas (4):**
- [[ec2-bootstrapping]] (concept): user data (`/latest/user-data`, solo en el primer launch, 16 KB, root/cloud-init, no seguro, si falla queda `running`), boot time to service time, bootstrapping vs AMI baking vs combinado.
- [[SSMParameterStore]] (service): tipos, SecureString + KMS (`--with-decryption` + `kms:Decrypt`), jerarquías y `get-parameters-by-path`, versionado, tiers Standard/Advanced, parámetros públicos, `/aws/reference/secretsmanager/`.
- [[parameter-store-vs-secrets-manager]] (comparison): la rotación como diferencia de examen.
- [[placement-groups]] (comparison): cluster/spread/partition, límites de 7, 10 Gbps single-stream, topology-aware.

**Páginas actualizadas:**
- [[EC2]]: secciones de bootstrapping, placement groups y rendimiento de red/EBS; gotchas; demos de WordPress con user data.
- [[IAM]]: escenario 1 en detalle (role → instance profile, CLI/CFN por separado, renovación vía STS, keys en disco que pisan al rol); demo de instance roles.
- [[ec2-instance-metadata]]: user data por el mismo endpoint, token de 6 h, hop limit 1.
- [[aws-cli]]: la trampa de las keys en la instancia.
- [[CloudWatchLogs]]: CloudWatch Agent (los 3 requisitos, log group por archivo y stream por instancia, config en SSM); demos part 1/2.
- [[CloudWatch]], [[EBS]], [[virtualization]]: una línea cada una.
- [[ec2-cheat-sheet]]: puntos, números y escenarios del módulo 09, y 3 errores frecuentes nuevos.

**Glosario:**
- **Nuevos (5):** [[cloud-init]], [[fault-domain]], [[topology-aware]], [[ssrf]] (estaba suelto en IMDS/IAM/dominios) y [[hpc]].
- **Actualizados:** [[enhanced-networking]] (ENA/Intel 82599 VF/EFA, requisito de cluster PG), [[ebs-optimized]] (on/off, default sin costo), [[instance-profile]] (CLI/CFN por separado), [[golden-ami]] (combinación 90/10) y [[blast-radius]] (spread PG).
- `placement-group` sale del backlog **sin** entrada propia: lo cubre [[placement-groups]].

**Dominios:**
- [[dva-security]]: secret management (SecureString, doble permiso, rotación → Secrets Manager) y secretos fuera del user data. **Parameter Store sale de la lista de huecos.**
- [[dva-deployment]]: bootstrapping vs baking y boot time to service time.
- [[dva-troubleshooting]]: user data fallido, métricas de memoria con el agent, keys que pisan al rol, `kms:Decrypt` y red entre instancias.
- [[dva-development]]: leer configuración desde el código.

**Otros:**
- [[index]]: 151 → **160** páginas (55 de conocimiento + 103 de glosario + 2 de examen); fuentes 119/119.
- [[guia-estudio]]: **sin bloque nuevo**, el módulo se reparte por prerequisitos.
  - Bloque 4: [[placement-groups]] (después de instance types) y [[ec2-bootstrapping]] (después del IMDS).
  - Bloque 5: Parameter Store + la comparación, después de [[KMS]].
  - Las lecturas profundas de 09.xx quedan repartidas en los bloques 2, 4, 5 y 6.
- [[demos]]: +6 demos, 42 → **48** (sección nueva "EC2 avanzado").

**Pendiente:** Secrets Manager como servicio (hoy solo existe la comparación), clippings de doc oficial de EC2/EBS/Systems Manager y un Auto Scaling que conecte AMI baking + user data con los launch templates.

## [2026-10-01] lint | Revisión completa post-ingest del módulo 09

**Estructura:** 0 links rotos y 0 imágenes rotas en `wiki/`, `raw/notas curso mejorado/`, [[index]], [[guia-estudio]], [[demos]] y este log; 0 páginas huérfanas; las 158 páginas de `wiki/` figuran en [[index]], y todas las que no son glosario ni cheat sheet figuran en [[guia-estudio]]; 0 pipes de alias sin escapar en tablas; frontmatter completo en todas. Las 13 secciones del módulo 09 están citadas en algún `sources:`.

**Contradicciones numéricas:** 0. Revisados user data 16 KB, token de IMDSv2 6 h / 21.600 s, placement groups 7 instancias / 7 particiones por AZ, Parameter Store 10.000 / 4 KB / 8 KB y ENA 100 Gbps. La cadena de credenciales de [[aws-cli]] (6 pasos) y la de 09.03 (3 pasos simplificados) no se contradicen: las dos dejan el instance profile último.

**Corregido:**
- **Backlinks de glosario:** 5 links que faltaban en "Dónde aparece": [[enhanced-networking]] ← [[dva-troubleshooting]]; [[hpc]] ← [[EC2]] · [[ec2-cheat-sheet]]; [[topology-aware]] ← [[EC2]]; [[execution-role]] ← [[SSMParameterStore]].
- **Detector de modificados:** [[arn]], [[aws-account]], [[global-infrastructure]] y [[s3-storage-classes]] seguían marcadas. **El fix que registró el lint del 09-28 nunca llegó a los archivos**: sus `updated:` seguían en 07-24, 09-22 y 09-19. Esta vez se abrió cada fuente y se comparó con su página (01.03, 02.01, 02.02, 03.03 y los clippings de root user, MFA, ARNs y S3 Lifecycle). **No hay contenido sin ingestar**, así que se pusieron en `updated: 2026-10-01`. El detector queda en **0 pendientes**.
- [[global-infrastructure]]: "dominio de falla" ahora linkea a [[fault-domain]] (con su backlink).

**Pendiente (decide el humano):**
- **Temas sin página propia**, por cantidad de páginas que los mencionan: Lambda (37), DynamoDB (25), ELB/ALB (22), RDS (18), SQS (15), SNS (15), API Gateway (11), Auto Scaling (9), Direct Connect (8), Secrets Manager (6), EFS (6), CodeBuild / CodeDeploy / CodePipeline (5), Beanstalk (4) y Cognito (3). Para DVA-C02 la prioridad sigue siendo **Lambda, DynamoDB y API Gateway**. Con el módulo 09 sube **Secrets Manager** (hoy solo existe como columna de [[parameter-store-vs-secrets-manager]]), y **Auto Scaling** pasa a ser el hueco que conecta AMI baking, user data y launch templates.
- **Sin clippings de doc oficial** para EC2/EBS, Systems Manager, ECS/ECR/EKS ni X-Ray.
- [[confused-deputy]] e [[idempotency]] siguen con `sources: []`.
- Los problemas en `raw/` que reportaron lints anteriores (anclas en 05.09/05.12/05.13, etc.) siguen ahí: el LLM no edita `raw/` salvo pedido explícito.

## [2026-10-02] segmentación | Módulo 10 — Databases (SQL)

- Pedido explícito del humano: nueva carpeta `raw/notas curso mejorado/10 Databases (SQL)/`, con el índice del módulo y **17 secciones** (10.01–10.17), cada una con navegación, links a la wiki y callouts de examen. Hay 3 demos: splitting de WordPress, migración a RDS y Multi-AZ + snapshot restore.
- La sección **10.17 Aurora Global Database** se agregó al original mientras se segmentaba: estaba transcrita con muchos errores de tipeo y se pasó en limpio.
- [[00 Índice general]] suma el módulo 10.

## [2026-10-03] ingest | Módulo 10 — Databases (SQL) + 49 clippings de bases de datos

**Fuentes:** las 17 secciones de `raw/notas curso mejorado/10 Databases (SQL)/` y el **cuarto lote de clippings** (49 nuevos en `raw/doc oficial/`: RDS, Aurora, RDS Proxy, IAM DB auth, Secrets Manager, Parameter Store).
- Un clipping se descartó: `AWS Prescriptive Guidance.md`, que es el índice de "Industry solutions" y no tiene contenido técnico.
- Hay 2 duplicados ("… 1.md"), citados igual.

**Páginas nuevas (8):**
- [[RDS]] (service): DB instance en la VPC, [[db-subnet-group]], puertos, costos, Multi-AZ instance vs cluster, read replicas, backups/PITR/restore, cifrado y TDE, IAM DB auth, RDS Proxy, contraseña del master en Secrets Manager.
- [[Aurora]] (service): cluster volume (6 copias), 15 replicas y tiers, endpoints (custom, global writer), Standard vs I/O-Optimized, backtrack, fast clone, Serverless v1/v2 (ACU, auto-pause), Global Database (switchover vs failover, write forwarding), Data API.
- [[SecretsManager]] (service): rotación con Lambda o *managed*, single vs alternating users, la Lambda de rotación en la VPC, costo.
- [[databases-on-ec2]] (concept): cuándo se justifica y por qué casi nunca, más la migración de las demos.
- [[rds-ha-options]], [[rds-vs-aurora]] y [[rds-automated-backups-vs-snapshots]] (comparisons).
- [[databases-cheat-sheet]] (exam).

**Correcciones al curso con doc oficial (marcadas `⚠️ Outdated` o con ¹):**
- Read replicas: **15** por instancia, no 5. RDS solo garantiza 5 cross-region.
- Aurora: **256 TiB** y *dynamic resizing*; la [[high-watermark]] es de versiones viejas.
- IAM DB auth solo en MySQL/MariaDB/PostgreSQL.
- Multi-AZ cluster solo en MySQL/PostgreSQL, con commit semisíncrono.
- La Data API también funciona con clusters provisioned.
- RDS suma el motor **Db2**.
- Free tier de Aurora: una fuente generada por IA contradice al curso. Queda señalado sin resolver.

**Páginas actualizadas:**
- [[ha-ft-dr]]: tabla de qué mejora el RPO y qué el RTO en bases. **Contradicción corregida:** listaba "Aurora con réplicas" como FT, pero su failover corta ~30 s; ahora figura como HA.
- [[parameter-store-vs-secrets-manager]]: los complementos sin fuente ahora citan clippings, más la fila de >4 KB.
- [[SSMParameterStore]]: primer clipping de Systems Manager (100.000 parámetros Advanced, 100 versiones, compartir entre cuentas, high-throughput).
- [[KMS]], [[EBS]], [[EC2]], [[IAM]], [[lambda-in-vpc]] (RDS Proxy y Data API) y [[vpc-endpoints]] (la rotación necesita el endpoint).
- Primera mención linkeada a [[RDS]] / [[SecretsManager]] en otras 18 páginas.

**Glosario:**
- **Nuevos (14):** [[rpo]], [[rto]], [[sigv4]] (los tres salen del backlog), [[synchronous-replication]], [[asynchronous-replication]], [[replication-lag]], [[point-in-time-recovery]], [[db-subnet-group]], [[connection-pooling]], [[copy-on-write]], [[high-watermark]], [[transparent-data-encryption]], [[acu]] y [[dbaas]].
- **Actualizados:** [[multi-az]] (las dos topologías de RDS) y [[failover]] (tiempos de bases, switchover).
- **Backlog:** suma `write-forwarding` y `session-pinning`.

**Dominios:**
- [[dva-security]]: **Secrets Manager sale de la lista de huecos**; se suman IAM DB auth y el cifrado de bases.
- [[dva-development]]: data stores relacionales, RDS Proxy y Data API.
- [[dva-troubleshooting]]: conexiones, DNS tras un failover, lag y la rotación que falla.
- [[dva-deployment]]: clones para test y migración de la base.

**Otros:**
- [[index]]: 160 → **182** páginas (62 de conocimiento + 117 de glosario + 3 de examen); fuentes 136/136 y 135 clippings.
- [[guia-estudio]]: **bloque nuevo, el 6 — Bases de datos relacionales**, después de "Almacenamiento y cifrado". [[parameter-store-vs-secrets-manager]] se mueve del bloque 5 al 6. Observabilidad, Containers e IaC pasan a ser los bloques 7, 8 y 9.
- [[demos]]: +5 demos, 48 → **53** (sección nueva "Bases de datos (SQL)").

## [2026-10-03] lint | Revisión en profundidad post-ingest del módulo 10

Con un script nuevo (node) que revisa toda la wiki en una pasada: links, embeds, pipes en tablas, frontmatter, `sources`, huérfanas, cobertura de [[index]] y [[guia-estudio]], backlinks en las dos direcciones, detector de modificados y fuentes sin citar.

**Estructura:**
- 0 links o imágenes rotas en `wiki/`, `raw/notas curso mejorado/`, [[index]], [[guia-estudio]] y [[demos]]. Las imágenes del módulo 10, que el humano movió a `raw/assets/`, resuelven bien.
- La única "rota" es `[[05.04 …]]` en este log: es una cita textual dentro de una entrada vieja, y el log no se reescribe.
- 0 huérfanas; 182/182 páginas en [[index]] y todas las de estudio en [[guia-estudio]]; 0 pipes sin escapar; frontmatter completo; 0 `sources` que apunten a archivos inexistentes.

**Corregido:**
- **Pipes en tablas:** 2 alias sin escapar en [[ec2-cheat-sheet]] y [[ECS]] (salieron del propio ingest).
- **Backlinks (página → glosario):** 13 que faltaban, la mayoría del ingest ([[failover]], [[lazy-restore]], [[replication-lag]], [[execution-role]], [[task-role]], [[service-linked-role]], [[serverless]], [[throttling]], [[connection-pooling]], [[idempotency]]) y 2 viejos ([[cloud-init]] ← [[EC2]], [[iaas]] ← [[paas]]).
- **Backlinks (glosario → página):** 8 páginas figuraban en "Dónde aparece" sin linkear el término. Se linkeó la primera mención en [[Aurora]] (5 términos), [[RDS]] (2), [[databases-on-ec2]] y [[global-infrastructure]].
- **Detector de modificados:** 9 páginas aparecían con fuentes de mtime 2026-10-03 (04.06, 09.12, y los clippings de access points, CloudTrail integrity y SCPs). Se comparó cada fuente con `git diff HEAD`: son **idénticas**, solo cambió el mtime (probablemente por mover las imágenes). No hay contenido sin ingestar, así que esas páginas pasan a `updated: 2026-10-03` y el detector queda en **0**.
- [[idempotency]] deja de tener `sources: []`: ahora cita el clipping de S3 Event Notifications (*at least once*) y la guía de HA de RDS (reintentos idempotentes tras un failover). Tiene además una línea nueva de examen.

**Revisado sin cambios:**
- **Contradicciones numéricas: 0.** Se revisaron failover (60–120 s / ~35 s / ~30 s / ~1 min), retención de 0–35 días, transaction logs cada 5 min, 15 replicas, 256 TiB, token de 15 min y rotación cada 7 días.
- 16 entradas de "Dónde aparece" listan páginas que no nombran el término literalmente (`bastion-host`, `hypervisor`, `object-storage`, etc.). Son backlinks curados del concepto o falsos positivos (el link está dentro del bullet de otra página), así que no se tocan.

**Pendiente (decide el humano):**
- **Temas sin página propia**, por cantidad de páginas que los mencionan: Lambda (43), DynamoDB (26), ELB/ALB (~20), SNS (15), SQS (14), API Gateway (9), Auto Scaling (8), Direct Connect (8), EFS (6), CodeBuild / CodeDeploy / CodePipeline (5), Beanstalk (4), CloudHSM (4), Cognito (3) y ElastiCache (3). Para DVA-C02 la prioridad sigue siendo **Lambda, DynamoDB y API Gateway**. RDS y Secrets Manager salieron de esta lista.
- [[confused-deputy]] sigue con `sources: []`: no hay ninguna fuente en `raw/` que lo mencione.
- Sin clippings de EC2/EBS, ECS/ECR/EKS ni X-Ray.
- `raw/doc oficial/AWS Prescriptive Guidance.md` no tiene contenido útil: se puede borrar.

## [2026-10-05] segmentación | Módulo 11 — Advanced Storage

- Pedido explícito del humano: nueva carpeta `raw/notas curso mejorado/11 Advanced Storage/`, con el índice del módulo y **8 secciones** (11.01–11.08): EFS (arquitectura y performance/throughput/storage classes), una demo de implementación de EFS, FSx for Windows (y sus key features), FSx for Lustre (conceptos, y storage/performance/arquitectura) y la comparativa EFS vs FSx.
- El humano pidió **prosa por sobre bullets**: los bullets del original se reescribieron como párrafos, salvo los que son listas de verdad (baselines de Lustre, features nativas de FSx, pasos de la demo).
- Correcciones sobre el original: Lustre "Metadata Targets (MST)" → **MDT**. También se sacaron meta-notas de transcripción.
- Las 4 imágenes del módulo se movieron de la raíz del repo a `raw/assets/`. `Pasted image 20261005013129.png` sigue en la raíz: ninguna nota la referencia.
- Los links a la wiki (`[[EFS]]`, `[[FSx]]`, `[[efs-vs-fsx]]`) apuntan a páginas que todavía no existen: las va a crear el ingest.
- [[00 Índice general]] suma el módulo 11.

## [2026-10-05] ingest | Módulo 11 — Advanced Storage

**Fuentes:** las 8 secciones de `raw/notas curso mejorado/11 Advanced Storage/` (11.01–11.08). **No hay clippings de EFS ni de FSx.** Los complementos se contrastaron con doc oficial online y quedan citados con link en la página.

**Páginas nuevas (3):**
- [[EFS]] (service): NFSv4, mount targets por AZ (SG + 2049), Regional vs One Zone, IP del mount target desde on-premises, performance modes (Max I/O legacy), throughput modes (Elastic fuerza General Purpose), Standard/IA/Archive + lifecycle, access points, Lambda + EFS.
- [[FSx]] (service): FSx for Windows (SMB, AD managed o self-managed, Single/Multi-AZ, VSS, DFS, KMS) y FSx for Lustre (Scratch vs Persistent, repositorio S3 con lazy load y `hsm_archive`, MDT/OST, baseline y burst por TiB, una ENI, backups 0–35 días).
- [[efs-vs-fsx]] (comparison): protocolo, SO, permisos, resiliencia, escenario → respuesta y trampas.

**Correcciones al curso (marcadas `⚠️ Outdated`):**
- FSx for Windows: el máximo es **12 GB/s** en varias regiones desde 2023, no 2 GB/s.
- FSx for Lustre: los baselines 50/100/200 MB/s/TiB son de **Persistent_1**; Persistent_2 ofrece 125/250/500/1.000.
- Ya en la segmentación: Lustre "MST" → **MDT**.

**Complementos (no vienen de la nota):**
- Lambda + EFS: la función tiene que estar en la VPC, montar con access point bajo `/mnt/`, tener 2049 abierto en los dos SGs y permisos de VPC en el execution role.
- Familia FSx: ONTAP y OpenZFS.

**Páginas actualizadas:**
- [[storage-types]]: la fila File y el árbol de decisión ahora nombran EFS y FSx, y linkean la comparación.
- [[lambda-in-vpc]]: pregunta de examen de Lambda + EFS.
- [[ec2-cheat-sheet]]: punto de file storage, 5 números nuevos, 4 escenarios y el error número 12.
- Primera mención linkeada a [[EFS]] / [[FSx]] en [[ECS]], [[EKS]], [[S3]] y [[containers]].

**Glosario:**
- **Nuevos (5):** [[nfs]], [[smb]], [[posix]], [[active-directory]] y [[lazy-loading]]. Lazy loading queda escrito de forma general para reusarlo con ElastiCache.
- **Actualizados ("Dónde aparece"):** [[hpc]], [[burst-credit]], [[throughput]], [[object-storage]], [[ephemeral-storage]], [[eni]], [[az-resilient]], [[region-resilient]], [[execution-role]], [[multi-az]] y [[lazy-restore]].

**Dominios:**
- [[dva-development]]: storage compartido para Lambda y containers.
- [[dva-troubleshooting]]: EFS que no monta, y costo/rendimiento de file storage.
- [[dva-security]]: TLS al montar, access points, AD/KMS en FSx.

**Otros:**
- [[index]]: 182 → **190** páginas (65 + 122 + 3); fuentes 144/144.
- [[guia-estudio]]: EFS, FSx y efs-vs-fsx entran al **Bloque 5**, entre [[s3-storage-classes]] y [[KMS]]. No hay bloque nuevo.
- [[demos]]: +2 demos (EFS, partes 1 y 2), 53 → **55**.

## [2026-10-05] lint | Revisión en profundidad post-ingest del módulo 11

Con un script (node) que revisa toda la wiki en una pasada: links, embeds, pipes en tablas, frontmatter, `sources`, huérfanas, cobertura de [[index]] y [[guia-estudio]], backlinks en las dos direcciones, detector de modificados, fuentes sin citar y, **por primera vez, términos de glosario mencionados sin link** (la regla de la primera aparición).

**Estructura:**
- 0 links o imágenes rotas en `wiki/`, `raw/notas curso mejorado/`, [[index]], [[guia-estudio]] y [[demos]]. Las únicas "rotas" siguen siendo las dos citas a la sección 05.04 de una entrada vieja de este log.
- 0 huérfanas; 190/190 páginas en [[index]] y todas las de estudio en [[guia-estudio]]; 0 pipes sin escapar; frontmatter completo; 0 `sources` que apunten a archivos inexistentes.

**Corregido:**
- **Regla de primera aparición: 68 links nuevos en 50 páginas.** Es la primera vez que se chequea en toda la wiki y había deuda vieja: `Multi-AZ`, `failover`, `PITR`, `RPO`/`RTO`, `TTL`, `IOPS`, `HPC`, `ENI`, `DEK`, `execution role`, `instance profile` y `SSRF` aparecían sin link en páginas de RDS, Aurora, cheat sheets y dominios. También hubo unos cuantos en las páginas nuevas del módulo 11. Cada término suma esas páginas a su "Dónde aparece".
- **Backlinks página → glosario:** 7 viejos que faltaban ([[az-resilient]] ← [[databases-on-ec2]], [[failover]] ← [[rds-ha-options]], [[point-in-time-recovery]] ← [[ha-ft-dr]], [[region-resilient]] y [[temporary-credentials]] ← [[RDS]], [[replication-lag]] ← [[dva-development]], [[transparent-data-encryption]] ← [[dva-security]]).
- **Backlinks glosario → página** que salieron del propio ingest: [[FSx]] linkea ahora [[az-resilient]] y [[burst-credit]]; [[EFS]] linkea [[ephemeral-storage]]. De [[object-storage]], [[nfs]] y [[lazy-loading]] se sacaron entradas que no correspondían.
- **Falso positivo del detector de modificados:** el script comparaba mtimes en UTC y marcaba el módulo 09 (escrito el 30/09 a las 22:00, hora local) como "modificado el 01/10". Ya compara en fecha local.
- **Detector de modificados:** quedaron 10 páginas con fuentes de mtime posterior (04.06, 09.12, y los clippings de access points, CloudTrail integrity, SCPs y condition keys). Contra git son **idénticas** (`git diff` ignorando fin de línea = 0); el clipping de condition keys solo tiene cambios de CRLF sin commitear. No hay contenido sin ingestar, así que esas páginas pasan a `updated: 2026-10-05`.
- [[EFS]]: gotcha nuevo, lifecycle por último acceso (EFS) vs por creación (S3).

**Revisado sin cambios:**
- **Contradicciones numéricas: 0.** Se revisaron puerto 2049, retención de 0–35 días (RDS y Lustre), `/tmp` de 512 MB a 10 GB, y One Zone (EFS) vs One Zone-IA (S3).
- 15 entradas de "Dónde aparece" listan páginas que no linkean el término: son los backlinks curados que ya había señalado el lint anterior (`bastion-host`, `hypervisor`, `single-point-of-failure`, etc.).
- Términos "sin link" que son falsos positivos: "Aurora Serverless" (nombre de producto), "aísla" en [[CloudWatch]] (no es SLA) y "Object Storage Targets" de Lustre (no es object storage).

**Pendiente (decide el humano):**
- **Temas sin página propia**, por cantidad de páginas que los mencionan: Lambda (46), DynamoDB (26), ELB/ALB (24), SNS (16), SQS (15), API Gateway (11), Direct Connect (11), Auto Scaling (10), ElastiCache (4), Cognito (3), Directory Service (2) y WorkSpaces (2). Para DVA-C02 la prioridad sigue siendo **Lambda, DynamoDB y API Gateway**. EFS salió de la lista.
- [[confused-deputy]] sigue con `sources: []`.
- Sin clippings de EFS/FSx, EC2/EBS, ECS/ECR/EKS ni X-Ray.
- `raw/doc oficial/AWS Prescriptive Guidance.md` sigue sin contenido útil y sin citar: se puede borrar.
- El clipping `Bucket policy examples using condition keys` tiene cambios de fin de línea sin commitear (no de contenido).

## [2026-10-10] ingest | Módulo 12 CloudFormation

**Fuentes:**
- `raw/notas curso mejorado/12 CloudFormation/` — 18 secciones nuevas (12.01–12.18) + índice, segmentadas en esta misma sesión desde `raw/notas curso/CloudFormation.md`. Ninguna página wiki las citaba en `sources:`.
- Chequeo de modificados (regla mtime vs `updated:`): `01.10 CloudFormation — Basics` solo cambió el alias del link wiki (`[[CloudFormation]]`→`[[wiki/services/CloudFormation]]`), sin contenido nuevo; `02.01 Cuenta de AWS` solo tiene cambios de CRLF. **Nada extra que ingestar.**

**Decisión de estructura:** patrón **hub + conceptos + comparación** (como [[EC2]]), porque 18 secciones no entran en una sola página de servicio sin romper la regla de concisión.

**Páginas nuevas (6):**
- Conceptos (3): [[cloudformation-template]] (parameters/pseudo/Mappings/Conditions/Outputs/DependsOn), [[cloudformation-intrinsic-functions]] (Ref/GetAtt/Join/Split/GetAZs/Select/Sub/Base64/Cidr/FindInMap/ImportValue), [[cfn-init-and-signals]] (CreationPolicy/WaitCondition/cfn-signal/cfn-init/cfn-hup).
- Comparación (1): [[nested-stacks-vs-cross-stack-references]].
- Glosario (2): [[desired-state-configuration]], [[pass-role]].

**Páginas actualizadas:** [[wiki/services/CloudFormation]] (reescrita de stub a hub: lifecycle, StackSets, DeletionPolicy, stack roles, change sets, custom resources, gotchas, demos; `sources` + 6 secciones), [[ec2-bootstrapping]] (contraste con cfn-init + "Ver también"), [[IAM]] (gotcha de stack roles/PassRole), [[dva-deployment]] (5 filas nuevas de IaC; nota del módulo 12; huecos actualizados), [[dva-troubleshooting]] (fila de deploy de CFN fallido). Backlinks de glosario: [[idempotency]], [[presigned-url]] (ResponseURL/WaitHandle). [[serverless]] ya linkeaba CFN; [[SSMParameterStore]] ya integraba el parámetro público de AMI.

**Contradicciones / números a vigilar:** CloudFormation sale **solo del curso** (no hay clippings de doc oficial). Marcado en [[index]] el dato "**500 recursos por stack**" como verificable cuando entren clippings.

**Otros:** [[index]] (190→**196**: +3 conceptos, +1 comparación, +2 glosario; fuentes 162/162 módulos 01–12; grupo de glosario "IaC / CloudFormation"; nota de "sin clippings de CFN"), [[guia-estudio]] (**Bloque 9** pasa de stub a 5 páginas ordenadas por prerequisitos; 69 páginas), [[demos]] (+8 demos, 55→**63**; grupo "CloudFormation (módulo 12)").

**No ingestado a propósito (fuera del flujo):** las ediciones sin commitear previas a la sesión (wiki: arn, ec2-bootstrapping, EC2, EventBridge, CloudTrail, CloudWatchLogs, serverless, dva-deployment) no se revierten; solo se tocaron donde este ingest lo requería.

## [2026-10-10] lint | Revisión post-ingest del módulo 12

Con el script node de siempre (recreado en el scratchpad): links/embeds rotos, huérfanas, cobertura de [[index]], conteos, pipes sin escapar en tablas, frontmatter, `sources` inexistentes y detector de modificados.

**Estructura (OK):**
- **0 links/embeds rotos** en `wiki/` y en `raw/notas curso mejorado/` (incluido el módulo 12). Los 5 "rotos" que quedan son los de siempre: 2 citas a la vieja sección `05.04` en este log y 3 ejemplos literales (`[[...]]`, `[[NombreDePágina]]`) dentro de `CLAUDE.md`.
- **0 huérfanas**: las 6 páginas nuevas tienen links entrantes (desde el hub, index, guía y páginas relacionadas).
- **196/196 en [[index]]**; conteos recomputados coinciden con la cabecera: 69 conocimiento (24 services + 23 concepts + 18 comparisons + 4 domains) + 124 glosario + 3 examen.
- **0 `sources` apuntando a archivos inexistentes**; frontmatter completo en las 196 páginas.

**Corregido:**
- **Pipes sin escapar en celdas de tabla (5):** 3 en páginas nuevas de este ingest ([[cfn-init-and-signals]], [[cloudformation-intrinsic-functions]], [[dva-troubleshooting]]) y **2 preexistentes** en [[10.04 RDS — Costos]] (`[[10.06 …|…]]` y `[[10.07 …|…]]`, que rompían esa fila de la tabla). Todos pasados a `\|`.
- **Regla de primera aparición:** en [[cloudformation-intrinsic-functions]], "CIDR" y "ARN" se mencionaban antes de su link; se movió el link a la primera aparición ([[cidr]], [[arn]]) y se dejó plano el posterior.

**Revisado sin cambios (contradicciones/números):**
- CloudFormation sale **solo del curso** (no hay clipping oficial que cruzar). El dato **500 recursos por stack** queda marcado en [[index]] como verificable cuando entren clippings; "timeout de señales 12 h", el orden de secciones de cfn-init y "cross-stack solo misma región/cuenta" son consistentes entre las páginas.

**Detector de modificados — todo falso positivo conocido (no hay contenido sin ingestar):**
- `01.10` solo cambió el alias de un link y `02.01` solo CRLF (verificado con `git diff` en el ingest), así que [[serverless]], [[blast-radius]] y [[aws-account]] no requieren cambios.
- El resto (módulo 09 escrito el 30/09 hora local = 01/10 UTC; clippings de doc oficial con CRLF) son los mismos que documentó el lint del 2026-10-05.
- **Nuevo** por este lint: tras escapar los pipes de `10.04`, su mtime quedó hoy, así que [[rds-vs-aurora]], [[rds-ha-options]] y [[RDS]] figuran como "modificadas" — es solo el arreglo de formato, sin contenido nuevo. No se tocan sus `updated:`.

**Pendiente (igual que el lint anterior, decide el humano):** temas sin página (Lambda, DynamoDB, API Gateway…); [[confused-deputy]] con `sources: []`; sin clippings de CloudFormation/EC2/ECS/EFS/X-Ray; `AWS Prescriptive Guidance.md` sin contenido útil. Las ediciones sin commitear ajenas a este ingest se **reportan, no se tocan**.

## [2026-10-18] segmentación | Módulos 13, 14 y 15 — R53 y CloudFront, Lambda en profundidad, Developer Tools CI/CD

- Pedido explícito del humano: versión mejorada de tres archivos de `raw/notas curso/`, con el formato de los módulos 11 y 12. Se crearon tres carpetas en `raw/notas curso mejorado/`, cada una con su índice:
  - `13 R53 y CloudFront/`: **25 secciones** (13.01–13.25). Hosted zones, CNAME vs alias, health checks, las 7 routing policies, interoperabilidad, arquitectura de CloudFront, behaviours, TTL e invalidations, SSL/TLS y SNI, origins, ACM, OAI/OAC, signed URLs y cookies, geo restriction, field-level encryption, Lambda@Edge y extra DVA.
  - `14 Lambda en profundidad/`: **11 secciones** (14.01–14.11). Handler y ciclo de vida (con modelos de invocación y concurrencia), versions, aliases, environment variables, monitoring/logging/tracing, demo de Lambda en VPC con EFS, layers, container images, integración con ALB, resource policies y extra DVA (SAM).
  - `15 AWS Developer Tools CICD/`: **7 secciones** (15.01–15.07). CI/CD con AWS Code, CodeCommit, CodePipeline, CodeBuild, CodeDeploy, la demo avanzada CatPipeline (en un solo archivo, por decisión del humano) y extra DVA.
- **Decisión del humano sobre los agregados.** Estas notas traían mucho contenido que no viene de la clase: líneas y tablas enteras en negrita, "(Explicación agregada…)", "(Analogía agregada)" y "Extra para el DVA". Se **integró como texto normal, sin marcar su origen**: se sacó la negrita de línea completa y se conservó la negrita interna en términos clave.
- **Meta-notas eliminadas** (texto dirigido al humano): "Corregí tu nota…", "como pediste", "(Relleno a partir de la captura/diapositiva):", "La saqué para no duplicar…". Cuando la nota tenía contenido real, por ejemplo la descripción de una captura, se conservó el contenido sin la etiqueta.
- **Correcciones sobre el original:**
  - Comillas sin cerrar en `aws lambda publish-version --description`.
  - `**` sueltos en dos bullets (Kinesis en 14.01 y multi-value headers en 14.09).
  - Indentación con tabs en el JSON de la policy de ECR (15.06).
  - Lenguaje agregado a los bloques de código.
- **Verificación (script en el scratchpad):**
  - 0 links o embeds rotos.
  - Embeds 32/32, 22/22 y 14/14: el mismo conjunto de imágenes que el original.
  - Todos los links de demos `learn.cantrill.io` presentes.
  - Cadena anterior/siguiente completa en los tres módulos.
  - 0 meta-notas residuales.
  - Bytes comparables al original o mayores, por la navegación y las tablas: no se resumió.
- **Links a la wiki pendientes de ingest:** `[[Lambda]]`, `[[ACM]]`, `[[SAM]]`, `[[CodeCommit]]`, `[[CodeBuild]]`, `[[CodeDeploy]]` y `[[CodePipeline]]` todavía no existen. Ya se hizo así con el módulo 11; las va a crear el ingest. `[[Route53]]`, `[[CloudFront]]`, `[[XRay]]`, `[[lambda-in-vpc]]`, `[[EFS]]`, `[[ECR]]` y `[[ECS]]` ya existen.
- [[00 Índice general]] suma los módulos 13, 14 y 15.
- **No se tocó** `wiki/`, [[index]], [[guia-estudio]] ni [[demos]]: el ingest de estos tres módulos queda pendiente.

## [2026-10-18] ingest | Módulos 13, 14 y 15 — R53 y CloudFront, Lambda en profundidad, Developer Tools CI/CD

**Fuentes:**
- Las 43 secciones de `raw/notas curso mejorado/` segmentadas hoy (ver la entrada anterior): `13 R53 y CloudFront/` (13.01–13.25), `14 Lambda en profundidad/` (14.01–14.11) y `15 AWS Developer Tools CICD/` (15.01–15.07).
- Clippings ya presentes que se vuelven a citar: alias vs non-alias, supported record types y *Restrict access to an Amazon S3 origin* (OAC).
- **No hay clippings de Lambda, SAM, ACM ni Code\***: esas páginas llevan ⚠️ de "sin contraste con doc oficial".
- **Chequeo de modificados** (regla mtime vs `updated:`): fuera de los módulos 13–15, solo `02.01` tiene mtime posterior al último ingest, pero no tiene diff contra git. Es el mismo falso positivo de CRLF ya documentado. **Nada extra que ingestar.**
- Los agregados DVA de las notas están integrados como texto normal, por decisión del humano en la segmentación. Por eso las páginas marcan como "agregado DVA" lo que no viene de la clase, igual que en ingests anteriores.

**Decisión de estructura:** patrón **hub + conceptos + comparaciones** (como [[EC2]] y [[wiki/services/CloudFormation]]). [[Route53]], [[CloudFront]] y el nuevo [[Lambda]] quedan como hubs que delegan los clusters densos.

**Páginas nuevas (28):**
- **Servicios (7):**
  - [[Lambda]]: ciclo de vida, handler, límites, env vars, monitoring/logging/tracing, layers, container images, ALB y Function URLs.
  - [[ACM]]: generado vs importado, DNS validation, regional + us-east-1, no EC2.
  - [[SAM]].
  - [[CodeCommit]], [[CodeBuild]], [[CodeDeploy]] y [[CodePipeline]].
- **Conceptos (6):**
  - [[route53-routing-policies]]: las 8 policies y su árbol de decisión.
  - [[cloudfront-caching]]: TTL, invalidations, cache key y policies.
  - [[lambda-invocation-models]]: sync/async/ESM, DLQ vs Destinations.
  - [[lambda-concurrency]]: cold starts, reserved vs provisioned, throttling, SnapStart.
  - [[lambda-versions-and-aliases]].
  - [[ci-cd]]: etapas, branches, destinos de deploy, CatPipeline.
- **Comparaciones (4):** [[signed-urls-vs-signed-cookies]] (incluye S3 presigned), [[cloudfront-functions-vs-lambda-edge]], [[execution-role-vs-resource-policy]] y [[buildspec-vs-appspec]].
- **Glosario (11):** [[split-horizon-dns]], [[registrar]], [[registry]], [[sni]], [[certificate-authority]], [[cache-hit-ratio]], [[cold-start]], [[hyperplane-eni]], [[dead-letter-queue]], [[canary-deployment]] y [[artifact]]. Del backlog se cierran `registrar`, `registry` y `hyperplane-eni`. Se suman al backlog `origin-shield` y `event-source-mapping`.

**Páginas ampliadas:**
- [[Route53]] pasa a hub, con:
  - registrar vs hosting (los 3 escenarios) y propagación de NS;
  - public vs private hosted zones, split-view y Resolver endpoints;
  - health checks: formas, tipos, 18%, calculated, CloudWatch Alarm para recursos privados.
- [[CloudFront]] reescrita como hub, sin perder lo de OAC/OAI que ya tenía. Saca el `⚠️ página inicial`. Suma:
  - términos y arquitectura;
  - behaviours, origins y origin groups, Origin Shield;
  - custom origins (headers e IP), HTTPS y SNI;
  - geo restriction, field-level encryption y Lambda@Edge.
- [[alias-vs-cname]]: no se puede apuntar a EC2, Evaluate Target Health, el tipo del alias coincide con el destino, solo si R53 hospeda la zona.
- [[lambda-in-vpc]]:
  - la demo TheCatAPI (EFS access point, `/mnt/efs`, schedule de EventBridge), "se conecta, no corre adentro" y el cleanup de ENIs;
  - Hyperplane linkeado;
  - la nota "página de Lambda pendiente" se reemplaza por el link al hub.
- [[XRay]]: la pata Lambda con active tracing, `AWSXRayDaemonWriteAccess` y variables (reemplaza el "sin página de servicio todavía").
- Integraciones agregadas en [[ECS]], [[ECR]], [[CloudWatchLogs]], [[EventBridge]], [[S3]], [[wiki/services/CloudFormation]], [[EFS]], [[SecretsManager]], [[IAM]], [[global-infrastructure]] e [[iam-policy-evaluation]].
- **22 términos de glosario** con backlinks nuevos en "Dónde aparece":
  - [[confused-deputy]] **deja de tener `sources: []`**: cita 14.10 (`SourceArn`/`SourceAccount` en `add-permission`). Era un pendiente de los lints anteriores.
  - Los demás son [[idempotency]], [[execution-role]], [[edge-location]], [[ttl]], [[blue-green-deployment]], [[rolling-deployment]], [[throttling]], [[zone-apex]], [[presigned-url]], [[ephemeral-storage]], [[serverless]], [[failover]], [[eni]], [[sigv4]], [[posix]], [[prefix-list]], [[implicit-deny]], [[custom-metric]], [[temporary-credentials]] y [[cross-account]], además de [[globally-resilient]] (solo `sources`).

**Dominios:**
- [[dva-development]]: el Task 2 (Lambda) queda cubierto. Lambda sale de los huecos; quedan API Gateway, DynamoDB, SQS/SNS y Step Functions.
- [[dva-deployment]] pasa a ✅: CI/CD completo, aliases y traffic shifting, SAM. Quedan Beanstalk, CDK, AppConfig y stages de API GW.
- [[dva-security]]: ACM sale de los huecos (queda Cognito).
- [[dva-troubleshooting]]: errores y métricas de Lambda, caching de CloudFront, deploys de Code*.

**[[guia-estudio]]:**
- **Bloques nuevos:** **9 — Serverless (Lambda)**, **10 — Entrega global: DNS avanzado y CDN** y **12 — CI/CD**. IaC pasa a ser el 11 y suma [[SAM]].
- **Movimientos:** [[lambda-in-vpc]] pasa del bloque 3 al 9, y [[CloudFront]] del 5 al 10.

**[[demos]]:** +25 demos (9 + 7 + 9), con un total de **88**.

**[[index]]:**
- **224 páginas:** 86 de conocimiento (31 services + 29 concepts + 22 comparisons + 4 domains) + 135 de glosario + 3 de examen.
- 205/205 secciones ingestadas.
- Nueva nota ⚠️ de "sin clippings" para Lambda, SAM, ACM y Code*.

**Verificación:**
- 0 links o embeds rotos en `wiki/`, `raw/notas curso mejorado/`, [[index]], [[guia-estudio]], [[demos]] y este log.
- Los únicos "rotos" del vault son los autores en el frontmatter de 14 clippings de `raw/doc oficial/` (preexistentes, fuera de alcance).
- 0 huérfanas, 0 pipes de alias sin escapar en tablas.
- Todas las páginas de `wiki/` figuran en [[index]], y las que no son glosario ni examen figuran en [[guia-estudio]].
- Frontmatter completo; 0 `sources` inexistentes.

**Pendiente (decide el humano):**
- Traer clippings de **Lambda** (límites, invocación asíncrona, SnapStart), **CodeDeploy/CodeBuild** (appspec, buildspec), **ACM** y **CloudFront caching**, para cruzar los datos que vienen de los agregados DVA.
- Temas sin página que siguen siendo prioridad DVA: **API Gateway**, **DynamoDB**, **SQS/SNS**, **Step Functions**, **Cognito**, **Elastic Beanstalk**.
- ¿Cheat sheet de repaso para Lambda + CI/CD, como los de VPC/EC2/bases? Los "Extra para el DVA" de las notas ya son tablas de escenario → respuesta y están volcados en los Gotchas de cada página.

## [2026-10-18] lint | Imágenes sin usar de los módulos nuevos + revisión post-ingest

**Pedido del humano:** revisar las imágenes que agregó y al final no usó, y después hacer un lint.

**Imágenes.** Mismo método que el lint del 2026-09-28: buscar cada imagen de `raw/assets/` por nombre (tal cual, URL-encoded y sin extensión) en todos los `.md`, `.canvas` y `.json` de `Knowledge Bases/`, sin contar `workspace.json`, `graph.json` ni este log. Resultado: de 351 imágenes, **11 sin ninguna referencia**, todas agregadas al stage de git pero sin commitear. Se revisaron una por una:
- **1 útil, embebida:** `Pasted image 20261018024758.png`, el diagrama de la arquitectura completa de CatPipeline (commit → CodeBuild → ECR → deploy → ECS Fargate). El Stage 4 de la demo no tenía imagen. Se agregó en [[15.06 Demostración - CatPipeline]] (Stage 4, con una línea que describe el flujo numerado) y en [[ci-cd]].
- **10 redundantes, eliminadas con `git rm -f`** por decisión del humano. Las 2 del 02/10 (`…003838`, `…014949`) estaban commiteadas y se recuperan con `git checkout HEAD -- "raw/assets/<nombre>"`. Las 8 del 18/10 nunca se commitearon y no se pueden recuperar desde git:
  - **Duplicados exactos** de una imagen embebida: `20261002003838` (= `…003804`, read replicas en 10.09) y `20261018163702` (= `…162803`, diagrama de la demo VPC Lambda + EFS en 14.06).
  - **Versiones previas** de una imagen embebida: `20261002014949` (Aurora key differences con 4 bullets; la embebida `…015013` tiene 5), `20261018185347` (resource policy sin la anotación *Default – Trusts AWS Account*), `20261018153010` (código de env vars con el error, antes del fix de `…153047`) y `20261018152842` (env vars vacías, previa a `…152921`).
  - **Slides ya transcritas como texto:** `20261018011459` (destinos de deploy, 15.01), `20261018134304` (ciclo de vida de Lambda, 14.01), `20261018154224` (Lambda logging, 14.05) y `20261018185950` (resumen de resource policies, 14.10).
- Quedan **341 imágenes, todas en uso**. El módulo 15 pasa de 14 a **15 embeds**: la verificación de la segmentación decía 14/14 y ahora es una más, por la imagen agregada.

**Lint estructural (OK):**
- 0 links o embeds rotos en `wiki/`, `raw/notas curso mejorado/`, [[index]], [[guia-estudio]], [[demos]] y este log. Los 14 "rotos" del vault son nombres de autores en el frontmatter de clippings de `raw/doc oficial/`: preexistentes, y el LLM no edita `raw/doc oficial/`.
- 0 huérfanas, 0 pipes de alias sin escapar en tablas, frontmatter completo y 0 `sources` inexistentes.
- Las 224 páginas están en [[index]], y todas las que no son glosario ni examen están en [[guia-estudio]].

**Corregido:**
- **Links a servicios con página nueva:** 45 páginas nombraban Lambda, ACM, SAM, CodeBuild, CodePipeline o CodeCommit sin linkearlos, porque fueron escritas antes de que existieran esas páginas. Se linkeó la **primera mención** fuera de código, headings y links existentes. Son 37 de [[Lambda]], 2 de [[ACM]], 2 de [[CodeBuild]], 1 de [[SAM]], 1 de [[CodePipeline]] y 1 de [[CodeCommit]]. No se tocaron sus `updated:`, porque es solo formato.
- **Frase ambigua** en [[dva-deployment]] (módulo 08): "mueve el tráfico todo de una vez, en canary o en linear" → "de golpe (AllAtOnce), en canary o en linear", con links a [[canary-deployment]] y [[CodeDeploy]].

**Contradicciones (revisado sin cambios):**
- Edge locations: **400+** en [[global-infrastructure]], [[edge-location]] y [[CloudFront]]. El "más de 200" de la nota 13.14 es el dato de cuando se grabó el curso.
- Coinciden entre páginas los límites de Lambda (timeout 15 min, 6 MB / 256 KB, 10.240 MB), el umbral del 18% y los 256 calculated checks de Route 53, el sampling de X-Ray y el default TTL de 24 h.

**Detector de modificados:** 11 páginas con fuentes de mtime posterior a su `updated:`. Son todas **falsos positivos ya documentados**: 02.01 y clippings con CRLF, 04.06, 09.12 (diferencia de zona horaria) y 10.04 (el arreglo de pipes del lint del 10-10). Ninguna tiene diff contra git.

**Temas sin página, por cantidad de páginas que los mencionan:** DynamoDB (30), ELB/ALB (28), SNS (24), SQS (21), API Gateway (19), Kinesis (12), Auto Scaling (11), Beanstalk (7), Cognito (5), ElastiCache (5) y Step Functions (4). Lambda salió de la lista con el ingest de hoy. Para DVA-C02 la prioridad es **DynamoDB, API Gateway y SQS/SNS**.

**Pendiente (decide el humano):** clippings de Lambda, Code*, ACM y caching de CloudFront para cruzar los agregados DVA; `AWS Prescriptive Guidance.md` sigue sin contenido útil.

## [2026-10-26] segmentación | Módulos 16, 17 y 18 — APIs y API Gateway, Elastic Beanstalk, NoSQL Databases y DynamoDB

- Pedido explícito del humano: versión mejorada de `APIs & API Gateway.md`, `Elastic Beanstalk EB.md` y `NOSQL Databases & DynamoDB.md` de `raw/notas curso/`, con el formato de los módulos 13 a 15. **Numeración según el orden de estudio** (fechas de las imágenes): API Gateway del 19 al 20 de octubre, EB del 21 al 22, DynamoDB del 23 al 25. Se crearon tres carpetas en `raw/notas curso mejorado/`, cada una con su índice:
  - `16 APIs y API Gateway/`: **17 secciones** (16.01–16.17). Methods y resources, tipos de API (REST/HTTP/WebSocket), integrations y Lambda proxy, tipos de integración (VPC Link, timeout, integraciones directas), mapping templates, stages y canary, stage variables, OpenAPI, seguridad y autorización, throttling, caching, CORS, monitoreo, custom domains, códigos de error, la demo Mock/Lambda/SNS (un solo archivo) y extra DVA.
  - `17 Elastic Beanstalk/`: **20 secciones** (17.01–17.20). Arquitectura, plataformas (con la tabla de retiradas), conceptos y worker tier, blue/green con CNAME swap, roles IAM y secretos, presets y EB CLI, overview de deployment policies, **una sección por policy** (como las routing policies del módulo 13), configuration updates, managed updates y enhanced health, RDS y desacople, `.ebextensions` y `.platform`, HTTPS, cloning, Docker y extra DVA.
  - `18 NoSQL Databases y DynamoDB/`: **21 secciones** (18.01–18.21). Conceptos, tablas, particiones y write sharding, backups, modos de capacidad y burst, query y scan, consistencia, cálculo de WCU y RCU, operaciones de escritura, LSI, GSI, comparativa LSI vs GSI, streams y triggers, demo de triggers con Lambda, DAX, global tables, TTL, ElastiCache (dos secciones), Athena y extra DVA.
- **Agregados:** mismo criterio que en la segmentación del 2026-10-18. "(agregado)" y la negrita de línea completa se integraron como texto normal; se conservó la negrita interna en términos clave. Los escenarios de "Extra para el DVA" pasan a una tabla con una columna de sección, como en 15.07.
- **Meta-notas eliminadas:** "(Relleno a partir de la captura/diapositiva):", "(Esta demo la traduje…)", "(En tus notas decía 29…)", "…'VLT'…", "…'bolsas elásticas Beanstalk'…", "(Completo la idea…)", "(Reformulé esta parte…)", "a mi último dato" y la nota sobre la captura del README que faltaba. Las "(Aclaración: …)" quedan como callouts `[!note]`, sin la etiqueta.
- **Correcciones sobre el original:**
  - Se cerraron los `**` sueltos en el bloque de conceptos de DynamoDB.
  - Se borraron las líneas sueltas `json`, `bash`, `text` y `python` antes de los bloques de código.
  - El link a la referencia de VTL se movió de OpenAPI a Mapping templates, que es donde el texto lo anuncia.
  - La captura externa "Untitled" de la demo Mock quedó como link al repo del lab.
- **Verificación (script en el scratchpad):**
  - Embeds 51/51, 12/12 y 42/42: el mismo conjunto de imágenes que el original.
  - Todos los links `learn.cantrill.io` y de docs presentes.
  - Cadena anterior/siguiente completa y cada índice coincide con sus archivos.
  - 0 meta-notas residuales y 0 `**` desbalanceados.
  - Bytes mayores que el original en los tres módulos (74 KB / 74 KB / 116 KB contra 62 / 59 / 100): no se resumió.
- **Imagen faltante (preexistente):** `Pasted image 20261020000508.png`, del test por consola en la demo de API Gateway (16.16), está embebida en la nota original pero no existe en `raw/assets/`. Se dejó el embed tal cual; es el único embed roto.
- **Links a la wiki pendientes de ingest:** `[[APIGateway]]`, `[[ElasticBeanstalk]]`, `[[DynamoDB]]`, `[[ElastiCache]]` y `[[Athena]]`. El resto (`[[Lambda]]`, `[[RDS]]`, `[[ECS]]`, `[[ACM]]`, glosario, etc.) ya existe.
- **Fuera de alcance:** `Scaling, Load Balancing & High Availability.md`, que es una transcripción cruda en curso y el humano no la pidió.
- [[00 Índice general]] suma los módulos 16, 17 y 18.
- **No se tocó** `wiki/`, [[index]], [[guia-estudio]] ni [[demos]]: el ingest de estos tres módulos queda pendiente.

## [2026-10-26] ingest | Módulos 16, 17 y 18 — APIs y API Gateway, Elastic Beanstalk, NoSQL Databases y DynamoDB

**Fuentes:**
- Las 58 secciones segmentadas hoy (ver la entrada anterior): `16 APIs y API Gateway/` (16.01–16.17), `17 Elastic Beanstalk/` (17.01–17.20) y `18 NoSQL Databases y DynamoDB/` (18.01–18.21).
- **No hay clippings** de API Gateway, Elastic Beanstalk, DynamoDB, ElastiCache ni Athena: las 18 páginas nuevas llevan ⚠️ de "sin contraste con doc oficial".
- **Chequeo de modificados** (regla mtime vs `updated:`): además de los falsos positivos ya conocidos, aparecen 01.03, 01.05, 01.07, 01.11, 01.13 (mtime 2026-10-22) y 11.03. Los 01.xx **no tienen diff de contenido** contra git; 11.03 solo realineó el separador de una tabla. **Nada extra que ingestar.**
- Los agregados DVA de las notas están integrados como texto normal (decisión del humano en la segmentación); las páginas marcan con ⚠️ lo que no viene de la clase.

**Decisión de estructura:** patrón **hub + conceptos + comparaciones**, como Lambda y CloudFormation. [[APIGateway]], [[ElasticBeanstalk]] y [[DynamoDB]] son hubs que delegan los clusters densos.

**Páginas nuevas (29):**
- **Servicios (5):** [[APIGateway]], [[ElasticBeanstalk]], [[DynamoDB]], [[ElastiCache]] y [[Athena]]. DAX no tiene página propia: vive en el hub de DynamoDB y en [[dax-vs-elasticache]].
- **Conceptos (8):**
  - [[api-gateway-integrations]], [[api-gateway-stages-and-deployments]] y [[api-gateway-security]].
  - [[elastic-beanstalk-customization]].
  - [[dynamodb-capacity-and-partitions]], [[dynamodb-operations]] y [[dynamodb-streams]].
  - [[caching-strategies]].
- **Comparaciones (5):** [[rest-vs-http-vs-websocket-api]], [[beanstalk-deployment-policies]], [[lsi-vs-gsi]], [[dax-vs-elasticache]] y [[redis-vs-memcached]].
- **Glosario (11):** [[hot-partition]], [[event-source-mapping]], [[strong-consistency]], [[sparse-index]], [[optimistic-locking]], [[write-through]], [[schema-on-read]], [[exponential-backoff]], [[sticky-sessions]], [[nosql]] y [[soft-limit]]. Del backlog se cierran `strong-consistency`, `soft-limit` y `event-source-mapping`; se suman `write-sharding`, `item-collection` y `cname-swap`.

**Páginas ampliadas:**
- **Integraciones** en [[Lambda]], [[lambda-invocation-models]], [[execution-role-vs-resource-policy]] (stage variables, streams, role vs resource policy en API Gateway), [[lambda-versions-and-aliases]], [[CodePipeline]], [[CodeDeploy]], [[wiki/services/CloudFormation]], [[cfn-init-and-signals]], [[RDS]], [[ECS]], [[S3]], [[CloudTrail]], [[vpc-flow-logs]], [[vpc-endpoints]], [[XRay]], [[ACM]], [[SAM]], [[horizontal-vs-vertical-scaling]], [[observability-costs]] y [[cloudfront-caching]]. Todas con `sources` y `updated:` al día.
- **26 términos de glosario** con backlinks nuevos en "Dónde aparece", entre ellos [[paas]], [[blue-green-deployment]], [[rolling-deployment]], [[canary-deployment]], [[throttling]], [[eventual-consistency]], [[stateless]], [[ttl]], [[point-in-time-recovery]] y [[high-cardinality]].
- **Contenido corregido:**
  - [[lazy-loading]]: el dato "(A futuro) estrategia de caché" pasa a ser contenido real, con link a [[caching-strategies]].
  - [[ttl]]: suma que el mismo concepto aplica a cachés y a los items de DynamoDB.

**Dominios:**
- [[dva-development]] pasa a ✅: API Gateway (Task 1), DynamoDB completo y caching (Task 3). Quedan SQS/SNS, Step Functions, Kinesis y OpenSearch.
- [[dva-deployment]]: Beanstalk y los stages de API Gateway salen de los huecos. Quedan CDK, AppConfig y Amplify.
- [[dva-security]]: autorización de APIs, `dynamodb:LeadingKeys` y roles de Beanstalk. Cognito sigue sin página propia.
- [[dva-troubleshooting]]: códigos de error de API Gateway, throttling de DynamoDB, Beanstalk y Athena.

**[[guia-estudio]]:**
- **Bloques nuevos:** **11 — APIs (API Gateway)** y **12 — NoSQL, caching y analítica**, después de Entrega global; y **15 — PaaS (Elastic Beanstalk)**, al final.
- **IaC pasa a ser el 13 y CI/CD el 14**, sin cambios internos.

**[[demos]]:** +11 demos (3 + 5 + 3), con un total de **99**.

**[[index]]:**
- **253 páginas:** 104 de conocimiento (36 services + 37 concepts + 27 comparisons + 4 domains) + 146 de glosario + 3 de examen.
- 263/263 secciones ingestadas.
- Nueva nota ⚠️ de "sin clippings" para los módulos 16–18.

**Verificación:**
- 0 links o embeds rotos en `wiki/`, [[index]], [[guia-estudio]] y [[demos]]. Fuera de ahí, los únicos "rotos" son la imagen faltante de 16.16 (`Pasted image 20261020000508.png`, ya registrada en la segmentación) y los ejemplos literales de siempre en este log.
- 0 huérfanas y 0 pipes de alias sin escapar en tablas.
- Frontmatter completo y 0 `sources` inexistentes.
- Todas las páginas están en [[index]], y todas las que no son glosario ni examen están en [[guia-estudio]].

**Pendiente (decide el humano):**
- Traer clippings de **API Gateway** (timeout, VPC Link V2, payload format), **DynamoDB** (límites, precios, MRSC), **Elastic Beanstalk** (plataformas, Cluster Mode) y **Athena** (precio), para cruzar los agregados DVA.
- ¿Cheat sheet de repaso **serverless** (API Gateway + Lambda + DynamoDB)? Los tres "Extra para el DVA" ya son tablas de escenario → respuesta.

## [2026-10-26] lint | Revisión post-ingest de los módulos 16–18

**Estructural (OK):** mismo script que la verificación del ingest, corrido de nuevo después de las ediciones automáticas de abajo.
- 0 links rotos nuevos, 0 huérfanas, 0 pipes sin escapar y frontmatter completo.
- Cobertura de [[index]] y [[guia-estudio]] completa.
- [[demos]]: 99 filas de demo, igual a la cabecera.

**Corregido:**
- **Primera mención sin link a las páginas nuevas:** 69 links en 56 páginas escritas antes de que existieran. Son DynamoDB, API Gateway, Elastic Beanstalk, ElastiCache y Athena, más los términos nuevos `strong consistency`, `sticky sessions`, `exponential backoff`, `NoSQL`, `soft limit` y `event source mapping`. Se linkeó la **primera mención** fuera de código, headings y links existentes, con el pipe escapado dentro de tablas.
- **Primera mención anterior al link:** 34 casos donde el link quedó más abajo (por ejemplo, en "Integración") y la primera mención en texto seguía sin link. Se linkeó la mención más temprana; los links de las listas de integración se mantienen. Entre ellos, [[Lambda]] ("detrás de API Gateway"), [[paas]] ("Ejemplos en AWS: Elastic Beanstalk"), [[stateless]] y [[XRay]] (tabla de integraciones).
- **Dato desactualizado:** [[dva-deployment]] decía "✅ para ECS, EC2 y Lambda; **falta Beanstalk**" en la fila de estrategias de deployment. Ahora dice "y Beanstalk (módulo 17)", con link a [[beanstalk-deployment-policies]].

**Contradicciones (revisado sin cambios):** coinciden entre páginas el timeout de 29 s de API Gateway (incluida la tabla ALB vs API Gateway de [[Lambda]]), los 10 MB de payload frente a los 6 MB de Lambda síncrona, los 10.000 rps con burst de 5.000, los 400 KB por item, 5 LSI y 20 GSI, y la consistencia eventual por default de DynamoDB en [[eventual-consistency]].

**Temas sin página, por cantidad de páginas que los mencionan:** ELB/ALB (43), SNS (29), SQS (27), Kinesis (17), Auto Scaling (16), Systems Manager fuera de Parameter Store (14), Cognito (9), WAF (7) y Step Functions (6). API Gateway, DynamoDB, Beanstalk y ElastiCache salieron de la lista con este ingest. Para DVA-C02 la prioridad es **SQS/SNS** y **Cognito**. ELB y Auto Scaling llegan con `Scaling, Load Balancing & High Availability.md`, que el humano está tomando.

**Para el humano:** hay un `Sin título.md` **vacío** (0 bytes) en la raíz del vault, probablemente creado por Obsidian. No se tocó.

## [2026-11-16] segmentación | Módulo 19 — Application Services, Event-Driven y Serverless

- Pedido explícito del humano: versión mejorada de `Application Services, Event-Driven y Serverless.md` de `raw/notas curso/`, con el formato de los módulos 13 a 18. **Numeración según el orden de estudio:** las imágenes son del 13 al 15 de noviembre, después de DynamoDB, así que es el módulo **19**. Se creó `raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/` con su índice y **38 secciones** (19.01–19.38):
  - Arquitectura event-driven (monolito → tiers → colas → microservicios → EDA).
  - Lambda in-depth: 8 secciones (fundamentos y límites, networking, seguridad, logging y observabilidad, invocación sync/async, event source mappings, versiones, cold start y concurrencia).
  - CloudWatch Events y EventBridge, con los 2 links de la demo de control de EC2.
  - SNS en 2 secciones y SQS en 7 (arquitectura, desacoplar y escalar, Standard vs FIFO con polling y seguridad, comparativa Standard vs FIFO, Extended Client Library, delay queues y DLQ).
  - Step Functions en 4 secciones y API Gateway 101 en 5 (arquitectura, autenticación y endpoints, stages, códigos de error, caching).
  - Demo Pet-Cuddle-O-Tron.
  - Kinesis Data Streams, comparativa SQS vs Kinesis, Firehose y Data Analytics.
  - Cognito en 3 secciones (conceptos y user pools, identity pools, arquitecturas).
  - Demo Web Identity Federation y extra DVA.
- **Superposición con los módulos 14 y 16:** las partes "Lambda in-depth" y "API Gateway 101" repiten temas de 14.xx y 16.xx. Se segmentaron completas, porque el contenido tiene que ser idéntico al original, y llevan links 🔗 cruzados a las secciones de esos módulos.
- **Agregados:** mismo criterio que en las segmentaciones anteriores. "(agregado)" y la negrita de línea completa se integraron como texto normal, con negrita interna en términos clave y backticks en APIs, parámetros y policies. Las "(Aclaración: …)" pasaron a callouts `[!note] Precisión`, salvo el de Kinesis Data Analytics discontinuado, que es `[!warning]`. Los "Para el examen" del instructor pasaron a `[!tip]`/`[!warning]`. Las listas paralelas pasaron a tabla (polling, estados, códigos de error, tipos de endpoint, métodos de autenticación). El "Extra para el DVA" quedó en dos tablas (límites que cambiaron y escenario → respuesta) con columna de sección, como 18.21. **La cursiva `_término_` del original se mantuvo**, como en el módulo 13.
- **Agregados mínimos de síntesis**, todos derivados del propio texto:
  - Tabla visibility timeout vs delay queue (19.18).
  - Tabla de las tres arquitecturas de Cognito (19.36).
  - Una línea de descripción para `States.HeartbeatTimeout` y `States.Permissions` (19.22).
- **Meta-notas eliminadas:** "(Nota: no puse la descripción porque creo que la imagen es bastante autoexplicativa.)". La etiqueta "_(Relleno a partir de la diapositiva):_" se sacó, conservando el contenido como "La diapositiva resume: …" o "En el diagrama, …".
- **Correcciones sobre el original:**
  - El link `CommonErrors.html` estaba en Caching y pasó a **Códigos de error** (19.27), que es donde el texto lo anuncia.
  - La descripción de la arquitectura de Step Functions pasó a pasos numerados (19.23).
  - Los links sueltos de demos y docs quedaron como `<url>`.
- **Verificación (script en el scratchpad):**
  - Embeds 48/48: el mismo conjunto de imágenes que el original.
  - Los 20 links externos presentes (13 `learn.cantrill.io`).
  - Cadena anterior/siguiente completa (cabecera y pie), y el índice coincide con los archivos.
  - 0 meta-notas residuales y 0 `**` desbalanceados.
  - 251 KB contra 209 KB del original: no se resumió.
- **Links a la wiki pendientes de ingest:** `[[SQS]]`, `[[SNS]]`, `[[StepFunctions]]`, `[[Kinesis]]` (pensado como hub para Streams, Firehose y Analytics) y `[[Cognito]]`. El resto (`[[Lambda]]`, `[[EventBridge]]`, `[[APIGateway]]`, `[[lambda-invocation-models]]`, `[[dead-letter-queue]]`, etc.) ya existe.
- [[00 Índice general]] suma el módulo 19.
- **No se tocó** `wiki/`, [[index]], [[guia-estudio]], [[demos]] ni `raw/notas curso/`: el ingest de este módulo queda pendiente.

## [2026-11-16] ingest | Módulo 19 — Application Services, Event-Driven y Serverless

**Fuentes:**
- Las 38 secciones de `raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/` (segmentadas hoy).
- **No hay clippings** de SQS, SNS, Step Functions, Kinesis ni Cognito: las páginas nuevas llevan ⚠️ "sin contraste con doc oficial".
- **Chequeo de modificados** (mtime vs `updated:`): solo aparecen los falsos positivos ya conocidos (01.xx, 02.01, 04.06, 09.12, 10.04, clippings con CRLF). 11.03 solo realineó el separador de una tabla (confirmado con `git diff`). Nada extra que ingestar.

**Páginas nuevas (20):**
- **Servicios (5):** [[SQS]], [[SNS]], [[StepFunctions]], [[Kinesis]] (hub de Data Streams, Firehose y Analytics) y [[Cognito]].
- **Concepto (1):** [[event-driven-architecture]].
- **Comparaciones (4):** [[sqs-standard-vs-fifo]], [[sqs-vs-kinesis]], [[kinesis-data-streams-vs-firehose]] y [[cognito-user-pools-vs-identity-pools]].
- **Glosario (10):** [[visibility-timeout]], [[long-polling]], [[fanout]], [[pub-sub]], [[loose-coupling]], [[jwt]], [[shard]], [[at-least-once-delivery]], [[poison-pill]] y [[event-bus]].

**Páginas ampliadas:**
- [[EventBridge]] deja de ser página inicial. Suma buses, `PutEvents`, patterns, input transformer, permisos de targets, reintentos y DLQ, archive/replay, Scheduler, Pipes y la demo de control de EC2. Se conservó todo lo de S3.
- **Lambda:**
  - [[Lambda]]: "Docker no es Lambda", recursive loop detection.
  - [[lambda-invocation-models]]: códigos 200/202/204, Destinations vs DLQ ampliado, SQS y Kinesis en detalle, idempotencia de la clase.
  - [[lambda-concurrency]]: escalado de 1.000 cada 10 s, 100 sin reservar, restricciones de SnapStart.
  - [[lambda-in-vpc]]: tabla forma vieja vs Hyperplane, public networking.
  - [[lambda-versions-and-aliases]] y [[execution-role-vs-resource-policy]]: targets de EventBridge, queue policy del fanout.
- **API Gateway:**
  - [[api-gateway-security]]: `COGNITO_USER_POOLS` valida el ID token, o el access token si hay scopes.
  - [[APIGateway]] y [[api-gateway-stages-and-deployments]]: fuentes 19.24–19.29.
- 12 términos de glosario con backlinks y fuentes nuevas.
- **Dominios:** [[dva-development]] (salen SQS/SNS, Step Functions y Kinesis; queda OpenSearch), [[dva-security]] (sale Cognito) y [[dva-troubleshooting]] (mensajería y streams).

**[[guia-estudio]]:**
- **Bloque 13 nuevo** (eventos, mensajería, orquestación y streaming).
- [[EventBridge]] se mueve del bloque 7 al 13.
- El bloque 11 suma Cognito.
- IaC, CI/CD y PaaS pasan a ser los bloques 14, 15 y 16.

**[[demos]]:** +13 (EC2 control ×2, Pet-Cuddle-O-Tron ×6, Web Identity Federation ×5), total **112**.

**[[index]]:** 273 páginas (114 de conocimiento + 156 de glosario + 3 de examen); 301/301 secciones. Al backlog se suman `task-token` y `enhanced-fan-out`.

## [2026-11-16] lint | Profundo, post-ingest del módulo 19

**Estructural (OK):** 0 links rotos nuevos (los únicos son los ejemplos literales de este log y el embed faltante preexistente de 16.16). 0 huérfanas, 0 pipes sin escapar en tablas, frontmatter completo, 0 `sources` inexistentes o vacíos. Todas las páginas están en [[index]], y las de estudio en [[guia-estudio]].

**Corregido:** **94 links de primera mención** en ~58 páginas escritas antes de que existieran las páginas nuevas. SQS (22), SNS (24), Kinesis (11), Step Functions (3), Cognito (3), y términos: visibility timeout (6), shard (5), fanout (4), event-driven (4), pub/sub (3), JWT (3), at-least-once (3), long polling (2) y event bus (1). Fuera de código, headings y links existentes, con el pipe escapado en tablas. No se tocaron los `updated:`, porque es solo formato.

**Contradicciones (revisado, sin cambios):** coinciden entre páginas el visibility timeout ≥ 6× el de la función, la retención de Kinesis (24 h–365 días), el payload asíncrono de Lambda (256 KB clásico / 1 MB), el límite de 256 KB de un destino SNS y el burst viejo de Lambda (marcado como material viejo).

**Imágenes sin uso (6, todas sin commitear), pendiente de decisión del humano:**
- 5 son **duplicados exactos (md5)** de imágenes ya embebidas: `20261020000312` (= `…000349`), `20261020000320` (= `…000341`), `20261020001232` (= `…001237`), `20261023234801` (= `…234828`) y `20261023234841` (= `…234900`). Candidatas a borrar; no se recuperan desde git.
- `20261031005855` ("Architecture Evolution #1") es del módulo de Scaling, todavía sin segmentar: se conserva.
