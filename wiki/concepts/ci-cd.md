---
title: CI/CD en AWS
category: concept
tags: [cicd, pipeline, git, branches, codepipeline, codebuild, codedeploy, codecommit, deployment]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.01 CI-CD using AWS Code.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.06 Demostración - CatPipeline.md"]
updated: 2026-10-18
---

# CI/CD en AWS

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 15). No hay clippings de las Developer Tools en `raw/doc oficial/`.

## Definición

**CI/CD** (*continuous integration / continuous delivery-deployment*) es automatizar el camino del código desde el **commit** hasta el **deploy**, a través de un **pipeline** de etapas. Cada cambio se construye, se prueba y se despliega sin pasos manuales, salvo las **aprobaciones** que elijas.

### Por qué hace falta

- Un desarrollador solo puede trabajar con el código en su máquina. Un equipo necesita **control de versiones centralizado** (Git; GitHub como repositorio online): commit local → **push** → los demás hacen **pull**.
- **Branches**: `main` es **producción** y suele desplegarse automáticamente, así que commitear directo ahí es mala práctica. Se trabaja en **branches paralelas** (dev, features) y se integra con **merge**.
- Un **build server** toma el código, lo prueba, lo compila y deja **[[artifact|artifacts]]**.

![[Pasted image 20261018004814.png]]

## Cómo aplica en AWS

| Etapa | Qué hace | Servicio AWS | Equivalente "antes de AWS" |
|---|---|---|---|
| **Code** | Escribir, guardar y versionar | [[CodeCommit]] | GitHub / Bitbucket |
| **Build** | Juntar código + bibliotecas → salida | [[CodeBuild]] (archivo `buildspec.yml`) | Jenkins |
| **Test** | Probar contra expectativas (suele ir junto al build) | [[CodeBuild]] | Jenkins |
| **Deploy** | Llevar a los entornos | [[CodeDeploy]] (archivo `appspec`) | Jenkins, Ansible, Chef… |
| **Orquestación** | Encadenar todo ante cada commit | [[CodePipeline]] | — |

Las herramientas de terceros son **autogestionadas** (instalar, integrar, mantener) y se integran peor con AWS.

![[Pasted image 20261018010119.png]]

> **Un pipeline está atado a un repo y a UNA branch** (pipelines V1). Patrón típico: **dos pipelines**, uno para `dev` → entorno de pruebas y otro para `main` → producción. *(Los pipelines **V2** suman triggers con filtros por branch, tag o paths: ver [[CodePipeline]].)*

![[Pasted image 20261018010411.png]]

### Destinos de deploy de CodePipeline

| Destino | Qué se configura |
|---|---|
| **CodeDeploy** | Deployment group (EC2, on-premises, [[Lambda]], ECS) |
| **[[ElasticBeanstalk\|Elastic Beanstalk]] / OpsWorks** | Nombre de entorno / stack + layer |
| **CloudFormation** | Crear/actualizar stack o change set ([[wiki/services/CloudFormation]]) |
| **ECS / ECS (Blue/Green)** | Deploy directo (rolling) o blue/green vía CodeDeploy ([[ECS]]) |
| **Service Catalog / Alexa Skills Kit** | — |
| **S3** | Guardar la versión construida |

## Patrones comunes

**CatPipeline** (la demo avanzada del curso):

```
commit ─► CodeCommit ─► CodePipeline ─┬─► CodeBuild: docker build, tag :latest + :<commit hash>,
                                      │               push a ECR, escribe imagedefinitions.json (artifact en S3)
                                      └─► Deploy: action "Amazon ECS" → rolling update del service Fargate detrás de un ALB
```

![[Pasted image 20261018024758.png]]

| Stage de la demo | Qué se arma |
|---|---|
| 1 | Repo CodeCommit con acceso por **SSH key** de IAM user |
| 2 | Repo privado en [[ECR]] + build project (**privileged mode**, env vars, buildspec en la raíz) + inline policy de ECR en el service role |
| 3 | Pipeline source (detección por **eventos**) + build; buildspec que etiqueta por **commit hash** |
| 4 | ALB + cluster Fargate + task definition + service; stage de deploy **Amazon ECS** con `imagedefinitions.json` |

## Preguntas de examen frecuentes

- *"¿Qué servicio cubre cada etapa?"* → CodeCommit (code), CodeBuild (build + test), CodeDeploy (deploy), CodePipeline (orquestación).
- *"Un pipeline para dev y otro para prod"* → un pipeline **por branch** (V1).
- *"¿Dónde se guardan los artifacts entre stages?"* → en un **bucket S3** del pipeline.
- *"Trazabilidad: qué commit corre en producción"* → **etiquetar la imagen con el commit hash**.
- *"Desplegar infraestructura desde el pipeline"* → destino **CloudFormation** (stack o change set).

## Demos del curso

- CatPipeline: [Stage 0 – intro](https://learn.cantrill.io/courses/1101194/lectures/40856332) · [Stage 5 – cleanup](https://learn.cantrill.io/courses/1101194/lectures/40856339). El resto de los stages, en cada servicio; todos los pasos en [[15.06 Demostración - CatPipeline]].

> 📖 Lectura profunda: [[15.01 CI-CD using AWS Code]] · [[15.06 Demostración - CatPipeline]]

## Ver también

[[CodePipeline]] · [[CodeCommit]] · [[CodeBuild]] · [[CodeDeploy]] · [[buildspec-vs-appspec]] · [[dva-deployment]]
