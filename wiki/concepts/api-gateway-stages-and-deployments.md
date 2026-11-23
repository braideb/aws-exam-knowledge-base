---
title: API Gateway — Stages, deployments y stage variables
category: concept
tags: [api-gateway, stages, deployments, canary, stage-variables, lambda-aliases, rollback]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.06 Stages and Deployments.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.07 Stage variables.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.17 Extra para el DVA.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.26 API Gateway — Stages.md"]
updated: 2026-11-16
---

# API Gateway — Stages, deployments y stage variables

## Definición

- **Deployment**: una **foto inmutable** de la configuración de la API en un momento dado.
- **Stage**: una **referencia con nombre a un deployment** (`dev`, `prod`, `v1`), con **su propia configuración** (caching, throttling, logs, X-Ray, stage variables, client certificate, WAF, canary) y su propia invoke URL.

Editar la API en [[APIGateway]] es como editar `$LATEST` en Lambda: **no está en vivo** hasta que la desplegás en un stage. Pero los stages, a diferencia de las versiones de Lambda, **no son inmutables**: lo que cambia es **a qué deployment apuntan** y su configuración. Por eso el **rollback** = volver a apuntar el stage a un deployment anterior (*deployment history*).

## Cómo aplica en AWS

### Stages como versiones de la API

```text
https://api.catagram.io/v1/timeline → stage v1 (prod, branch main)     → Lambda versión 1
https://api.catagram.io/v2/timeline → stage v2 (beta, breaking changes) → Lambda versión 2 / otra función
```

Nombrar stages por versión (`v1`, `v2`) sirve para **breaking changes**: cada versión de la app habla con la versión de la API que entiende. Las HTTP APIs suman un stage **`$default` con auto-deploy**.

![[Pasted image 20261019225220.png]]

### Stage variables + aliases de Lambda

Una variable por stage (`ENV = PROD | BETA | DEV`) y **una sola configuración de integración** que la usa:

```text
arn:aws:lambda:us-east-1:123456789012:function:timeline:${stageVariables.ENV}
```

- **Las integraciones quedan fijas**; los cambios se hacen **moviendo los aliases** de Lambda ([[lambda-versions-and-aliases]]) desde el CI/CD.
- Típico: `DEV` → `$LATEST` (mutable, solo para desarrollo); `BETA` y `PROD` → **versiones publicadas**.
- Un **weighted alias** permite A/B dentro de un stage (si los cambios no son breaking).
- Las stage variables también se usan en **mapping templates** (`$stageVariables.nombre`), en el **ID de un VPC Link** y en el **nombre de función de un Lambda authorizer**.

![[Pasted image 20261019230303.png]]

> ⚠️ **El detalle que se pregunta:** con una stage variable en el ARN, la consola **no puede agregar el permiso** de invocación (no sabe a qué alias va a apuntar). Hay que darlo **por cada alias**; si falta → *"Invalid permissions on Lambda function"*.

```bash
aws lambda add-permission \
  --function-name "arn:aws:lambda:us-east-1:123456789012:function:timeline:PROD" \
  --statement-id apigw-prod \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:123456789012:abc123/*/GET/timeline"
```

### Canary deployments (solo REST)

Un stage puede tener un **canary**: un segundo deployment que recibe un % del tráfico (`percentTraffic`), con stage variables propias si hace falta. Métricas y logs separados. Si va bien → **Promote** (el canary pasa a ser el deployment del stage); promover **no borra** la config del canary.

## Patrones comunes

| Querés… | Usá… |
|---|---|
| dev / test / prod con la misma definición apuntando a distintos aliases | **Stage variables** + `add-permission` por alias |
| Probar una nueva versión **de la API** (rutas, mapping templates) con el 10% del tráfico | **[[canary-deployment\|Canary]] del stage** + Promote |
| Desplegar gradualmente **una función** con rollback automático por alarmas | **CodeDeploy + alias** (`Canary10Percent5Minutes`, `Linear10PercentEvery1Minute`), p. ej. con [[SAM]] `AutoPublishAlias` + `DeploymentPreference` |
| A/B entre dos versiones de la función en el mismo stage | **Weighted alias** de Lambda |
| Volver a la versión anterior de la API | Apuntar el stage a un **deployment anterior** |

## Preguntas de examen frecuentes

- **"Los cambios no se ven"** → no se desplegó en el stage.
- **"Canary de API Gateway vs weighted alias"**: el canary reparte entre **dos versiones de la API**; el weighted alias entre **dos versiones de la función**.
- **"Integración con stage variable devuelve error de permisos"** → falta `lambda add-permission` sobre ese alias.
- **"Throttling o caché distintos en dev y prod"** → son **settings del stage**.

> 📖 Lectura profunda: [[16.06 Stages and Deployments]] · [[16.07 Stage variables]] · [[14.03 Lambda Aliases]] · [[19.26 API Gateway — Stages]]
