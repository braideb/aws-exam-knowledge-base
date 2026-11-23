---
title: AWS CodeDeploy
category: service
tags: [codedeploy, appspec, deployment, blue-green, canary, rolling, hooks, rollback]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.05 AWS CodeDeploy.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.06 Demostración - CatPipeline.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.07 Extra para el DVA.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.03 Lambda Aliases.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.07 Deployment Policies — Overview.md"]
updated: 2026-10-26
---

# AWS CodeDeploy

> ⚠️ **Sin contraste con doc oficial:** sale del curso y de sus agregados DVA (módulo 15).

## ¿Qué es?

**Code deployment as a service**: despliega aplicaciones en **EC2, servidores on-premises, Lambda y ECS**. Es alternativa a Jenkins, Ansible, Chef o Puppet para los deploys.

> **Despliega código, no recursos.** No crea la flota de EC2: despliega la app **en una flota existente**. Crear infraestructura es tarea de [[wiki/services/CloudFormation]].

Puede desplegar más que código: apps precompiladas, configuraciones, ejecutables, paquetes, scripts, media.

## Casos de uso

- Deploy stage de [[CodePipeline]].
- Estrategias de deployment: in-place, [[blue-green-deployment|blue/green]], [[canary-deployment|canary]], linear, con **rollback automático**.
- Traffic shifting de aliases de [[Lambda]] y blue/green de [[ECS]].

## Características clave

### Componentes

| Componente | Qué es |
|---|---|
| **Application** | Contenedor lógico, ligado a una compute platform (EC2/On-premises, Lambda o ECS) |
| **Deployment group** | Los destinos: tags o ASG (EC2), service + load balancer (ECS), la función (Lambda) |
| **Deployment configuration** | Cómo se reparte: cuántas instancias a la vez o cómo se desplaza el tráfico |
| **Revision** | Lo que se despliega (código + appspec), en **S3 o GitHub** |

### Tipos de deployment por plataforma

| Plataforma | Tipo | Configurations |
|---|---|---|
| **EC2 / On-premises** | **In-place** (on-premises **solo** in-place) o **blue/green** (solo EC2) | AllAtOnce, HalfAtATime, OneAtATime, custom (mínimo de hosts sanos) |
| **Lambda** | Siempre **traffic shifting sobre un alias** | Canary (`LambdaCanary10Percent5Minutes`), Linear (`LambdaLinear10PercentEvery1Minute`), AllAtOnce |
| **ECS** | **Blue/green** con ALB/NLB y **dos target groups** | Canary (`ECSCanary10Percent5Minutes`), Linear, AllAtOnce |

- **Canary**: un porcentaje, espera, el resto de golpe.
- **Linear**: incrementos iguales cada X minutos.
- **AllAtOnce**: todo junto.

### El agent

- **EC2 y on-premises necesitan el CodeDeploy agent** corriendo, que es el que ejecuta los deploys. Muy preguntado.
- EC2: además un **[[instance-profile|instance profile]]** con lectura del bucket S3 de la revisión.
- On-premises: se registran con un IAM user o role.
- **Lambda y ECS no llevan agent.**

### appspec

Controla **cómo** se despliega; formato y secciones por plataforma → [[buildspec-vs-appspec]].

| Sección | Plataforma | Para qué |
|---|---|---|
| **files** | EC2/on-prem | Qué archivos copiar y a dónde |
| **permissions** | EC2/on-prem | Permisos especiales sobre esos archivos |
| **resources** | **Lambda/ECS** | Lambda: nombre, alias, versión actual y destino. ECS: task definition, contenedor y puerto |
| **hooks** | Todas | Scripts (EC2/on-prem) o **funciones Lambda** (Lambda/ECS) por evento del ciclo de vida |

> Para **EC2/on-premises**: `appspec.yml`, en **YAML**, en la **raíz de la revisión**. Para Lambda/ECS puede ser YAML o JSON.

### Lifecycle event hooks (EC2/on-premises)

| # | Hook | Qué se hace |
|---|---|---|
| 1 | **ApplicationStop** | Detener bien la app vieja |
| 2 | DownloadBundle | El agent copia la revisión a un temporal *(sin scripts)* |
| 3 | **BeforeInstall** | Descifrar archivos, backup de la versión actual |
| 4 | Install | El agent copia a destino lo definido en `files` *(sin scripts)* |
| 5 | **AfterInstall** | Configurar, cambiar permisos |
| 6 | **ApplicationStart** | Arrancar los servicios |
| 7 | **ValidateService** | **Verificar que el deploy quedó bien** (health check, smoke test) |

