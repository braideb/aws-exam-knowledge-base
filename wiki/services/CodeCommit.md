---
title: AWS CodeCommit
category: service
tags: [codecommit, git, repositorio, cicd, iam]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/15 AWS Developer Tools CICD/15.02 AWS CodeCommit.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.06 Demostración - CatPipeline.md", "raw/notas curso mejorado/15 AWS Developer Tools CICD/15.07 Extra para el DVA.md"]
updated: 2026-10-18
---

# AWS CodeCommit

> ⚠️ **Sin contraste con doc oficial.** Estado del servicio, según las notas: en **julio de 2024** AWS dejó de aceptar clientes nuevos y a **fines de 2025** anunció su vuelta a disponibilidad general. Para el DVA-C02 **sigue siendo evaluable**.

## ¿Qué es?

Repositorios **Git administrados dentro de AWS**: iguales a GitHub/GitLab, pero integrados con IAM, KMS y el resto de las herramientas Code. Es la etapa *code* del pipeline ([[ci-cd]]). Crear un repo: nombre y descripción. Clonar: `git clone <url>`.

## Casos de uso

- Source stage de [[CodePipeline]] y source de [[CodeBuild]].
- Repos privados con control de acceso por IAM y cifrado automático.

## Características clave

### Autenticación

| Método | Para quién |
|---|---|
| **HTTPS Git credentials** (usuario/contraseña generados en IAM) | Solo **IAM users** |
| **SSH keys** (subidas en IAM → Security credentials) | Solo **IAM users** |
| **git-remote-codecommit** (HTTPS GRC) | Usa credenciales de AWS → funciona con [[temporary-credentials\|credenciales temporales]] (roles, [[federation\|federación]], IAM Identity Center). La opción si no hay IAM users |

Setup SSH de la demo: `ssh-keygen` → subir la `.pub` en IAM → copiar el **SSH key ID** → `~/.ssh/config` con `Host git-codecommit.*.amazonaws.com`, `User <key id>`, `IdentityFile`.

### Seguridad

- Todo por **[[IAM]]**: restringir acciones o repos por identidad.
- **Sin resource-based policies.** Para acceso [[cross-account]] → un **IAM role** en la cuenta del repo que la otra cuenta asume (`sts:AssumeRole`).
- **Proteger `main`**: policy IAM con **Deny** sobre `codecommit:GitPush`, `codecommit:PutFile`, `codecommit:MergeBranchesByFastForward`, con la condición `codecommit:References` = `refs/heads/main`. Para exigir revisiones → **approval rule templates** sobre los pull requests.
- **Cifrado**: en reposo con **KMS** automáticamente; en tránsito por HTTPS o SSH.

### Eventos del repositorio

| Mecanismo | Destinos | Para qué |
|---|---|---|
| **Notification rules** | [[SNS]] o Amazon Q Developer en apps de chat (antes AWS Chatbot) | Avisar a **personas** (comentarios, PRs, aprobaciones) |
| **Triggers** | SNS o **Lambda** | Reaccionar a pushes, creación/borrado de branches |
| **EventBridge** | Cualquier target | Automatización más flexible |

## Integración con otros servicios

- [[CodePipeline]] — source stage (detección por eventos de EventBridge).
- [[CodeBuild]] — source de un build project.
- [[Lambda]] — triggers (invocación **asíncrona**).
- [[KMS]] — cifrado en reposo.

## Gotchas y trampas del examen

- *"Impedir pushes directos a main"* → policy IAM con **Deny** + condición `codecommit:References`.
- *"Desarrolladores con credenciales temporales / SSO"* → **git-remote-codecommit** (las Git credentials y SSH keys son solo para IAM users).
- *"Acceso desde otra cuenta"* → **IAM role asumible** (no hay resource policy en CodeCommit).
- *"Avisar a personas" vs "ejecutar código"* → notification rules vs **triggers** (Lambda/SNS).

## Demos del curso

- [CodeCommit](https://learn.cantrill.io/courses/1101194/lectures/30415185)
- [CatPipeline Stage 1 – CodeCommit](https://learn.cantrill.io/courses/1101194/lectures/40856333) — [[15.06 Demostración - CatPipeline|pasos (SSH key, repo, push del código)]]

> 📖 Lectura profunda: [[15.02 AWS CodeCommit]]

## Ver también

[[ci-cd]] · [[CodePipeline]] · [[CodeBuild]] · [[IAM]]
