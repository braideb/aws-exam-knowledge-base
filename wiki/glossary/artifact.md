---
title: Artifact (build artifact)
category: glossary
tags: [cicd, codepipeline, codebuild, deployment]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.01 CI-CD using AWS Code.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.03 AWS CodePipeline.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.06 Demostración - CatPipeline.md"]
updated: 2026-10-18
---

# Artifact (build artifact)

> **En una línea:** cualquier archivo que una etapa del pipeline **produce** para que otra lo **consuma**: el código fuente, un binario, un zip, una imagen o un archivo de definición.

## Definición

En [[CodePipeline]], cada action tiene **input artifacts** y **output artifacts**, guardados en un **bucket S3 del pipeline** (cifrado con KMS). El flujo del código consiste en conectar el output de una action con el input de la siguiente. En [[CodeBuild]], la sección `artifacts` del buildspec decide qué archivos salen del build y adónde van.

## Dónde aparece

- [[ci-cd]] — el build server devuelve artifacts
- [[CodePipeline]] — artifact store en S3
- [[CodeBuild]] — `imagedefinitions.json` como artifact en CatPipeline

## Dato de examen

- Pipeline **cross-account** → los artifacts tienen que cifrarse con una **KMS customer managed key** (la AWS managed no se comparte).
- **Cross-region** → un artifact store por región.

## Ver también

[[golden-ami]]