> Truco de orden: **Stop, Download, Before, Install, After, Start, Validate.**

- **Detrás de un load balancer** (in-place) se agregan alrededor `BeforeBlockTraffic` / `BlockTraffic` / `AfterBlockTraffic` y, al final, `BeforeAllowTraffic` / `AllowTraffic` / `AfterAllowTraffic`.
- Los hooks sin Before/After (**BlockTraffic, AllowTraffic, DownloadBundle, Install**) **no admiten scripts**.

| Plataforma | Hooks con tu lógica |
|---|---|
| **Lambda** | BeforeAllowTraffic, AfterAllowTraffic |
| **ECS** | BeforeInstall, AfterInstall, **AfterAllowTestTraffic**, BeforeAllowTraffic, AfterAllowTraffic |

En ECS blue/green, **AfterAllowTestTraffic** corre cuando el **test listener** ya apunta a green: el lugar para probar antes del tráfico real.

### Rollback y troubleshooting

- **Rollback automático** si el deploy falla o si salta una **alarma de CloudWatch**. Un rollback **no restaura**: es un **deployment nuevo** (ID nuevo) de la última revisión buena.
- **EC2 que no avanza:**
  - Revisar que el agent esté instalado y corriendo.
  - Revisar que el instance profile lea el bucket.
  - Logs del agent: `/var/log/aws/codedeploy-agent/`.
  - Logs de los scripts: `/opt/codedeploy-agent/deployment-root/`.
  - Cada script tiene timeout (máximo **3600 s**).

### CodeDeploy y el action provider "Amazon ECS"

En CatPipeline el stage se llama "CodeDeploy", pero usa el action provider **Amazon ECS**: un **rolling update** que espera `imagedefinitions.json`. El blue/green real es **Amazon ECS (Blue/Green)**, con CodeDeploy por debajo.

| Deploy action | Archivo que espera | Deployment |
|---|---|---|
| **Amazon ECS** | `imagedefinitions.json` (nombre de contenedor + imageUri) | Rolling update |
| **Amazon ECS (Blue/Green)**, vía CodeDeploy | `imageDetail.json` + `appspec.yaml` + `taskdef.json` | Blue/green con traffic shifting |

## Integración con otros servicios

- [[CodePipeline]] — deploy stage.
- [[Lambda]] — traffic shifting de aliases ([[lambda-versions-and-aliases]]); [[SAM]] lo configura con `DeploymentPreference`.
- [[ECS]] — blue/green con dos target groups.
- [[EC2]] / Auto Scaling — deployment groups por tags o ASG.
- [[CloudWatch]] — alarmas que disparan el rollback.
- [[ElasticBeanstalk]] — no usa CodeDeploy: tiene sus propias deployment policies (rolling, immutable, traffic splitting) → [[beanstalk-deployment-policies]].

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "El deploy a EC2 no avanza / las instancias no reciben la app" | Agent no instalado o caído, o el instance profile no lee el bucket S3 |
| "Lambda: 10% por 5 minutos y después el resto" | `LambdaCanary10Percent5Minutes` sobre un alias |
| "Rollback automático si suben los errores" | **Alarma de CloudWatch** en el deployment group |
| "Verificar que la app quedó bien" | **ValidateService** (EC2) / **AfterAllowTraffic** (Lambda/ECS) |
| "Blue/green en servidores on-premises" | **No**: on-premises solo **in-place** |
| "¿Qué sección del appspec usa Lambda?" | **resources** (+ hooks); files/permissions son de EC2/on-prem |
| "Blue/green de ECS desde el pipeline" | Action **Amazon ECS (Blue/Green)** con appspec.yaml, taskdef.json e imageDetail.json |
| "CodeDeploy para crear las instancias" | **No**: despliega código, no recursos |

## Demos del curso

- CatPipeline Stage 4 – deploy our container w/ CodeDeploy: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/40856337) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/40856338) — [[15.06 Demostración - CatPipeline|ALB, Fargate, task definition y deploy stage]]

> 📖 Lectura profunda: [[15.05 AWS CodeDeploy]]

## Ver también

[[ci-cd]] · [[buildspec-vs-appspec]] · [[CodePipeline]] · [[lambda-versions-and-aliases]] · [[ECS]] · [[canary-deployment]] · [[blue-green-deployment]] · [[rolling-deployment]]
