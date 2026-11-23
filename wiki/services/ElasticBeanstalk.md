---
title: AWS Elastic Beanstalk
category: service
tags: [elastic-beanstalk, paas, deployment, worker-tier, rds, docker, eb-cli, dva-deployment]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/17 Elastic Beanstalk/17.01 Elastic Beanstalk — Arquitectura.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.02 Plataformas.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.03 Conceptos y términos.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.04 Blue-green con CNAME swap.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.05 Consideraciones extra, roles IAM y secretos.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.06 Presets de configuración y EB CLI.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.15 Lifecycle and RDS.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.18 Environment Cloning.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.19 EB and Docker.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.20 Extra para el DVA.md"]
updated: 2026-10-26
---

# AWS Elastic Beanstalk

> **Hub.** El mapa del servicio. Los clusters densos tienen página propia:
> - [[beanstalk-deployment-policies]]: All at once, Rolling, Rolling + batch, Immutable, Traffic splitting, Blue/green, y configuration updates.
> - [[elastic-beanstalk-customization]]: `.ebextensions`, `.platform`, Procfile, precedencia de opciones y HTTPS.

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 17) y de sus **agregados DVA**. Varias cosas que muestra el curso **ya se retiraron** (multi-container sobre AL1, preconfigured Docker, custom platforms con Packer, plataformas sobre AL2); las notas lo marcan y acá se respeta. También son recientes: secretos como environment variables (mar. 2025), el instance profile que ya no se crea solo y el Cluster Mode sobre EKS (sep. 2026).

## ¿Qué es?

Un producto [[paas|PaaS]] **centrado en el desarrollador**: vos aportás el **código** y EB construye y administra el entorno alrededor (EC2, Auto Scaling, load balancer, [[SQS]]…). Por detrás crea y gestiona todo con **[[wiki/services/CloudFormation|CloudFormation]]**, usando servicios normales de AWS que podés personalizar tanto como quieras.

> **EB vs CloudFormation:** CloudFormation = control total, pero diseñás y escribís la infraestructura. EB = subir el código y **no pensar en la infraestructura**.

> **No es gratis en esfuerzo:** la aplicación tiene que **adaptarse** a la plataforma. No es para un usuario final no técnico: es para **equipos de desarrollo chicos** sin equipo de infraestructura.

## Casos de uso

- Un desarrollador o equipo chico que quiere la app web corriendo **lo más fácil posible**, con load balancing, auto scaling y health monitoring incluidos.
- Procesamiento en segundo plano desacoplado del web (**worker tier** con SQS) y tareas tipo cron.
- Desplegar desde [[CodePipeline]] con deployment policies sin downtime.

## Características clave

### Conceptos (los nombres engañan)

| Término | Qué es |
|---|---|
| **Application** | Un **contenedor/carpeta** de todo lo de una app (versiones, environments, config). **No es el código** |
| **Application version** | Una versión **etiquetada** del código, guardada en [[S3]] como **source bundle** (ZIP o WAR). "Source bundle" en el examen → Beanstalk |
| **Environment** | Un subcontenedor con **infraestructura** que corre **una versión** a la vez (PROD, TEST…). Tiene su **CNAME** propio |
| **Environment tier** | **Web server** (ELB, escala por requests) o **Worker** (lee de SQS, escala por mensajes en cola). Cada tier tiene su ASG |

![[Pasted image 20261021175054.png]]

### Worker tier

- Un **SQS daemon** en cada instancia lee la cola y hace **HTTP POST a localhost** (path configurable, default `/`). **200 OK → borra el mensaje**; error o timeout → vuelve a la cola y se reintenta.
- Cola autogenerada **SQS standard** (no FIFO), con [[dead-letter-queue|DLQ]] habilitada por defecto (*Max retries* antes de mandarla a la DLQ).
- **[[visibility-timeout|Visibility timeout]] > duración máxima de la tarea**, o el mensaje se procesa dos veces.
- **`cron.yaml`** en la raíz del bundle → tareas periódicas.
- El instance profile necesita **`AWSElasticBeanstalkWorkerTier`**.

> **Cuándo es la respuesta:** tareas largas que no deben bloquear la respuesta HTTP (imágenes, video, emails, reportes), desacoplar del web tier, o cron.

### Plataformas

