---
title: Cognito User Pools vs Identity Pools
category: comparison
tags: [cognito, user-pools, identity-pools, jwt, federation, credenciales-temporales]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.34 Cognito — Conceptos y user pools.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.35 Cognito — Identity pools.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.36 Cognito — Arquitecturas (user pools, identity pools y ambos).md", "raw/notas curso mejorado/16 APIs y API Gateway/16.09 Seguridad y autorización.md"]
updated: 2026-11-16
---

# Cognito User Pools vs Identity Pools

> **Regla de oro:** **user pool = login → JWT. Identity pool = token → credenciales de AWS.** Se combinan: el JWT del user pool es un proveedor más del identity pool.

## Tabla comparativa

| | **User pool** | **Identity pool** (identidades federadas) |
|---|---|---|
| **Pregunta que responde** | ¿**Quién** es el usuario? (autenticación) | ¿Qué puede hacer **en AWS**? (autorización con IAM) |
| **Qué es** | Un **directorio de usuarios** serverless | Un intercambio de identidades por [[temporary-credentials\|credenciales temporales]] |
| **Qué devuelve** | **[[jwt\|JWT]]**: ID, access y refresh token | Access key, secret y session token de un **IAM role** |
| **Fuentes de identidad** | Usuarios propios, social (Google, Facebook, Amazon, Apple), SAML, OIDC | Google, Facebook, Twitter, SAML 2.0, OIDC, **user pools**, e **invitados** |
| **Funciones propias** | Sign-up / sign-in, UI hosteada, MFA, verificación, threat protection, **Lambda triggers** | Authenticated / unauthenticated role, reglas para elegir rol |
| **Quién acepta lo que devuelve** | **API Gateway**, ALB, AppSync, tu backend | **Cualquier servicio de AWS** (S3, DynamoDB, [[SQS]]…) vía [[sigv4\|SigV4]] |
| **Integración con API Gateway** | Authorizer `COGNITO_USER_POOLS` (REST) o JWT (HTTP API) | **IAM authorization** (`AWS_IAM`) |

## Cuándo usar X vs Y

- **Solo user pool:** tu app tiene login y llama a **tus APIs** (API Gateway o un backend propio). Nada habla directo con AWS.
- **Solo identity pool:** la app habla **directo con AWS** y los usuarios entran con un IdP externo (o como invitados). Contra: la app maneja **un tipo de token por proveedor**, y el identity pool necesita una configuración por proveedor.
- **Los dos juntos** (lo más común): el user pool unifica todos los logins en **un solo JWT**, y el identity pool lo cambia por credenciales. El identity pool queda con **un único proveedor**. Esto es **web identity federation** ([[federation]]).

![[Pasted image 20261115235019.png]]

## Trampa típica del examen

- *"Usar el token del user pool para escribir en DynamoDB"* → no sirve: hace falta un **identity pool**.
- *"App móvil que sube fotos directo a S3, cada usuario en su carpeta"* → **identity pool** + `${cognito-identity.amazonaws.com:sub}` en la policy.
- *"Autenticar usuarios de una API REST sin escribir código"* → **user pool** + authorizer `COGNITO_USER_POOLS`.
- *"Acceso de invitados sin login"* → **identity pool** con unauthenticated role.
- *"Muchos proveedores sociales y un solo tipo de token en la app"* → **user pool** delante del identity pool.
- *"MFA, recuperación de contraseña, Lambda triggers"* → son funciones del **user pool**.

## Lectura profunda

[[19.36 Cognito — Arquitecturas (user pools, identity pools y ambos)]] · hub: [[Cognito]] · [[api-gateway-security]]
