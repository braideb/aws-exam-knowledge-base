# Guía de Estudio — AWS Knowledge Base

> El LLM mantiene este archivo actualizado en cada ingest (ver `CLAUDE.md` → sección `guia-estudio.md`). Propone el **orden de aprendizaje** del material ya ingestado en `wiki/` — no está organizado por examen ni por peso de dominio (eso vive en `index.md`), sino por prerequisitos conceptuales: qué conviene entender antes de qué.

**Última actualización:** 2026-11-16 *(ingest del módulo 19 — Application Services, Event-Driven y Serverless. **Un bloque nuevo, un movimiento y Cognito en el bloque de APIs.**

- **Bloque 13 — Integración de aplicaciones: eventos, mensajería, orquestación y streaming**, inmediatamente después de NoSQL. Abre con [[event-driven-architecture]], que es el mapa (de monolito a colas y eventos). Sigue SQS, que es la pieza de desacople más simple, y después SNS, que se entiende por contraste con la cola (push vs pull) y cuyo fanout supone SQS. EventBridge va después de SNS porque es pub/sub con reglas. Step Functions, después de los tres: orquesta lo que ellos coreografían, y su gran motivo son los límites de Lambda (bloque 9). Kinesis cierra el bloque: necesita los streams de DynamoDB (bloque 12), los event source mappings (bloque 9) y la idea de cola para la comparación final [[sqs-vs-kinesis]].
- **Movimiento:** [[EventBridge]] sale del Bloque 7 (observabilidad) y pasa al 13. Dejó de ser una página inicial, y su versión completa (targets, permisos, Scheduler, Pipes) supone Lambda, SQS y SNS.
- **Bloque 11** pasa a ser **APIs y usuarios de la app**: suma [[Cognito]] y [[cognito-user-pools-vs-identity-pools]] al final, después de [[api-gateway-security]], que ya los anticipaba. Se apoyan en STS y roles (bloque 2) y en S3 (bloque 5).
- **IaC pasa a ser el 14, CI/CD el 15 y PaaS el 16**, sin cambios internos. El worker tier de Beanstalk ahora se lee con SQS ya visto.

Anterior, 2026-10-26: ingest de los módulos 16, 17 y 18 — API Gateway, Elastic Beanstalk, NoSQL y DynamoDB. **Tres bloques nuevos; IaC y CI/CD se corren.**

- **Bloque 11 — APIs (API Gateway)**, inmediatamente después de Entrega global. Necesita Lambda y sus aliases (bloque 9) para integraciones y stage variables, y ACM + CloudFront (bloque 10) para los endpoints edge-optimized y los custom domains.
- **Bloque 12 — NoSQL, caching y analítica**, después de APIs: completa el trío serverless API Gateway → Lambda → DynamoDB. Se apoya en las bases relacionales (bloque 6) para el contraste, en los VPC endpoints (bloque 3), en los event source mappings de Lambda (bloque 9, para los streams) y en las sesiones off-host del bloque 4. Athena cierra el bloque porque consulta S3 y los logs del bloque 7.
- **IaC pasa a ser el 13 y CI/CD el 14**, sin cambios internos: siguen después de los servicios que despliegan (SAM ahora también declara APIs y tablas).
- **Bloque 15 — PaaS (Elastic Beanstalk)**, último: por detrás es CloudFormation (bloque 13), sus deployment policies se entienden por contraste con CodeDeploy (bloque 14), su plataforma multi-container es ECS (bloque 8) y la regla de "RDS fuera del environment" supone RDS (bloque 6).

Anterior, 2026-10-18: ingest de los módulos 13, 14 y 15 — R53 y CloudFront, Lambda en profundidad, Developer Tools CI/CD. **Tres bloques nuevos y dos movimientos.**

- **Bloque 9 — Serverless (Lambda)**, después de Containers. Lo necesita todo: IAM roles (2), VPC (3), EFS (5), CloudWatch/X-Ray (7) y ECR para las container images (8).
- **Bloque 10 — Entrega global: DNS avanzado y CDN**, después de Lambda. Las routing policies se apoyan en health checks con alarmas de CloudWatch (7) y en el ALB, y la comparación CloudFront Functions vs Lambda@Edge necesita Lambda.
- **Bloque 12 — CI/CD**, al final. CodePipeline despliega a CloudFormation, ECS y Lambda, y CodeDeploy mueve aliases de Lambda.
- **Movimientos de orden:** [[lambda-in-vpc]] sale del Bloque 3 y pasa al 9, justo después del hub [[Lambda]], porque ahora que existe la página del servicio se lee mejor como su pata de red. [[CloudFront]] sale del Bloque 5 y pasa al 10, porque dejó de ser una página inicial y su versión completa necesita Lambda, ACM y la noción de caching.
- IaC pasa a ser el **Bloque 11** y suma [[SAM]] al final.

Anterior, 2026-10-10: ingest del módulo 12 — CloudFormation: **no hay bloque nuevo**, pero el **Bloque 9 (IaC)** deja de ser un stub y se vuelve un bloque completo de 5 páginas. El orden interno sigue los prerequisitos: el hub [[wiki/services/CloudFormation]] fija el vocabulario → [[cloudformation-template]] (el "para qué" de la portabilidad) → [[cloudformation-intrinsic-functions]] (el "cómo") → [[cfn-init-and-signals]] (va después de [[ec2-bootstrapping]] del bloque 4, porque lo contrasta) → [[nested-stacks-vs-cross-stack-references]] (cierra; supone Outputs/Export). El bloque **sigue último** porque una template referencia recursos de todos los bloques anteriores. Anterior, 2026-10-05: ingest del módulo 11 — Advanced Storage: **no hay bloque nuevo**. [[EFS]], [[FSx]] y [[efs-vs-fsx]] entran al **Bloque 5**, **entre [[s3-storage-classes]] y [[KMS]]**. No van al bloque 4 aunque sean almacenamiento porque se apoyan en S3: las storage classes y lifecycle de EFS calcan las de S3, y FSx for Lustre usa un bucket como repositorio. Además necesitan VPC y security groups (bloque 3) y [[storage-types]] y los créditos de gp2 (bloque 4). Van antes de KMS para no cortar la secuencia KMS → s3-encryption → Parameter Store, que se encadena por el cifrado. Anterior, 2026-10-03: ingest del módulo 10 — Databases (SQL): **bloque nuevo, el 6 — Bases de datos relacionales**, ubicado **inmediatamente después de "Almacenamiento y cifrado"**. Necesita [[EC2]] y [[EBS]] (bloque 4: RDS es un servidor con su EBS), [[VPC]] y security groups (bloque 3), [[KMS]] (bloque 5: el cifrado de RDS) y [[SSMParameterStore]] (bloque 5: Secrets Manager se entiende por contraste). Nada de observabilidad ni de containers lo necesita, así que no hace falta llevarlo más atrás. **Cambio de orden:** [[parameter-store-vs-secrets-manager]] **se mueve del Bloque 5 al 6**, justo después de [[SecretsManager]], porque la comparación recién se entiende entera con las dos páginas leídas. Observabilidad, Containers e IaC pasan a ser los bloques **7, 8 y 9**. En el historial de abajo los números de bloque son los de **cada fecha**. Anterior, 2026-09-30: ingest del módulo 09 — Advanced EC2: **no hay bloque nuevo**, porque el módulo se reparte según sus prerequisitos. En el **Bloque 4** entran [[placement-groups]] (después de [[ec2-instance-types]], porque necesita enhanced networking y la noción de AZ) y [[ec2-bootstrapping]] (después de [[ec2-instance-metadata]], porque el user data sale del mismo endpoint y el baking supone AMI). En el **Bloque 5** entran [[SSMParameterStore]] y [[parameter-store-vs-secrets-manager]], **después de [[KMS]]**, porque SecureString se apoya en KMS. Los instance roles se leen en el Bloque 2 ([[IAM]]) y el CloudWatch Agent en el Bloque 6 ([[CloudWatchLogs]]). Anterior, 2026-09-28: ingest del módulo 08 — Containers, ECS y ECR: **bloque nuevo, el 7 — Containers**, que se ubica **después de observabilidad y antes de IaC**. Va después del 6 y no pegado a cómputo (bloque 4) porque ECS reusa casi todo lo anterior: [[virtualization]] y [[EC2]] (bloque 4), ENIs y security groups (bloque 3), roles (bloque 2), y [[CloudWatchLogs]] + el daemon de [[XRay]] como [[sidecar]] (bloque 6). IaC pasa a ser el bloque 8. Anterior, 2026-09-24: ingest del módulo 07 — Monitoring and logging: [[XRay]] entra al Bloque 6 **entre Logs y CloudTrail**, cerrando las tres patas de la observabilidad —métricas, logs, trazas— antes de pasar a auditoría; [[vpc-flow-logs]] no se mueve del Bloque 3, porque se entiende por los firewalls, pero su lectura profunda suma 07.08. Anterior, 2026-09-22: ingest de VPC 05.09–05.13 y del módulo 06 — EC2. Dos cambios de orden, no solo agregados: **[[storage-types]] se adelanta al Bloque 4**, porque es prerequisito tanto de EBS como de S3 y hasta ahora el bloque de S3 lo daba por sabido; y el **Bloque 4 deja de ser una sola página** para convertirse en el más largo de la guía, con cómputo y almacenamiento en bloque juntos. El Bloque 3 suma las cuatro páginas nuevas de VPC)*
**Páginas cubiertas:** 114 (110 de estudio + 4 mapas de dominio DVA-C02) + 156 términos de glosario (transversales) + 3 cheat sheets de repaso