- **Built-in**: Go, Java SE, Tomcat, .NET (Linux y Windows), Node.js, PHP, Python, Ruby.
- **Docker** para cualquier otra cosa: **single container** (una instancia EC2 con Docker, **sin ECS**; `Dockerfile`, `Dockerrun.aws.json` v1 o `docker-compose.yml`) y **multi-container**, que usa **[[ECS]]** y `Dockerrun.aws.json` **v2** (imágenes en un registry como [[ECR]]).

| `Dockerrun.aws.json` | Plataforma actual | Uso |
|---|---|---|
| **v1** | Docker (AL2023) | Un contenedor: imagen o Dockerfile |
| **v2** | **ECS running on AL2023** | Varios contenedores coordinados por ECS (el viejo "Multicontainer Docker") |
| **v3** | Docker con Compose | Junto a un `docker-compose.yml` |

> ⚠️ **Outdated en el curso:** multi-container sobre AL1 y preconfigured Docker se retiraron en jul. 2022; las **custom platforms con Packer ya no existen** (alternativa: Docker o custom AMI); las plataformas AL2 se retiraron en 2026 (base vigente: **AL2023**). Una platform branch pasa por **supported → deprecated → retired**.

### Blue/green con CNAME swap

Dos environments (azul en vivo, verde con la versión nueva) → probás el verde → **Swap environment URLs** (`eb swap`) intercambia los CNAMEs. Rollback = otro swap. Es **la** opción cuando el cambio no puede convivir con lo anterior: **platform branch o versión major, tipo de load balancer**. Detalle y comparación con las policies en [[beanstalk-deployment-policies]]; concepto general en [[blue-green-deployment]].

### Bases de datos: siempre fuera del environment

| Opción | Consecuencia |
|---|---|
| **RDS dentro del environment** | Atada al ciclo de vida: **borrar el environment borra la base**; cada environment con su base. Solo dev/test. Da `RDS_HOSTNAME`, `RDS_PORT`, `RDS_DB_NAME`, `RDS_USERNAME`, `RDS_PASSWORD` automáticas |
| **RDS fuera de EB** | Creás esas properties a mano, pero los datos sobreviven a cualquier cambio o blue/green → **producción** |

**Desacoplar una RDS existente** (se pregunta): snapshot → **delete protection** → environment nuevo con la misma versión, conectado a la base → swap → terminar el viejo (la base rechaza el borrado) → en [[wiki/services/CloudFormation|CloudFormation]], el stack queda en **`DELETE_FAILED`**: borrarlo **reteniendo** la instancia RDS. Hoy también existe `HasCoupledDatabase: false`. Ver [[RDS]].

![[Pasted image 20261022014018.png]]

### Roles de IAM

| Rol | Lo asume | Para qué |
|---|---|---|
| **Service role** (`aws-elasticbeanstalk-service-role`) | El servicio EB | Enhanced health, managed updates |
| **Instance profile** (`aws-elasticbeanstalk-ec2-role`) | Las instancias EC2 | **Tu código** llama a S3, [[DynamoDB]], SQS… |

> **Regla:** "la app no puede escribir en S3" → permisos al **[[instance-profile]]**, nunca access keys en el código. Ojo: EB **ya no crea solo** ese instance profile.

### Configuración, secretos y cloning

- **Environment properties**: consola, `eb setenv` o namespace `aws:elasticbeanstalk:application:environment`; **4.096 bytes** en total.
- **Secretos** → [[SecretsManager]] (con rotación) o [[SSMParameterStore]] SecureString, leídos con el instance profile; **nunca en el código ni en `.ebextensions`**. Desde mar. 2025 una variable puede tomar el valor directo de ellos (se lee al arrancar la instancia).
- **Presets** al crear: Single instance (free tier o spot) para dev, **High availability** (ELB + ASG multi-AZ) para producción, HA con spot + on-demand para bajar costos.
- **Cloning** (`eb clone`): copia config y recursos; **no copia los datos de RDS**, solo admite **otra versión de la misma platform branch** y **no incluye cambios no administrados** (hechos fuera de EB). Clone = copiar un environment entero; **saved configuration** (`eb config save` + `eb create --cfg`) = reutilizar solo la config.
- **Application version lifecycle policy**: cuota de **1.000 versiones por región**; si se llena → *"Too many application versions"*. Policy por cantidad (`MaxCountRule`) o antigüedad (`MaxAgeRule`); nunca borra versiones en uso.

### EB CLI

