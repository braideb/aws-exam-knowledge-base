---
title: API Gateway — Seguridad y autorización
category: concept
tags: [api-gateway, authorizers, cognito, jwt, iam, resource-policy, api-keys, usage-plans, mtls]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.09 Seguridad y autorización.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.15 Códigos de error.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.17 Extra para el DVA.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.25 API Gateway — Autenticación y tipos de endpoint.md"]
updated: 2026-11-16
---

# API Gateway — Seguridad y autorización

> ⚠️ **Material DVA agregado a las notas**, no transcripción de la clase, y sin clippings oficiales. Los TTL del authorizer y la nota sobre API keys coinciden con lo que remarca la doc, según la nota.

## Definición

Cómo [[APIGateway]] decide **quién puede llamar a la API**. Hay cinco mecanismos y el examen pregunta **cuál corresponde a cada escenario**. Aparte están las API keys, que **no son** un mecanismo de seguridad.

## Cómo aplica en AWS

| Mecanismo | Cómo funciona | Cuándo es la respuesta |
|---|---|---|
| **IAM (`AWS_IAM`)** | El cliente firma con [[sigv4\|SigV4]] y necesita `execute-api:Invoke` sobre el ARN del method | Usuarios/roles de AWS, otros servicios, [[cross-account]] (+ resource policy) |
| **Resource policy** (solo REST) | Policy JSON en la API: allow/deny por principal, IP (`aws:SourceIp`) o VPC endpoint (`aws:SourceVpce`) | Solo ciertas IPs, solo una VPC, otra cuenta; **obligatoria en una private API** |
| **Lambda authorizer** | Una función valida token o request y devuelve `principalId` + **IAM policy** (Allow/Deny) | Tokens de terceros (OAuth, SAML, [[jwt\|JWT]] propio) o lógica custom |
| **Cognito User Pool authorizer** (REST, `COGNITO_USER_POOLS`) | API Gateway valida el token del user pool, sin código: el **ID token** por defecto, o el **access token** si el method tiene OAuth scopes; viaja en `Authorization` | Usuarios que ya se autentican con [[Cognito]] |
| **JWT authorizer** (HTTP API) | Valida JWT de cualquier proveedor OIDC/OAuth 2.0 | HTTP API con Cognito u otro OIDC |

### Lambda authorizers

| Tipo | Recibe | Notas |
|---|---|---|
| **TOKEN** | Un solo token de un header (`Authorization`) | Solo REST |
| **REQUEST** | Headers, query strings, stage variables, contexto | **Recomendado**; el único en HTTP API y WebSocket |

- **El resultado se cachea:** TTL default **300 s**, máximo **3600**, `0` lo desactiva.
- **Deny o token inválido → 403**; **token faltante → 401**.

> ⚠️ **Trampa clásica de la caché:** la policy cacheada tiene que **cubrir todos los methods** que el cliente pueda llamar en ese lapso. Si solo permite el method actual, aparecen **403 "al azar"** en los demás.

### API keys y usage plans (solo REST)

- **Usage plan** = throttling (rate + burst) + **quota** (requests por día/semana/mes) **por API key**, asociado a uno o más stages.
- El cliente manda la key en **`x-api-key`**; el method tiene que tener **"API key required"**.
- Sirven para **medir y limitar por cliente** (cobrar por niveles).

> ⚠️ **La doc lo remarca:** las API keys **no son autenticación ni autorización** (para eso: IAM, Lambda authorizer o Cognito), y los límites de los usage plans son **best-effort**: no sirven para controlar costos.

### Certificados

- **Client certificate** (por stage, generado por API Gateway; desde sep. 2026 también de ACM): el **backend verifica** que la llamada viene de API Gateway.
- **Mutual TLS** en un custom domain: API Gateway **exige certificado al cliente**.

## Patrones comunes

| Escenario | Respuesta |
|---|---|
| "Autenticar con tokens de un proveedor de terceros" | **Lambda authorizer** |
| "Usuarios ya en Cognito User Pools" | **Cognito authorizer** (REST) o **JWT authorizer** (HTTP API) |
| "Llamadas desde roles de AWS o desde otra cuenta" | **IAM** (+ resource policy si es cross-account) |
| "Solo ciertas IPs o solo desde una VPC" | **Resource policy** |
| "Limitar las llamadas de cada cliente y cobrar por niveles" | **Usage plans + API keys** |
| "SQL injection, XSS, bots" | **AWS WAF** en el stage (REST) |

## Preguntas de examen frecuentes

- **Cognito User Pools ≠ Identity Pools.** User Pools **autentican** usuarios (se usan con el authorizer). Identity Pools entregan [[temporary-credentials|credenciales temporales de AWS]], así que se combinan con **IAM authorization** ([[cognito-user-pools-vs-identity-pools]]).
- **El flujo del Lambda authorizer según la clase:** el cliente manda un bearer token; API Gateway invoca al authorizer, que valida contra un IdP externo o un almacén propio y devuelve una **IAM policy + principal identifier**. Si la policy permite, API Gateway invoca la integración; si no, **403 ACCESS_DENIED**.
- **`execute-api:Invoke` ≠ el role que asume API Gateway.** El primero es el permiso de **quien llama** a la API; el segundo, el de **API Gateway** para llamar a un servicio ([[SNS]] en la demo).
- **Cambiar una resource policy exige redeploy** de la API.
- **403 "Missing Authentication Token"** en REST casi siempre es una **ruta o method que no existe**, no un problema de auth.

> 📖 Lectura profunda: [[16.09 Seguridad y autorización]] · [[16.15 Códigos de error]] · [[19.25 API Gateway — Autenticación y tipos de endpoint]]