---

## Cómo leer esta guía

- Cada bloque agrupa temas que se apoyan entre sí.
- Dentro de un bloque, el orden importa: lo de arriba es prerequisito de lo de abajo.
- Los bloques van de fundamentos a especialización, pero un tema puede volver a aparecer referenciado más adelante si otro bloque lo necesita como base.
- Un tema se estudia una sola vez acá, aunque aplique a varios exámenes (DVA-C02, SAA-C03, DOP-C02).
- Cada bloque cierra con **📖 Lectura profunda**: las secciones de las notas del curso (segmentadas, con navegación propia) que traen las analogías, demos y detalle completo — las páginas wiki son el condensado de examen. Las demos prácticas están indexadas en [[demos]]; el mapa completo de las notas está en [[00 Índice general]].
- El **glosario** (`wiki/glossary/`) **no forma parte de la secuencia**: es material de consulta al paso. Cuando una página use un término que no te suena, seguí el link y volvé. El catálogo completo está en [[index]]. Si preferís, al empezar el Bloque 1 leé de una sola vez los términos de *resiliencia* y *modelos de servicio* — son el vocabulario que usan todas las páginas posteriores.

---

## Bloque 1 — Fundamentos de AWS

*El mapa mental sobre el que se apoya todo lo demás: qué es una region, quién es responsable de qué, y el vocabulario de resiliencia.*

1. [[global-infrastructure]] — regions, AZs, edge locations, zonas de red, niveles de resiliencia. *Primero porque todo servicio se describe en estos términos.*
2. [[shared-responsibility-model]] — qué configura AWS y qué configurás vos. *Encuadra cada servicio que veas después.*
3. [[aws-account]] — la cuenta como contenedor, root user, MFA. *El punto de partida práctico de cualquier trabajo en AWS.*
4. [[ha-ft-dr]] — HA vs FT vs DR, RPO/RTO. *Cierra el bloque: vocabulario de resiliencia que reaparece en S3 replication, multi-AZ, etc.*

> 📖 Lectura profunda: [[01.01 Servicios públicos vs. privados]] · [[01.02 AWS Global Infrastructure]] · [[01.03 Availability Zones (AZ)]] · [[01.12 Modelo de responsabilidad compartida (Shared Responsibility Model)]] · [[01.13 HA vs. FT vs. DR]] · [[02.01 Cuenta de AWS (AWS Account)]] · [[02.02 Multi-Factor Authentication (MFA)]]

## Bloque 2 — Identidad y acceso

*Quién puede hacer qué. Prerequisito de TODOS los servicios: cada recurso que toques está detrás de una policy.*

