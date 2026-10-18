---
title: AWS CodeBuild
category: service
tags: [codebuild, buildspec, cicd, docker, build, test]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.04 AWS CodeBuild.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.06 Demostración - CatPipeline.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.07 Extra para el DVA.md"]
updated: 2026-10-18
---

# AWS CodeBuild

> ⚠️ **Sin contraste con doc oficial:** sale del curso y de sus agregados DVA (módulo 15).

## ¿Qué es?

**Build as a service**: un entorno de build administrado donde **pagás solo los minutos de build**. Con un servidor Jenkins pagarías encendido todo el tiempo. Hace **build y test** dentro de **build environments** basados en **Docker**, personalizables con imágenes propias o con el **`buildspec.yml`**.

## Casos de uso

- Compilar, correr tests y empaquetar en la build stage de [[CodePipeline]].
- Construir imágenes Docker y pushearlas a [[ECR]] (privileged mode).

## Características clave

- **Sources:** GitHub, [[CodeCommit]], CodePipeline, S3.
- **Salidas:** artifacts a **S3**, logs a **CloudWatch Logs** (y/o S3), métricas a [[CloudWatch]], eventos a [[EventBridge]].
- **Integraciones:** KMS, IAM (service role), VPC, CloudTrail.
- **Runtimes:** Java, Ruby, Python, Node.js, .NET, Go, PHP…
- Los builds se lanzan desde la CLI, los SDKs o CodePipeline.

### `buildspec.yml`

> Nombre exacto **`buildspec.yml`**, en la **raíz del source**, salvo que el proyecto especifique otro nombre o ruta. Las dos cosas salen en el examen.

| Fase | Para qué |
|---|---|
| **install** | Instalar lo **base del entorno** (frameworks, herramientas). No las dependencias del código |
| **pre_build** | Login en servicios (ej. ECR), instalar **dependencias** de la app |
| **build** | Construir la aplicación (y testear) |
| **post_build** | Empaquetar, **pushear imágenes**, notificar |

**Otras secciones:**

- `env`: variables, `parameter-store`, `secrets-manager`.
- `artifacts`: qué archivos se guardan y dónde.
- `reports`: tests JUnit visibles en la consola.
- `cache`.

**Por fase** podés usar `finally` (corre aunque fallen los comandos previos) y `on-failure` (`ABORT` / `CONTINUE`).

```yaml
version: 0.2
env:
  variables:
    APP_ENV: "prod"
  parameter-store:
    DB_USER: "/myapp/db/user"
  secrets-manager:
    DB_PASS: "prod/myapp/db:password"
phases:
  install:
    runtime-versions:
      nodejs: 20
  pre_build:
    commands: [npm ci]
  build:
    commands: [npm test, npm run build]
  post_build:
    commands: ['echo "Build terminado"']
reports:
  unit-tests:
    files: ["reports/junit.xml"]
    file-format: JUNITXML
artifacts:
  base-directory: dist
  files: ["**/*"]
cache:
  paths: ["/root/.npm/**/*"]
```

### Detalles que se preguntan

- **Secretos**: nunca en texto plano en el buildspec (se ven en consola y logs). Usar `env.parameter-store` / `env.secrets-manager` y darle al **service role** `ssm:GetParameters`, `secretsmanager:GetSecretValue` y `kms:Decrypt`.
- **Recursos privados** (RDS, servicios internos): build project **dentro de la VPC** (subnets + SG). Para salir a internet, NAT Gateway.
- **Depurar sin la nube**: **CodeBuild local agent** (contenedor Docker que reproduce el entorno).
- **Cache**: S3 o local (Docker layer cache, source cache, custom cache).
- **Timeout** default **60 min**: lo primero a revisar si un build "se cuelga", junto con CloudWatch Logs.
- **Precedencia de variables**: lo que se pasa en `StartBuild` > el build project > el buildspec.
- **Variables integradas**: `CODEBUILD_RESOLVED_SOURCE_VERSION` (el commit), `CODEBUILD_BUILD_ID`, `CODEBUILD_BUILD_NUMBER`, `CODEBUILD_SOURCE_VERSION`.
- **Imágenes Docker**: activar **privileged mode**.

### La build stage de CatPipeline

El buildspec de la demo hace login en ECR (`aws ecr get-login-password | docker login`), arma el tag con los **7 primeros caracteres del commit** (`IMAGE_TAG=${COMMIT_HASH:=latest}`), construye, pushea `:latest` y `:<hash>`, y escribe **`imagedefinitions.json`** como artifact para el deploy en ECS. El service role necesitó una **inline policy** con `ecr:GetAuthorizationToken`, `ecr:PutImage`, `ecr:InitiateLayerUpload` y relacionadas.

## Integración con otros servicios

- [[CodePipeline]] — build/test stage.
- [[ECR]] — destino de imágenes Docker.
- [[SSMParameterStore]] / [[SecretsManager]] — secretos en `env`.
- [[CloudWatchLogs]] — logs del build.
- [[SAM]] — `sam build` dentro del build.

## Gotchas y trampas del examen

- *"Error: buildspec.yml does not exist"* → no está en la **raíz** (ej. lo subiste dentro de una carpeta), tiene otro nombre sin declararlo en el proyecto, o la indentación YAML está rota.
- *"Usar secretos durante el build"* → `env.parameter-store` / `env.secrets-manager` + permisos en el service role.
- *"El build necesita conectarse a una RDS privada"* → build project **en la VPC**.
- *"Depurar un build sin correrlo en AWS"* → **CodeBuild local agent**.
- *"El build no puede construir la imagen Docker"* → falta **privileged mode**.
- *"Push a ECR denegado"* → permisos de ECR en el **service role**.
- *"¿En qué fase se instalan las dependencias de la app vs las herramientas del entorno?"* → `pre_build` vs `install`.

## Demos del curso

- CatPipeline Stage 2 – build a Docker image w/ CodeBuild: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/40856334) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/40856335) — [[15.06 Demostración - CatPipeline|buildspecs y pasos]]

> 📖 Lectura profunda: [[15.04 AWS CodeBuild]] · [[15.06 Demostración - CatPipeline]]

## Ver también

[[ci-cd]] · [[buildspec-vs-appspec]] · [[CodePipeline]] · [[ECR]] · [[artifact]]