`eb init` · `eb create` (`--single`, `--tier worker`, `--cfg`) · `eb deploy` · `eb status` / `eb health` · `eb logs` · `eb config` · `eb setenv` · **`eb swap`** · `eb clone` · `eb scale` · `eb terminate` · `eb abort`.

### Logs, monitoreo y X-Ray

- **Tail logs** (100 líneas) y **bundle logs**: se suben a S3 y se borran a los **15 minutos**. Para conservarlos: rotación a S3 o **streaming a [[CloudWatchLogs]]**.
- **[[XRay]]**: `XRayEnabled: true` levanta el daemon (UDP 2000), pero igual hay que **instrumentar el código** y darle permisos al instance profile.
- **Enhanced health**: un agente reporta métricas del SO y del proxy (Ok, Warning, Degraded, Severe…). Requisito de immutable, traffic splitting y managed updates.

## Integración con otros servicios

- [[wiki/services/CloudFormation]] — un stack por environment; se personaliza con [[elastic-beanstalk-customization|.ebextensions]].
- [[CodePipeline]] — deploy action **"AWS Elastic Beanstalk"**: crea la application version y despliega con la policy del environment. Patrón: Source → [[CodeBuild]] → Beanstalk.
- [[RDS]] — siempre fuera del environment en producción.
- [[ECS]] / [[ECR]] — plataforma multi-container.
- [[ACM]] — HTTPS en el load balancer.
- [[S3]] — source bundles y logs.
- SQS — worker tier.

### EB vs otros servicios

| Servicio | Cuándo es la respuesta |
|---|---|
| **Elastic Beanstalk** | Subir el código y que AWS gestione capacidad, LB, auto scaling y health, con acceso a los recursos (PaaS) |
| **CloudFormation** | IaC para cualquier recurso, control total |
| **ECS** (EC2 o Fargate) | Contenedores y microservicios con control fino |
| **App Runner** | Contenedor o código web con la mínima configuración (dato 2026: no acepta clientes nuevos; AWS recomienda ECS Express Mode) |
| **Lambda + [[APIGateway\|API Gateway]] / SAM** | Serverless orientado a eventos, hasta 15 min |

> **Novedad fuera del DVA-C02:** desde sep. 2026 hay **Standard Mode** (EC2/ASG/ELB, el de siempre) y **Cluster Mode** (varias apps sobre un EKS administrado por EB). Immutable y traffic splitting solo existen en Standard Mode.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Usuario final no técnico necesita hostear algo" | **No es Beanstalk** |
| "La base tiene que sobrevivir al borrado del environment o a un blue/green" | **RDS fuera de EB** |
| "Tareas largas en segundo plano" / "tarea cada hora" | **Worker tier** / `cron.yaml` |
| "Mensajes procesados dos veces" | **Visibility timeout** mayor que la duración de la tarea |
| "Mensajes que fallan siempre" | **Dead-letter queue** |
| "Error Too many application versions" | **Lifecycle policy** de versiones |
| "La app no tiene permisos para S3" | Policy en el **instance profile** |
| "Varios contenedores coordinados por ECS" | Plataforma ECS + **`Dockerrun.aws.json` v2** |
| "Cambiar de platform branch o de tipo de load balancer" | **Environment nuevo + CNAME swap** |
| "Copiar el environment de prod para test" | **`eb clone`** (sin los datos de RDS) |

Deployment policies y personalización: [[beanstalk-deployment-policies]] · [[elastic-beanstalk-customization]].

## Demos del curso

- [Elastic Beanstalk application & environment](https://learn.cantrill.io/courses/1101194/lectures/30237855)
- [Add additional environment and config options](https://learn.cantrill.io/courses/1101194/lectures/30237857)
- [Deployment](https://learn.cantrill.io/courses/1101194/lectures/30237859) → [[beanstalk-deployment-policies]]
- [Cloning environment](https://learn.cantrill.io/courses/1101194/lectures/30379868)
- [Deployment en Docker](https://learn.cantrill.io/courses/1101194/lectures/30380194)

> 📖 Lectura profunda: [[17.00 Elastic Beanstalk — Índice|Módulo 17 completo (17.01–17.20)]]

## Ver también

[[beanstalk-deployment-policies]] · [[elastic-beanstalk-customization]] · [[paas]] · [[blue-green-deployment]] · [[CodeDeploy]] · [[dva-deployment]]