1. [[IAM]] — users, groups, roles, STS, access keys, federación. *La entidad antes que la regla.*
2. [[iam-policy-evaluation]] — anatomía de policies, Deny>Allow>Default, cómo se combinan los tipos. *El motor de decisiones detrás de IAM.*
3. [[arn]] — el formato con que las policies nombran recursos. *Corto; leerlo pegado a policies.*
4. [[aws-cli]] — profiles, cadena de credenciales, acceso programático. *La práctica de todo lo anterior desde la terminal.*
5. [[Organizations]] — multi-cuenta, consolidated billing, SCPs. *Al final: los SCPs solo se entienden sabiendo evaluación de policies.*

> 📖 Lectura profunda: [[02.03 IAM — Conceptos básicos]] · [[02.04 IAM Access Keys]] · [[02.05 Demostración - AWS CLI y perfiles]] · [[03.01 IAM Identity Policies]] · [[03.02 IAM Users]] · [[03.03 ARN (Amazon Resource Name)]] · [[03.04 Restricciones y datos útiles de IAM]] · [[03.05 IAM Groups]] · [[03.06 IAM Roles]] · [[03.07 Cuándo usar IAM Roles - los cinco escenarios]] · [[03.08 Service-Linked Roles]] · [[03.09 Security Token Service (STS)]] · [[03.10 AWS Organizations]] · [[03.11 Service Control Policies (SCP)]] · [[09.03 EC2 Instance Roles e Instance Profiles]] *(instance roles en detalle; conviene leerla junto con el IMDS del bloque 4)*

## Bloque 3 — Redes (VPC) y DNS

*Dónde viven los recursos, cómo se mueve el tráfico, quién lo filtra y cómo se los encuentra por nombre. Prerequisito directo de EC2 (bloque 4).*

1. [[VPC]] — la red privada completa: default vs custom, CIDR, subnets, DNS/DHCP, route tables, IGW, SGs/NACLs, NAT. *La página hub del bloque; leerla entera primero, aunque los detalles de firewall y NAT se profundizan después.*
2. [[vpc-design]] — cómo elegir el rango y cortar las subnets (AZs × tiers). *Después de VPC porque usa sus reglas (`/16`–`/28`, 5 IPs reservadas); antes de firewalls porque define los tiers que ellos separan.*
3. [[security-groups-vs-nacls]] — stateful vs stateless, ephemeral ports, SG vs NACL. *Requiere entender subnets y routing; es la comparación de red que más cae en el examen.*
4. [[nat-gateway-vs-nat-instance]] — salida a internet desde private subnets, zonal vs regional, IPv6. *Al final de la parte de VPC: supone public/private subnets, route tables, Elastic IPs y security groups.*
5. [[vpc-flow-logs]] — metadatos del tráfico, ACCEPT/REJECT, destinos. *Va justo después de los firewalls: leer un REJECT y saber si cortó el SG o la NACL solo tiene sentido sabiendo que uno es stateful y el otro no.*
6. [[vpc-endpoints]] — acceso privado a servicios de AWS sin salir a internet. *Después de NAT, porque el argumento es "esto evita el rodeo por el NAT"; y después de routing, porque el gateway endpoint es una ruta.*
7. [[gateway-vs-interface-endpoint]] — la comparación de examen. *Inmediatamente después.*
8. [[vpc-peering]] — unir dos VPCs. *Cierra la parte de conectividad; reusa longest prefix match y el planeamiento de CIDRs de [[vpc-design]].*
9. [[Route53]] — el hub de DNS: registrar vs hosting, hosted zones públicas/privadas, split-view, records, TTL, alias, health checks. *Se apoya en el DNS de la VPC (Route 53 Resolver, VPC +2); útil antes de hosting en S3. Los health checks basados en alarmas se terminan de entender en el bloque 7; las routing policies van en el bloque 10.*
10. [[alias-vs-cname]] — la comparación que cae en el examen. *Inmediatamente después de Route53.*

> ↪️ [[lambda-in-vpc]] **se movió al Bloque 9**, después del hub [[Lambda]].

> 📖 Lectura profunda: [[01.04 Default VPC (Virtual Private Cloud) — Basics]] · [[05.00 Virtual private cloud (VPC) Basics — Índice|Módulo 05 completo (05.01–05.13: sizing, custom VPC, subnets, routing e IGW, stateful vs stateless, NACLs, security groups, NAT Gateway, endpoints, flow logs, Lambda en VPC, peering, cheat sheet)]] · [[07.08 VPC Flow Logs]] · [[01.14 Route 53 (R53) — Fundamentos]] · [[01.15 DNS Record Types]] · [[13.01 R53 Hosted Zones]] · [[13.02 R53 Public Hosted Zones]] · [[13.03 R53 Private Hosted Zones]] · [[13.04 R53 CNAME vs ALIAS]] · [[13.06 Route 53 Health Checks]] · [[13.13 Interoperability]]
> 🎯 Repaso: [[vpc-cheat-sheet]] al terminar el bloque.

## Bloque 4 — Cómputo y almacenamiento en bloque

*El bloque más largo de la guía (12 páginas). Arranca con el andamiaje (qué es virtualizar, qué tipos de almacenamiento existen) y recién después entra en EC2 y EBS, que se explican el uno al otro.*

