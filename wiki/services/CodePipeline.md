---
title: AWS CodePipeline
category: service
tags: [codepipeline, cicd, orquestacion, stages, actions, artifacts, eventbridge]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.01 CI-CD using AWS Code.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.03 AWS CodePipeline.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.06 Demostración - CatPipeline.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.07 Extra para el DVA.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.20 Extra para el DVA.md"]
updated: 2026-10-26
---

# AWS CodePipeline

> ⚠️ **Sin contraste con doc oficial:** sale del curso y de sus agregados DVA (módulo 15). El contexto general de CI/CD está en [[ci-cd]].

## ¿Qué es?

El **orquestador** de *continuous delivery*: controla el flujo del código desde el source hasta el deploy, pegando [[CodeCommit]], [[CodeBuild]], [[CodeDeploy]] y otros. Un pipeline tiene **stages** y cada stage tiene **actions**, **secuenciales o paralelas**. El paso entre stages es **automático** o con **manual approval**.

## Casos de uso

- Cada commit → build/test → deploy, sin pasos manuales.
- Un pipeline por branch (dev/prod), con aprobación humana antes de producción.
- Desplegar a CloudFormation, ECS, [[ElasticBeanstalk|Beanstalk]], CodeDeploy, S3…

## Características clave

### Artifacts y eventos

- Las actions **consumen** (*input artifacts*) y **generan** (*output artifacts*). Se guardan en un **bucket S3 del pipeline** (cifrado con KMS); el output de una action es el input de la siguiente.
- Todo cambio de estado de pipeline, stage o action va al **[[event-bus|event bus]] de [[EventBridge]]**: notificaciones, Lambdas. Las llamadas a la API, en [[CloudTrail]].

![[Pasted image 20261018014955.png]]

### Sources

- **Fuentes:** CodeCommit, S3, ECR, y **GitHub / GitLab / Bitbucket** vía **AWS CodeConnections** (antes CodeStar Connections).
- **Detección de cambios:** por **eventos** (EventBridge, la recomendada; en la consola vieja figura como "Amazon CloudWatch Events"). El **polling** es legacy.

### Pipelines V1 vs V2

| | V1 | V2 |
|---|---|---|
| Triggers | Un pipeline = **un repo y una branch** | Filtros por **branch, tag de Git o paths** (con CodeConnections) |
| Variables | — | A nivel de pipeline |
| Execution modes | **SUPERSEDED** (la nueva reemplaza a la anterior) | SUPERSEDED, **QUEUED** (se encolan), **PARALLEL** |

### Actions

**Tipos:** Source, Build, Test, Deploy, **Approval** e **Invoke** (Lambda o [[StepFunctions|Step Functions]]).

- **Lambda invocada por el pipeline**: tiene que llamar a **`PutJobSuccessResult`** o **`PutJobFailureResult`**; si no, la action espera hasta el timeout.
- **Manual approval**:
  - Puede publicar en un topic **[[SNS]]**, con URL de revisión y comentarios.
  - Quien aprueba necesita `codepipeline:PutApprovalResult`.
  - Vence a los **7 días**.

### Seguridad, cross-region y cross-account

- **Cross-region**: un **artifact store** (bucket) por región.
- **[[cross-account|Cross-account]]**: una **KMS customer managed key** para los artifacts (la AWS managed key **no se comparte** entre cuentas) + roles asumibles en la otra cuenta.

### Troubleshooting

- **No arranca** → la regla de EventBridge de la source.
- **Falla una action** → casi siempre el **service role** (del pipeline, de CodeBuild o de CodeDeploy) sin permisos.
- Una stage fallida **detiene** el pipeline; se pueden **reintentar solo las actions fallidas**.
- Quién cambió el pipeline → **CloudTrail**.

## Integración con otros servicios

- [[CodeCommit]] / GitHub (CodeConnections) / S3 / [[ECR]] — sources.
- [[CodeBuild]] — build y test.
- [[CodeDeploy]], [[ECS]], [[wiki/services/CloudFormation]], [[ElasticBeanstalk]], S3 — deploy. La action **AWS Elastic Beanstalk** crea la application version y despliega con la deployment policy del environment ([[beanstalk-deployment-policies]]).
- [[Lambda]] / Step Functions — invoke actions.
- [[EventBridge]] / SNS — eventos, notificaciones, aprobaciones.
- [[KMS]] — cifrado de artifacts (CMK para cross-account).

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Exigir aprobación humana antes de producción" | **Manual approval action** (+ SNS) |
| "Avisar en Slack/Teams cuando falla el pipeline" | Regla de **EventBridge** (o notification rule) → SNS o Amazon Q Developer en apps de chat |
| "Pipeline que despliega en otra cuenta" | **KMS CMK** para artifacts + roles cross-account |
| "La Lambda del pipeline queda colgada" | No llamó a `PutJobSuccessResult` / `PutJobFailureResult` |
| "Disparar solo con cambios en una carpeta o tag" | Pipeline **V2** con filtros de trigger |
| "Que no se pisen ejecuciones" | Execution mode **QUEUED** (V2) |
| "El pipeline no arranca tras el commit" | Regla de EventBridge de la source / detección por eventos |

## Demos del curso

- [CatPipeline Stage 3 – joining the dots](https://learn.cantrill.io/courses/1101194/lectures/40856336) — [[15.06 Demostración - CatPipeline|crear el pipeline y el buildspec con commit hash]]
- Serie completa (Stages 0–5) en [[ci-cd]] y [[demos]].

> 📖 Lectura profunda: [[15.03 AWS CodePipeline]] · [[15.06 Demostración - CatPipeline]]

## Ver también

[[ci-cd]] · [[CodeCommit]] · [[CodeBuild]] · [[CodeDeploy]] · [[buildspec-vs-appspec]] · [[artifact]] · [[dva-deployment]]
