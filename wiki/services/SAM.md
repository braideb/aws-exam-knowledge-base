---
title: AWS SAM (Serverless Application Model)
category: service
tags: [sam, serverless, iac, cloudformation, lambda, deployment]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.08 Lambda Container Images.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.03 Lambda Aliases.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.06 Stages and Deployments.md"]
updated: 2026-10-26
---

# AWS SAM (Serverless Application Model)

> ⚠️ **Material DVA agregado a las notas**, no transcripción de la clase. No hay clippings de SAM: verificar los nombres de recursos y comandos con doc oficial.

## ¿Qué es?

Una **extensión de [[wiki/services/CloudFormation|CloudFormation]]** para aplicaciones [[serverless]]. La template declara `Transform: AWS::Serverless-2016-10-31` y usa recursos simplificados. Al desplegar, SAM los **expande a CloudFormation estándar**: una función SAM se convierte en la función, su role, sus permisos, la API, etc.

## Casos de uso

- Definir Lambda + [[APIGateway|API Gateway]] + [[DynamoDB]] en pocas líneas.
- **Probar localmente** con Docker antes de desplegar.
- Despliegues **graduales** de Lambda (canary/linear) sin escribir la integración con CodeDeploy a mano.

## Características clave

| Recurso SAM | Equivale a |
|---|---|
| `AWS::Serverless::Function` | Lambda + role + event sources |
| `AWS::Serverless::Api` | API Gateway |
| `AWS::Serverless::SimpleTable` | Tabla DynamoDB simple |

| Comando | Para qué |
|---|---|
| `sam init` | Proyecto nuevo |
| `sam build` | Construir |
| `sam deploy --guided` | Desplegar (asistente la primera vez) |
| `sam local invoke` / `sam local start-api` | Probar local con Docker |
| `sam sync` | Ciclo de desarrollo rápido |

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Resources:
  BestAnimalFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: app.lambda_handler
      Runtime: python3.12
      MemorySize: 256
      Timeout: 10
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes
      Environment:
        Variables:
          ENV: PROD
      Events:
        Api:
          Type: Api
          Properties:
            Path: /bestanimal
            Method: get
```

- **`AutoPublishAlias`**: publica una versión nueva en cada deploy y **mueve el alias** ([[lambda-versions-and-aliases]]).
- **`DeploymentPreference`**: ese movimiento lo hace **[[CodeDeploy]] de forma gradual** ([[canary-deployment|canary]] o linear), con hooks y rollback por alarma.

## Integración con otros servicios

- [[wiki/services/CloudFormation]] — SAM es un transform de CFN; las stacks y change sets son de CFN.
- [[Lambda]] — el recurso central; `sam local invoke` sirve también para container images.
- [[CodeDeploy]] — traffic shifting de aliases.
- [[CodePipeline]] / [[CodeBuild]] — `sam build` / `sam deploy` dentro del pipeline.
- [[APIGateway]] — `AWS::Serverless::Api` / `HttpApi` y `sam local start-api`; el traffic shifting de SAM es de la **función**, distinto del canary de un stage ([[api-gateway-stages-and-deployments]]).
- [[DynamoDB]] — `AWS::Serverless::SimpleTable` y eventos de tipo `DynamoDB` (stream → función).

## Gotchas y trampas del examen

- *"Qué línea convierte una template en SAM"* → `Transform: AWS::Serverless-2016-10-31`.
- *"Probar la Lambda y la API localmente"* → `sam local invoke` / `sam local start-api`.
- *"Desplegar al 10% y después al resto con rollback automático"* → `AutoPublishAlias` + `DeploymentPreference` (CodeDeploy por debajo).
- SAM **no** es multi-cloud ni reemplaza a CFN: termina siendo una stack de CloudFormation.

> 📖 Lectura profunda: [[14.11 Extra para el DVA]]

## Ver también

[[wiki/services/CloudFormation]] · [[Lambda]] · [[CodeDeploy]] · [[dva-deployment]]
