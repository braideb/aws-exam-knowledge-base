---
title: Serverless
category: glossary
tags: [modelos-de-servicio, serverless, lambda, arquitectura]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.10 CloudFormation — Basics.md", "raw/notas curso mejorado/04 S3/04.11 S3 Presigned URLs.md", "raw/notas curso mejorado/04 S3/04.13 CORS (Cross-Origin Resource Sharing).md", "raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.01 Event-Driven Architecture.md"]
updated: 2026-11-16
---

# Serverless

> **En una línea:** no administrás servidores y **pagás por uso**, no por tiempo encendido.

## Definición

Modelo donde AWS provisiona, escala y parchea la infraestructura de forma invisible: no hay instancia que elegir ni SO que mantener. Escala a cero (sin uso, sin costo) y hacia arriba automáticamente.

Ejemplos: Lambda, [[DynamoDB]] on-demand, [[S3]], [[SQS]], [[APIGateway|API Gateway]], EventBridge, Fargate ([[ecs-ec2-vs-fargate]]).

## Dónde aparece

- [[EC2]] — "eventos, ejecuciones cortas, no quiero administrar servidores → Lambda o gestionado"
- [[shared-responsibility-model]] — parchear Lambda/DynamoDB es **de AWS**
- [[dva-development]] — pilar del dominio de Development
- [[Lambda]] — el servicio serverless de cómputo, ahora con página propia
- [[SAM]] — IaC para aplicaciones serverless
- [[APIGateway]] — el frente HTTP de las apps serverless
- [[Athena]] — consultas sin infraestructura, se paga por dato escaneado
- [[event-driven-architecture]] — una arquitectura event-driven madura solo consume recursos mientras procesa eventos
- [[StepFunctions]] — orquestación serverless de flujos largos
- [[Kinesis]] — Firehose, entrega serverless de streaming
- También en: [[wiki/services/CloudFormation]] · [[EventBridge]] · [[S3]] · [[IAM]] · [[XRay]] · [[execution-role]] · [[iaas]] · [[idempotency]] · [[paas]] · [[presigned-url]] · [[ECS]] · [[containers]] · [[ecs-ec2-vs-fargate]] · [[databases-on-ec2]] · [[rds-vs-aurora]] · [[Aurora]]

## Dato de examen

- Palabras que delatan serverless: *"sin administrar servidores"*, *"pagar solo por lo que se usa"*, *"picos impredecibles"*, *"event-driven"*.
- Serverless **no significa** "sin límites": Lambda tiene timeout, memoria y concurrencia; el examen usa eso como distractor frente a [[EC2]].

## Ver también

[[iaas]] · [[paas]] · [[idempotency]]
