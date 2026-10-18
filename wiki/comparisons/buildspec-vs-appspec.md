---
title: buildspec.yml vs appspec
category: comparison
tags: [codebuild, codedeploy, buildspec, appspec, cicd]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.01 CI-CD using AWS Code.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.04 AWS CodeBuild.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.05 AWS CodeDeploy.md"]
updated: 2026-10-18
---

# Comparativa: `buildspec.yml` vs `appspec`

Los dos archivos de control del pipeline: uno le dice a [[CodeBuild]] **cómo construir**, el otro a [[CodeDeploy]] **cómo desplegar**. El examen los mezcla a propósito.

## Tabla comparativa

| | **`buildspec.yml`** | **`appspec.yml` / `appspec.json`** |
|---|---|---|
| Servicio | **CodeBuild** | **CodeDeploy** |
| Responde | ¿Cómo se construye y testea? | ¿Cómo se despliega en los destinos? |
| Nombre y ubicación | `buildspec.yml` en la **raíz del source** (o nombre/ruta declarados en el build project, o inline en el proyecto) | EC2/on-prem: **`appspec.yml`**, en **YAML**, en la **raíz de la revisión**. [[Lambda]]/ECS: YAML o JSON |
| Estructura | `version: 0.2` · `env` · **phases** (`install`, `pre_build`, `build`, `post_build`) · `artifacts` · `reports` · `cache` | `version: 0.0` · **files** · **permissions** · **resources** · **hooks** |
| Secciones por plataforma | — | `files` y `permissions`: **EC2/on-prem**. `resources`: **Lambda/ECS** |
| "Hooks" | Fases con `finally` y `on-failure` | Lifecycle events: scripts (EC2/on-prem) o funciones Lambda (Lambda/ECS) |
| Secretos | `env.parameter-store` / `env.secrets-manager` | — (los scripts los leen en runtime) |
| Error típico | *"buildspec.yml does not exist"* | Deploy trabado en un hook (timeout de script, agent caído) |

## Cuándo usar X vs Y

- Cambiar **cómo se compila**, qué tests corren, qué **artifacts** salen, pushear una imagen → **buildspec**.
- Cambiar **dónde se copian los archivos**, permisos, **qué versión de Lambda / task definition** se despliega, validaciones antes y después del tráfico → **appspec**.

```
commit ─► CodeBuild (buildspec: install → pre_build → build → post_build ─► artifact)
       ─► CodeDeploy (appspec: files/resources + hooks Stop→…→Validate)
```

## Trampa típica del examen

- Confundir las **fases del buildspec** (install, pre_build, build, post_build) con los **hooks del appspec** (ApplicationStop… ValidateService).
- *"`files` en el appspec de una Lambda"* → no: Lambda usa **`resources`** (nombre, alias, versión actual y destino).
- *"appspec en JSON para EC2"* → no: para EC2/on-premises es **`appspec.yml` en YAML**.
- *"Dónde se instalan las dependencias de la app"* → fase **`pre_build`** del buildspec (`install` es para las herramientas del entorno).
- *"Validar el deploy"* → hook **ValidateService** del appspec, no una fase del buildspec.

## Lectura profunda

[[15.04 AWS CodeBuild]] · [[15.05 AWS CodeDeploy]]