1. [[virtualization]] — de la binary translation a SR-IOV y Nitro. *Corto y opcional si vas con el tiempo justo, pero explica varios "¿por qué?" que aparecen después (el cifrado de EBS sin costo de rendimiento, Enhanced Networking).*
2. [[storage-types]] — DAS vs NAS, block/file/object, efímero vs persistente, `IO block size × IOPS = throughput`. *Adelantado a propósito desde el bloque de S3: es prerequisito de EBS **y** de S3, y sin la fórmula no se entienden los tipos de volumen.*
3. [[EC2]] — el hub: arquitectura y hosts, ciclo de vida, estados, ENI/IPs/DNS, Elastic IP, AMI, status checks. *Requiere VPC y security groups (bloque 3) e IAM roles (bloque 2).*
4. [[ec2-instance-types]] — las cinco categorías y el esquema de nombres. *Después de EC2 porque es una decisión sobre una instancia que ya sabés qué es.*
5. [[placement-groups]] — cluster vs spread vs partition. *Después de instance types: el cluster exige tipos compatibles con [[enhanced-networking]], y los límites (7 por AZ) suponen saber qué es una AZ y un rack.*
6. [[EBS]] — volúmenes, snapshots, lazy restore, FSR, cifrado. *Acá se cobra lo de [[storage-types]] y lo de [[KMS]]; si no diste KMS todavía, volvé a esta sección después del bloque 5.*
7. [[ebs-volume-types]] — gp2/gp3/io1/io2/st1/sc1. *La comparación que más cae de almacenamiento.*
8. [[instance-store-vs-ebs]] — efímero vs persistente y la escalera de IOPS. *Cierra el almacenamiento: solo tiene sentido con los dos anteriores leídos.*
9. [[ec2-instance-metadata]] — IMDS, credenciales del role, IMDSv1 vs IMDSv2. *Necesita [[IAM]] (bloque 2) para entender qué se está robando en el ataque.*
10. [[ec2-bootstrapping]] — user data, boot time to service time, bootstrapping vs AMI baking. *Justo después del IMDS: el user data sale del mismo endpoint, y el baking supone la AMI de [[EC2]] y el [[golden-ami]].*
11. [[ec2-purchase-options]] — On-Demand, Spot, Reserved, Savings Plans, Dedicated, Capacity Reservations. *Al final: decidir cómo pagar supone saber qué estás pagando.*
12. [[horizontal-vs-vertical-scaling]] — el trade-off y las sesiones off-host. *Cierra el bloque y es la bisagra hacia arquitectura de aplicaciones.*

> 📖 Lectura profunda: [[01.05 Elastic Compute Cloud (EC2) — Basics]] · [[01.06 Amazon Machine Image (AMI)]] · [[01.07 Conectarse a EC2]] · [[06.00 Elastic Compute Cloud (EC2) — Índice|Módulo 06 completo (06.01–06.24: virtualización, arquitectura, instance types, storage, EBS y sus tipos, instance store, snapshots, cifrado, ENI/IPs/DNS, Elastic IP, AMI, purchase options, status checks, scaling, IMDS)]] · [[09.01 Bootstrapping EC2 con User Data]] · [[09.02 Boot Time to Service Time y AMI Baking]] · [[09.08 Placement Groups — Overview]] · [[09.09 Cluster Placement Groups]] · [[09.10 Spread Placement Groups]] · [[09.11 Partition Placement Groups]] · [[09.12 Enhanced Networking (SR-IOV, ENA, EFA)]] · [[09.13 EBS Optimized]]
> 🎯 Repaso: [[ec2-cheat-sheet]] al terminar el bloque.

## Bloque 5 — Almacenamiento y cifrado

*S3 primero como servicio, después sus dimensiones económicas, el file storage compartido (EFS y FSx) y la seguridad. Da por sabido [[storage-types]], que se lee en el bloque 4.*

1. [[S3]] — el servicio completo: seguridad, versioning, performance, replication, presigned URLs, CORS, events, object lock. *Requiere policies (bloque 2).*
2. [[s3-storage-classes]] — clases de almacenamiento + lifecycle. *La dimensión económica de S3.*
3. [[EFS]] — NFS para Linux, mount targets, Regional vs One Zone, throughput modes, Standard/IA/Archive, Lambda + EFS. *Después de las storage classes de S3, porque las suyas funcionan igual. Necesita security groups (bloque 3) y los créditos de burst de gp2 (bloque 4).*
4. [[FSx]] — FSx for Windows (SMB, AD) y FSx for Lustre (HPC, repositorio S3). *Se entiende por contraste con EFS. Lustre supone S3.*
5. [[efs-vs-fsx]] — la comparación de examen: protocolo, SO, palabras disparadoras. *Inmediatamente después.*
6. [[KMS]] — claves, DEKs, envelope encryption, key policies. *Antes del cifrado de S3, porque SSE-KMS se apoya en esto.*
7. [[s3-encryption]] — client-side vs SSE-C/S3/KMS + bucket keys. *La síntesis: une S3 con KMS.*
8. [[SSMParameterStore]] — configuración y secretos: String / StringList / SecureString, jerarquías, tiers. *Después de KMS, porque SecureString es KMS + doble permiso. Abre el hilo de "dónde van los secretos" que empieza en [[ec2-bootstrapping]]; lo cierra [[SecretsManager]] en el bloque 6.*
> ↪️ [[CloudFront]] **se movió al Bloque 10** (Entrega global), donde se lee completo con ACM, caching y Lambda@Edge.

> 📖 Lectura profunda: [[01.08 S3 Buckets — Basics]] · [[01.09 S3 — Patterns y Anti-Patterns]] · [[04.00 S3 — Índice|Módulo 04 completo (04.01–04.17: security, versioning, performance, KMS, encryption, storage classes, replication, presigned URLs, CORS, object lock)]] · [[11.00 Advanced Storage — Índice|Módulo 11 completo (11.01–11.08: EFS, demo de EFS, FSx for Windows, FSx for Lustre, comparativa)]] · [[09.04 SSM Parameter Store]] · [[09.05 Demostración - Parameter Store]]

## Bloque 6 — Bases de datos relacionales

*De "instalo MySQL en la instancia" a una base gestionada, con HA, réplicas, backups, cifrado y credenciales que rotan solas. Se apoya en EC2/EBS (bloque 4), VPC y security groups (bloque 3), y KMS y Parameter Store (bloque 5).*

