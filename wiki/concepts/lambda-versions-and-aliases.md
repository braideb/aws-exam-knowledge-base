---
title: Lambda — Versions y Aliases
category: concept
tags: [lambda, versions, aliases, deployment, canary, traffic-shifting, codedeploy, arn]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.02 Lambda Versions.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.03 Lambda Aliases.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.04 Environment Variables.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.05 AWS CodeDeploy.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.07 Stage variables.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.08 Lambda — Versiones.md"]
updated: 2026-11-16
---

# Lambda — Versions y Aliases

> ⚠️ **Sin contraste con doc oficial:** sale del curso (14.02, 14.03) y de sus agregados DVA. No hay clippings de Lambda.

## Definición

- **`$LATEST`**: la función **editable**, la que venís cambiando y desplegando.
- **Versión**: una foto **inmutable** de la función al **publicarla** (`publish`), numerada 1, 2, 3… Incluye código y dependencias, runtime, ajustes y **variables de entorno**, y tiene un ARN propio.
- **Alias**: un **puntero con nombre** (`PROD`, `BETA`) a una versión, **actualizable**. Puede repartir tráfico entre **dos** versiones.

> **Versión = inmutable y fija. Alias = puntero que se mueve.** Los servicios apuntan al alias; el deploy mueve el alias.

## Cómo aplica en AWS

### ARNs

| ARN | Ejemplo | Apunta a |
|---|---|---|
| **Unqualified** | `arn:aws:lambda:us-east-1:048475719107:function:bestanimal` | La función → **`$LATEST`** (cambia). Se usa también para dar permisos a toda la función |
| **Qualified (versión)** | `…:function:bestanimal:1` | Versión 1, **fija** |
| **Qualified (alias)** | `…:function:bestanimal:PROD` | Lo que el alias indique hoy |

![[Pasted image 20261018142136.png]]

### Detalles de versiones

- Los números **no se reutilizan**: si borrás la 3, la próxima es la 4.
- Publicar **sin cambios** devuelve la versión existente.
- Un trigger con el **unqualified ARN** siempre invoca `$LATEST`.
- Métricas y logs distinguen la versión ejecutada (**Executed Version**, nombre del log stream).

```bash
aws lambda publish-version --function-name bestanimal --description "v2: incluye perros"
```

### Aliases y alias routing

- Casos: entornos (prod/dev), [[blue-green-deployment|blue/green]], **pruebas A/B**. [[APIGateway|API Gateway]] apunta a `PROD` y nunca cambia: el CI/CD mueve el alias (*PROD ⇒ v2*).
- **Weighted alias**: ej. `ABALIAS` = 90% v1 / 10% v2.

| Regla | Detalle |
|---|---|
| Alias simple | **Puede** apuntar a `$LATEST` |
| Alias con weighted routing | Las dos versiones **publicadas** (sin `$LATEST`), **mismo execution role**, **misma DLQ** (o ninguna) |
| Máximo de versiones en el routing | **2** |
| Alias → alias | **No** |
| Resource policies y provisioned concurrency | Se configuran **por alias** y sobreviven al mover el alias |

```bash
aws lambda create-alias --function-name bestanimal --name PROD --function-version 1
aws lambda update-alias --function-name bestanimal --name PROD \
  --function-version 1 \
  --routing-config '{"AdditionalVersionWeights": {"2": 0.1}}'
```

![[Pasted image 20261018150709.png]]

### Traffic shifting automatizado

En la práctica el movimiento del alias lo hace **[[CodeDeploy]]**:

- Configuraciones **[[canary-deployment|canary]]** (`LambdaCanary10Percent5Minutes`), **linear** (`LambdaLinear10PercentEvery1Minute`) o **AllAtOnce**.
- Validaciones en los hooks **BeforeAllowTraffic** y **AfterAllowTraffic** (en SAM se declaran como `PreTraffic` y `PostTraffic`).
- **Rollback automático** si salta una alarma de CloudWatch.
- [[SAM]] lo configura con **`AutoPublishAlias`** + **`DeploymentPreference`**.

## Patrones comunes

```
API Gateway ──► alias PROD ──► v1          (deploy = mover el alias, la API no se toca)
                    └─(10%)──► v2          (canary con CodeDeploy; rollback por alarma)
```

## Preguntas de examen frecuentes

- *"Apuntar a código que no cambie"* → **qualified ARN** (versión) o, mejor, un alias.
- *"Cambiar la versión en producción sin reconfigurar API Gateway"* → **alias**.
- *"Mandar el 10% del tráfico a la versión nueva"* → **weighted alias** (o CodeDeploy canary).
- *"10% por 5 minutos y después el resto, con rollback automático"* → **CodeDeploy** con `LambdaCanary10Percent5Minutes` + alarma, o **SAM DeploymentPreference**.
- *"Weighted alias con `$LATEST`"* → no se puede.
- *"Cambié una variable de entorno y la versión 3 no la ve"* → las variables quedan **congeladas** en la versión publicada.
- *"Lambda@Edge"* → se asocia a una **versión publicada**, no a `$LATEST` ni a un alias ([[cloudfront-functions-vs-lambda-edge]]).
- *"dev, test y prod de API Gateway apuntando a distintos aliases con una sola configuración"* → **stage variables** en el ARN de la integración + `add-permission` por alias ([[api-gateway-stages-and-deployments]]).
- *"Canary de API Gateway vs weighted alias"* → el canary reparte entre dos **versiones de la API**; el weighted alias, entre dos **versiones de la función**.

## Demos del curso

- [Aliases y versiones en Lambda](https://learn.cantrill.io/courses/1101194/lectures/30200149)

> 📖 Lectura profunda: [[14.02 Lambda Versions]] · [[14.03 Lambda Aliases]] · [[19.08 Lambda — Versiones]]

## Ver también

[[Lambda]] · [[CodeDeploy]] · [[SAM]] · [[api-gateway-stages-and-deployments]] · [[canary-deployment]] · [[blue-green-deployment]] · [[arn]]
