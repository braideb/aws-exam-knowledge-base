---
title: PaaS (Platform as a Service)
category: glossary
tags: [modelos-de-servicio, paas, shared-responsibility]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.12 Modelo de responsabilidad compartida (Shared Responsibility Model).md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.01 Elastic Beanstalk — Arquitectura.md"]
updated: 2026-10-26
---

# PaaS — Platform as a Service

> **En una línea:** AWS te da la plataforma lista; vos solo ponés **aplicación y datos**.

## Definición

El proveedor gestiona infraestructura, sistema operativo, runtime y contenedor; vos solo llevás tu código y tus datos. Menos control que [[iaas]], mucho menos trabajo operativo.

Ejemplos en AWS: [[ElasticBeanstalk|Elastic Beanstalk]], [[RDS]] (motor gestionado), [[ECS]] Fargate.

## Dónde aparece

- [[shared-responsibility-model]] — tabla de capas por modelo de servicio
- [[ElasticBeanstalk]] — el PaaS de AWS: aportás el código y EB arma la infraestructura
- También en: [[iaas]] · [[saas]] · [[serverless]]

## Dato de examen

- Parchear el **motor** de RDS → AWS lo aplica, **vos elegís la ventana** de mantenimiento. Es el ejemplo canónico de responsabilidad compartida en PaaS.

## Ver también

[[iaas]] · [[saas]] · [[serverless]] · [[shared-responsibility-model]]