1. [[databases-on-ec2]] — la base self-managed: cuándo se justifica y por qué casi nunca. *Primero, porque es el punto de partida del curso y explica qué te ahorra RDS.*
2. [[RDS]] — el hub: DB instance en la VPC, DB subnet group, Multi-AZ, read replicas, backups, cifrado, IAM DB auth, RDS Proxy. *Usa [[EBS]] (cada instancia tiene el suyo) y [[KMS]].*
3. [[rds-automated-backups-vs-snapshots]] — retención, PITR vs punto fijo, restore = endpoint nuevo. *Inmediatamente después de RDS: es la parte de backups ampliada y la base del razonamiento RPO/RTO.*
4. [[Aurora]] — cluster con storage compartido, 15 replicas, endpoints, backtrack, clone, Serverless y Global Database. *Después de RDS, porque se explica por contraste con él.*
5. [[rds-vs-aurora]] — la comparación de arquitectura. *Inmediatamente después de Aurora.*
6. [[rds-ha-options]] — Multi-AZ instance vs cluster vs read replicas vs Aurora vs Global Database. *Recién acá, porque cruza todo lo anterior. Es la comparación que más cae del bloque.*
7. [[SecretsManager]] — secretos con rotación (Lambda o *managed*) e integración con RDS. *Al final: la rotación tiene sentido una vez que sabés qué credencial de RDS se rota.*
8. [[parameter-store-vs-secrets-manager]] — la comparación de examen (rotación). *Movida desde el bloque 5: con las dos páginas leídas se entiende entera.*

> 📖 Lectura profunda: [[10.00 Databases (SQL) — Índice|Módulo 10 completo (10.01–10.17: bases en EC2, RDS architecture y costos, Multi-AZ instance y cluster, backups y restore, read replicas, seguridad y TDE, IAM DB auth, Aurora, Serverless, Global Database, Secrets Manager, + 3 demos)]]
> 🎯 Repaso: [[databases-cheat-sheet]] al terminar el bloque. Para el razonamiento RPO/RTO de las bases, volvé a [[ha-ft-dr]] (bloque 1).

## Bloque 7 — Observabilidad y auditoría

*Ver qué pasa (métricas, logs y trazas) y auditar quién hizo qué. La reacción a eventos (EventBridge) se lee en el bloque 13.*

1. [[CloudWatch]] — arquitectura, namespaces, metrics, dimensions, resolution/retención, alarms. *La base conceptual del bloque.*
2. [[CloudWatchLogs]] — log groups/streams, CloudWatch Agent en EC2, metric filters, export a S3, subscriptions. *Extiende CloudWatch a logs; las subscriptions reusan Lambda/Kinesis como destinos, alcanza con saber que existen.*
3. [[XRay]] — distributed tracing, segments, service map, annotations. *Tercera pata de la observabilidad: tiene sentido después de métricas y logs, porque resuelve lo que ellos no pueden (seguir una request individual sin explotar la cardinalidad). Muy DVA.*
4. [[CloudTrail]] — auditoría de API, trails, global service events. *Después de Logs porque sus eventos suelen mandarse ahí.*
5. [[observability-costs]] — qué es gratis, qué se cobra y los 3 motores de gasto. *Va último del bloque: solo tiene sentido sabiendo qué son métricas custom, data events y dimensions. Cierra con la regla que ordena todo: el gobierno (IAM/Organizations/SCPs) es gratis, lo que se paga es observar.*

> ↪️ [[EventBridge]] **se movió al Bloque 13**: su versión completa supone Lambda, SQS y SNS. El contraste con el delay de [[CloudTrail]] sigue valiendo.

> 📖 Lectura profunda: [[01.11 CloudWatch — Basics]] · [[03.12 CloudWatch Logs]] · [[07.00 Monitoring and logging — Índice|Módulo 07 completo (07.01–07.08: arquitectura de CloudWatch, datos, resolution/retention, alarms, arquitectura de Logs, subscriptions y agregación, X-Ray, flow logs)]] · [[09.06 Logging en EC2 con CloudWatch Agent]] · [[09.07 Demostración - Logging y métricas con CloudWatch Agent]] · [[03.13 CloudTrail]] · [[03.14 Precios]]

## Bloque 8 — Containers

*Del "una VM por app" al "un proceso aislado por app": qué es un container, cómo lo orquesta AWS y dónde se guardan las images. Pesa en DVA por los roles de ECS y las estrategias de deployment.*

1. [[containers]] — VM vs container, images como layers read-only + R/W layer, Dockerfile, registry. *Primero, porque todo lo que sigue da por sabido qué es una image. Se apoya en [[virtualization]] (bloque 4).*
2. [[ECS]] — cluster, task definition, service, los tres roles, scaling en dos capas, rolling vs blue/green. *El corazón del bloque; necesita IAM roles (bloque 2), ENIs y SGs (bloque 3) y CloudWatch Logs / X-Ray (bloque 7).*
3. [[ecs-ec2-vs-fargate]] — los dos modos de cluster, networking (`awsvpc` vs `bridge`) y costos. *Inmediatamente después de ECS: es la decisión de examen del bloque, y usa [[ec2-purchase-options]].*
4. [[ECR]] — el registry: repositories, tags, scanning, repository policies, push. *Después de ECS porque su gotcha principal (quién hace el pull) solo se entiende sabiendo qué es el task execution role.*
5. [[EKS]] — Kubernetes 101 y Kubernetes managed. *Al final: se entiende por contraste con ECS (IRSA ↔ task role, Fargate profiles ↔ Fargate). Para DVA pesa menos que ECS.*

> 📖 Lectura profunda: [[08.00 Containers, ECS y ECR — Índice|Módulo 08 completo (08.01–08.10: containers, images y registry, demo de Docker en EC2, ECS concepts, cluster types, EC2 vs ECS vs Fargate, demo de Fargate, ECR, Kubernetes 101, EKS)]]

## Bloque 9 — Serverless (Lambda)

*Cómputo sin servidores: el corazón del dominio de Development del DVA. Va después de containers porque reusa casi todo lo anterior: IAM roles (bloque 2), VPC y NAT (bloque 3), EFS (bloque 5), CloudWatch, Logs y X-Ray (bloque 7) y ECR (bloque 8, para las container images).*

