---
title: Canary deployment
category: glossary
tags: [deployment, codedeploy, lambda, ecs, cicd, estrategias-de-deploy]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.05 AWS CodeDeploy.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.03 Lambda Aliases.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md"]
updated: 2026-10-18
---

# Canary deployment

> **En una línea:** mandar **un porcentaje chico** del tráfico a la versión nueva, esperar, y si nada se rompe mover **el resto de golpe**.

## Definición

Variante de traffic shifting que hace [[CodeDeploy]] en [[Lambda]] (`LambdaCanary10Percent5Minutes`) y en ECS (`ECSCanary10Percent5Minutes`). Su par es **linear**: incrementos iguales cada X minutos (`LambdaLinear10PercentEvery1Minute`). Combinado con **alarmas de CloudWatch**, si algo falla durante la espera hay **rollback automático**.

| Estrategia | Cómo mueve el tráfico |
|---|---|
| **Canary** | X% → espera → 100% |
| **Linear** | +X% cada N minutos |
| **All at once** | 100% de una |

## Dónde aparece

- [[CodeDeploy]] — deployment configurations
- [[lambda-versions-and-aliases]] — traffic shifting de aliases
- [[SAM]] — `DeploymentPreference: Canary10Percent5Minutes`
- [[route53-routing-policies]] — el equivalente a nivel DNS es **weighted routing**

## Dato de examen

- "10% durante 5 minutos y después el resto, con rollback automático" → **canary** con CodeDeploy + alarma.

## Ver también

[[blue-green-deployment]] · [[rolling-deployment]]
