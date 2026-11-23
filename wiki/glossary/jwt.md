---
title: JWT (JSON Web Token)
category: glossary
tags: [cognito, autenticacion, tokens, api-gateway, oidc]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.34 Cognito — Conceptos y user pools.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.36 Cognito — Arquitecturas (user pools, identity pools y ambos).md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.25 API Gateway — Autenticación y tipos de endpoint.md"]
updated: 2026-11-16
---

# JWT (JSON Web Token)

> **En una línea:** un token firmado (header.payload.firma, en base64) que **demuestra** quién es el usuario y qué *claims* tiene, y que se verifica sin consultar al emisor.

## Definición

El receptor valida la **firma** con la clave pública del emisor (en Cognito, el **JWKS** del user pool) y lee los claims (`sub`, `email`, grupos, scopes, `exp`). Un **user pool de Cognito** devuelve dos JWT (**ID token** y **access token**) y un refresh token, que no es un JWT. **Un JWT no es una credencial de AWS**: no sirve para firmar requests con [[sigv4|SigV4]].

## Dónde aparece

- [[Cognito]] — tokens del user pool: duración, validación y revocación
- [[cognito-user-pools-vs-identity-pools]] — JWT vs credenciales temporales
- [[api-gateway-security]] — authorizers de Cognito (REST) y JWT (HTTP API)

## Dato de examen

- La mayoría de los servicios de AWS **no aceptan un JWT** (API Gateway y ALB sí). Para S3, DynamoDB, etc., hay que cambiarlo por credenciales en un **identity pool**.
- El authorizer `COGNITO_USER_POOLS` valida el **ID token** por defecto, y el **access token** si el método tiene OAuth scopes.

## Ver también

[[federation]] · [[temporary-credentials]] · [[principal]]