1. [[Lambda]] — el hub: ciclo de vida y cold starts, handler, límites, env vars, monitoring, layers, container images, ALB y Function URLs. *Primero: fija el vocabulario (execution environment, `$LATEST`, init vs handler).*
2. [[lambda-invocation-models]] — síncrono / asíncrono / event source mappings, reintentos, DLQ vs Destinations. *Inmediatamente después: es lo que más se pregunta y ordena los errores y los permisos de todo lo que sigue.*
3. [[lambda-concurrency]] — cold starts, reserved vs provisioned, throttling, SnapStart. *Supone el ciclo de vida del paso 1 y el throttling asíncrono del paso 2.*
4. [[lambda-versions-and-aliases]] — versiones inmutables, aliases, weighted routing. *Después de concurrencia porque la provisioned concurrency se configura sobre versión o alias; es la puerta a las stage variables del bloque 11 y al traffic shifting del bloque 15.*
5. [[execution-role-vs-resource-policy]] — quién puede qué. *Requiere [[iam-policy-evaluation]] (bloque 2) y los modelos de invocación (paso 2): S3 events → resource policy; SQS → execution role.*
6. [[lambda-in-vpc]] — red de la función, NAT, endpoints y EFS. *Movida desde el bloque 3: se lee mejor como la pata de red del servicio, con [[EFS]] (bloque 5) ya visto.*

> 📖 Lectura profunda: [[14.00 Lambda en profundidad — Índice|Módulo 14 completo (14.01–14.11: handler, versions, aliases, env vars, monitoring, demo VPC + EFS, layers, container images, ALB, resource policies, extra DVA)]] · [[05.11 Lambda en una VPC]] · la serie **Lambda in-depth** del módulo 19: [[19.02 Lambda — Fundamentos y límites]] · [[19.03 Lambda — Networking (public y VPC)]] · [[19.04 Lambda — Seguridad (execution role y resource policy)]] · [[19.05 Lambda — Logging y observabilidad]] · [[19.06 Lambda — Invocación sincrónica y asincrónica]] · [[19.07 Lambda — Event source mappings]] · [[19.08 Lambda — Versiones]] · [[19.09 Lambda — Cold start, warm start y concurrencia]]

## Bloque 10 — Entrega global: DNS avanzado y CDN

*Cómo llega el usuario a la aplicación desde cualquier lugar del mundo: qué responde el DNS y qué se sirve desde el edge. Necesita Route 53 (bloque 3), S3 (bloque 5), alarmas de CloudWatch (bloque 7, para los health checks) y Lambda (bloque 9, para Lambda@Edge).*

1. [[route53-routing-policies]] — las 8 policies y el árbol de decisión. *Primero: retoma el hub de [[Route53]] (bloque 3) con los health checks, que ahora se entienden enteros sabiendo alarmas de CloudWatch.*
2. [[CloudFront]] — el hub del CDN: edge, behaviours, origins, OAC, HTTPS, geo restriction, field-level encryption. *Movido desde el bloque 5.*
3. [[ACM]] — certificados: generado vs importado, regional + us-east-1. *Justo después de CloudFront: el porqué de us-east-1 solo tiene sentido con la distribution en mente.*
4. [[cloudfront-caching]] — TTL, invalidations, cache key y policies. *Supone behaviours (paso 2).*
5. [[signed-urls-vs-signed-cookies]] — contenido privado, y el contraste con las presigned URLs de [[S3]]. *Después de caching: los behaviours privados son otra configuración del behaviour.*
6. [[cloudfront-functions-vs-lambda-edge]] — lógica en el edge. *Cierra el bloque: necesita Lambda, sus versiones publicadas (bloque 9) y los cuatro puntos del flujo viewer ↔ origin.*

> 📖 Lectura profunda: [[13.00 R53 y CloudFront — Índice|Módulo 13 completo (13.01–13.25)]] · [[04.02 S3 Static Website Hosting]]

## Bloque 11 — APIs y usuarios de la app (API Gateway, Cognito)

*El frente HTTP de las aplicaciones serverless y quién puede usarlo. Necesita Lambda, sus modelos de invocación y sus aliases (bloque 9), y ACM + CloudFront (bloque 10) para los endpoints edge-optimized y los custom domains.*

1. [[APIGateway]] — el hub: resources, methods, stages, endpoint types, throttling, caching, CORS, monitoreo, códigos de error. *Primero: fija el vocabulario (invoke URL = endpoint + stage + resource) y la trampa nº 1 (sin deploy no hay cambios).*
2. [[rest-vs-http-vs-websocket-api]] — qué tipo de API elegir. *Inmediatamente después: es la decisión de examen más frecuente y condiciona todo lo demás (caching, authorizers, canary solo en REST).*
3. [[api-gateway-integrations]] — method vs integration, proxy vs mapping templates, integraciones directas, VPC Link, timeout. *Supone [[lambda-invocation-models]] (API Gateway invoca de forma síncrona) y [[execution-role-vs-resource-policy]].*
4. [[api-gateway-stages-and-deployments]] — deployments, stages, canary, stage variables + aliases. *Después de integrations, porque las stage variables se usan dentro del ARN de la integración; se apoya en [[lambda-versions-and-aliases]].*
5. [[api-gateway-security]] — IAM, resource policies, authorizers, API keys y usage plans. *Necesita [[iam-policy-evaluation]] (bloque 2) y los stages (paso 4), donde se asocian los usage plans.*
6. [[Cognito]] — user pools (login, JWT, triggers) e identity pools (credenciales temporales). *Después de la seguridad de APIs, que ya usa el authorizer de Cognito; se apoya en STS y roles (bloque 2) y en S3 (bloque 5) para la carpeta por usuario.*
7. [[cognito-user-pools-vs-identity-pools]] — la comparación de examen. *Cierra el bloque: JWT vs credenciales de AWS.*

> 📖 Lectura profunda: [[16.00 APIs y API Gateway — Índice|Módulo 16 completo (16.01–16.17, con la demo Mock / Lambda / SNS)]] · el repaso 101 del módulo 19 ([[19.24 API Gateway 101 — Arquitectura]] · [[19.25 API Gateway — Autenticación y tipos de endpoint]] · [[19.26 API Gateway — Stages]] · [[19.27 API Gateway — Códigos de error]] · [[19.28 API Gateway — Caching]]) · Cognito: [[19.34 Cognito — Conceptos y user pools]] · [[19.35 Cognito — Identity pools]] · [[19.36 Cognito — Arquitecturas (user pools, identity pools y ambos)]] · [[19.37 Demostración - Web Identity Federation]]

## Bloque 12 — NoSQL, caching y analítica

*El dato del lado serverless: DynamoDB como base, las cachés que la aceleran y Athena para consultar lo que quedó en S3. Se apoya en las bases relacionales (bloque 6) para el contraste, en los VPC endpoints (bloque 3), en Lambda (bloque 9) para los streams y en las sesiones off-host de [[horizontal-vs-vertical-scaling]] (bloque 4).*

1. [[DynamoDB]] — el hub: tablas, items, claves, 400 KB, cifrado, backups y PITR, global tables, TTL. *Primero: el vocabulario (PK, SK, item) que usan todas las páginas del bloque.*
2. [[dynamodb-capacity-and-partitions]] — RCU/WCU, on-demand vs provisioned, burst, particiones y hot partitions. *Antes de las operaciones: el costo de cada query o scan se mide en estas unidades.*
3. [[dynamodb-operations]] — query vs scan, consistencia, escrituras condicionales, batch y transacciones. *Usa las unidades del paso 2 (strong cuesta el doble).*
4. [[lsi-vs-gsi]] — índices secundarios. *Después de query/scan: los índices existen para que un query reemplace a un scan; y el "GSI que throttlea la tabla" supone el paso 2.*
5. [[dynamodb-streams]] — view types y triggers con Lambda. *Supone el [[event-source-mapping]] de [[lambda-invocation-models]] (bloque 9).*
6. [[caching-strategies]] — lazy loading, write-through, TTL, sesiones. *La teoría de caché antes de los productos.*
7. [[ElastiCache]] — caché en memoria administrada, sesiones off-host. *Aplica el paso 6; necesita VPC (bloque 3) y RDS/Aurora (bloque 6) como el backend que descarga.*
8. [[redis-vs-memcached]] — los dos motores. *Inmediatamente después de ElastiCache.*
9. [[dax-vs-elasticache]] — la caché propia de DynamoDB vs la genérica. *Recién acá: compara los pasos 1–7.*
10. [[Athena]] — SQL serverless sobre S3. *Cierra el bloque: analiza exports de DynamoDB y los logs de CloudTrail y VPC Flow Logs (bloques 3 y 7).*

> 📖 Lectura profunda: [[18.00 NoSQL Databases y DynamoDB — Índice|Módulo 18 completo (18.01–18.21, con la demo de triggers)]]

## Bloque 13 — Integración de aplicaciones: eventos, mensajería, orquestación y streaming

*Cómo se hablan los componentes sin conocerse: colas, topics, buses, state machines y streams. Va después de NoSQL porque Kinesis se apoya en los streams de DynamoDB, y necesita Lambda y sus event source mappings (bloque 9), API Gateway (bloque 11) para los patrones asíncronos y KMS (bloque 5) para el cifrado de colas y streams.*

1. [[event-driven-architecture]] — de monolito a tiers, colas y eventos; qué servicio resuelve qué. *Primero: es el mapa del bloque y el porqué de todo lo que sigue.*
2. [[SQS]] — colas, visibility timeout, long polling, DLQ, delay queues. *La pieza de desacople más simple; el resto del bloque se explica por contraste con ella.*
3. [[sqs-standard-vs-fifo]] — orden, duplicados y throughput. *Inmediatamente después de SQS.*
4. [[SNS]] — pub/sub, filter policies y fanout. *Después de SQS: push vs pull, y el fanout supone colas.*
5. [[EventBridge]] — buses, reglas, targets, Scheduler, Pipes. *Movido desde el bloque 7: es pub/sub con reglas de contenido, así que se lee después de SNS; sus permisos de targets reusan [[execution-role-vs-resource-policy]].*
6. [[StepFunctions]] — state machines, Standard vs Express, Retry/Catch, callbacks. *Después de los tres anteriores: orquesta lo que ellos coreografían, y su motivación son los límites de Lambda (bloque 9).*
7. [[Kinesis]] — Data Streams, Firehose y Data Analytics. *Supone [[dynamodb-streams]] (bloque 12) y los event source mappings de Lambda.*
8. [[kinesis-data-streams-vs-firehose]] — los tres productos de Kinesis. *Inmediatamente después del hub.*
9. [[sqs-vs-kinesis]] — cola vs stream, y la tabla de los cuatro servicios. *Cierra el bloque: compara todo lo anterior.*

> 📖 Lectura profunda: [[19.01 Event-Driven Architecture]] · [[19.10 CloudWatch Events y EventBridge]] · SNS y SQS ([[19.11 SNS — Arquitectura]] a [[19.19 SQS Dead-Letter Queues]]) · Step Functions ([[19.20 Step Functions — Limitaciones de Lambda y state machines]] a [[19.23 Step Functions — Ejemplo de arquitectura]], con la demo [[19.29 Demostración - Serverless app (Pet-Cuddle-O-Tron)]]) · Kinesis ([[19.30 Kinesis Data Streams]] a [[19.33 Kinesis Data Analytics]]) · [[19.38 Extra para el DVA]] · mapa del módulo: [[19.00 Application Services, Event-Driven y Serverless — Índice]]

## Bloque 14 — Infraestructura como código

*Declarar infraestructura en vez de clickearla. Va después de los bloques de servicios porque una template puede referenciar recursos de **todos** ellos (VPC, EC2, IAM, S3, bases, APIs, tablas…): recién ahora tiene sentido.*

1. [[wiki/services/CloudFormation]] — el hub: qué es una template vs una stack, lifecycle, y el mapa de las features (StackSets, DeletionPolicy, stack roles, change sets, custom resources). *Primero, porque fija el vocabulario (template/stack/recurso lógico vs físico) que usan las otras páginas.*
2. [[cloudformation-template]] — parameters, pseudo parameters, Mappings, Conditions, Outputs, DependsOn. *La maquinaria para escribir una template **portable**; se lee antes que las funciones porque explica el "para qué".*
3. [[cloudformation-intrinsic-functions]] — `!Ref`, `!GetAtt`, `!Sub`, `!GetAZs`/`!Select`, `!ImportValue`… *El "cómo" se calculan los valores en despliegue; se apoya en lo anterior.*
4. [[cfn-init-and-signals]] — cfn-init (desired state), cfn-signal/CreationPolicy, cfn-hup. *Después de EC2: contrasta el user data procedural ([[ec2-bootstrapping]], bloque 4) con la config declarativa de CFN.*
5. [[nested-stacks-vs-cross-stack-references]] — reutilizar la template vs reutilizar la stack. *La decisión de arquitectura multi-stack, que supone entender Outputs/Export (paso 2).*
6. [[SAM]] — IaC serverless: transform de CFN, `sam local`, `AutoPublishAlias` + `DeploymentPreference`. *Cierra el bloque: es CloudFormation (pasos 1–3) aplicado a Lambda y sus aliases (bloque 9).*

> 📖 Lectura profunda: [[12.00 CloudFormation — Índice|Módulo 12 completo (12.01–12.18)]] · [[01.10 CloudFormation — Basics]] · [[14.11 Extra para el DVA]] *(SAM)*

## Bloque 15 — CI/CD

*Del commit al deploy sin manos: el pilar de pipelines del dominio de Deployment. Va casi al final porque despliega todo lo anterior: CloudFormation (bloque 14), containers en ECS y ECR (bloque 8) y aliases de Lambda (bloque 9).*

1. [[ci-cd]] — branches, etapas code/build/test/deploy, qué herramienta cubre qué, destinos de deploy y la demo CatPipeline. *Primero: es el mapa del bloque.*
2. [[CodeCommit]] — repos Git, autenticación, proteger `main`. *La etapa code; reusa IAM (bloque 2).*
3. [[CodeBuild]] — build/test con `buildspec.yml`. *La etapa build; reusa ECR (bloque 8) y los secretos de Parameter Store / Secrets Manager.*
4. [[CodeDeploy]] — appspec, hooks, agent, deployment configurations, rollback. *La etapa deploy; apoya el traffic shifting de [[lambda-versions-and-aliases]] y el blue/green de [[ECS]].*
5. [[buildspec-vs-appspec]] — la comparación de examen. *Inmediatamente después de leer los dos servicios.*
6. [[CodePipeline]] — el orquestador: stages, artifacts, aprobaciones, V1 vs V2, cross-account. *Cierra el bloque: une los cuatro anteriores.*

> 📖 Lectura profunda: [[15.00 AWS Developer Tools CICD — Índice|Módulo 15 completo (15.01–15.07, con la serie CatPipeline)]]

## Bloque 16 — PaaS (Elastic Beanstalk)

*Subir el código y que AWS arme el resto. Va último porque Beanstalk orquesta piezas de casi todos los bloques: por detrás es CloudFormation (bloque 14), se despliega desde CodePipeline (bloque 15), su worker tier lee de una cola SQS (bloque 13), su plataforma multi-container es ECS (bloque 8), su HTTPS usa ACM (bloque 10) y su regla de oro sobre las bases supone RDS (bloque 6).*

1. [[ElasticBeanstalk]] — el hub: application, version, environment, tiers, worker tier, plataformas, RDS fuera del environment, roles, cloning. *Primero: los nombres engañan ("application" no es el código) y todo lo demás los usa.*
2. [[beanstalk-deployment-policies]] — All at once, Rolling, Rolling + batch, Immutable, Traffic splitting, Blue/green. *La decisión de examen del bloque. Se lee mejor con [[CodeDeploy]] fresco: mismo vocabulario (canary, rolling, blue/green) aplicado a flotas de EC2.*
3. [[elastic-beanstalk-customization]] — `.ebextensions`, `.platform`, precedencia y HTTPS. *Cierra la guía: es CloudFormation + [[cfn-init-and-signals|cfn-init]] (bloque 14) aplicado a un environment.*

> 📖 Lectura profunda: [[17.00 Elastic Beanstalk — Índice|Módulo 17 completo (17.01–17.20)]]

---

## Sugerencia de ruta

- **Si arrancás de cero**: bloques en orden, 1 → 16.
- **Si ya viste el curso** (este material sale de tus notas): usá los bloques como checklist de repaso y saltá directo a las páginas de comparación ([[s3-storage-classes]], [[s3-encryption]], [[alias-vs-cname]], [[security-groups-vs-nacls]], [[nat-gateway-vs-nat-instance]], [[gateway-vs-interface-endpoint]], [[ebs-volume-types]], [[instance-store-vs-ebs]], [[ec2-purchase-options]], [[horizontal-vs-vertical-scaling]], [[placement-groups]], [[parameter-store-vs-secrets-manager]], [[ecs-ec2-vs-fargate]], [[rds-automated-backups-vs-snapshots]], [[rds-vs-aurora]], [[rds-ha-options]], [[efs-vs-fsx]], [[nested-stacks-vs-cross-stack-references]], [[signed-urls-vs-signed-cookies]], [[cloudfront-functions-vs-lambda-edge]], [[execution-role-vs-resource-policy]], [[buildspec-vs-appspec]], [[rest-vs-http-vs-websocket-api]], [[lsi-vs-gsi]], [[dax-vs-elasticache]], [[redis-vs-memcached]], [[cognito-user-pools-vs-identity-pools]], [[sqs-standard-vs-fifo]], [[kinesis-data-streams-vs-firehose]], [[sqs-vs-kinesis]], [[beanstalk-deployment-policies]]) + las secciones "Gotchas" de cada página, que es donde vive el jugo de examen.
- **Última pasada antes del examen**: los tres cheat sheets, [[vpc-cheat-sheet]], [[ec2-cheat-sheet]] y [[databases-cheat-sheet]]. **No están en la secuencia** — no enseñan nada nuevo, condensan lo ya leído en tablas de "escenario → respuesta" y listas de números. Leerlos antes de estudiar el tema no sirve.
- **Práctica activa**: al terminar un bloque, pedí un **quiz** ("quiz bloque 2") para repasar en activo lo que acabás de leer.

## Mapas de dominio (transversales, no secuenciales)

Las páginas de dominio de DVA-C02 no forman parte de la secuencia de estudio: son **mapas** que cruzan estos bloques con el temario oficial del examen y marcan los huecos pendientes de ingest. Consultalas para saber *cuánto del examen* cubre lo que ya estudiaste:

- [[dva-development]] (32%) · [[dva-security]] (26%) · [[dva-deployment]] (24%) · [[dva-troubleshooting]] (18%)
