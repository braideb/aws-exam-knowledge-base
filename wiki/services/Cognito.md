---
title: Amazon Cognito
category: service
tags: [cognito, user-pools, identity-pools, jwt, federation, autenticacion, autorizacion, dva-security]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.34 Cognito — Conceptos y user pools.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.35 Cognito — Identity pools.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.36 Cognito — Arquitecturas (user pools, identity pools y ambos).md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.37 Demostración - Web Identity Federation.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.25 API Gateway — Autenticación y tipos de endpoint.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# Amazon Cognito

> **Comparación clave:** [[cognito-user-pools-vs-identity-pools]]. Es la confusión nº 1 del servicio, y el examen la explota.

> ⚠️ **Sin contraste con doc oficial:** la arquitectura sale de la clase (módulo 19). Tokens, app clients, triggers, planes y la elección de roles son **agregados DVA**. No hay clippings de Cognito. Datos recientes que conviene cruzar: **managed login** y planes **Lite / Essentials / Plus** (nov. 2024), passwordless y passkeys.

## ¿Qué es?

**Autenticación, autorización y gestión de usuarios** para aplicaciones **web y móviles**. Tiene **dos piezas** con nombres pésimos y funciones muy distintas:

| Pieza | Objetivo | Entrega |
|---|---|---|
| **User pool** | **Iniciar sesión**: directorio de usuarios (registro, login, MFA), con login social y SAML | Un **[[jwt\|JWT]]** |
| **Identity pool** | **Acceder a AWS**: cambiar una identidad (Google, SAML, un user pool, o invitado) por **credenciales de AWS** | **[[temporary-credentials\|Credenciales temporales]]** de un IAM role |

> **La frase para no olvidar:** el user pool te **loguea** y te da un JWT; **la mayoría de los servicios de AWS no aceptan un JWT** (API Gateway y ALB sí). Para S3, DynamoDB, [[SQS]]… hacen falta credenciales de AWS → **identity pool**.

## Casos de uso

- Registro e inicio de sesión de los usuarios de una app, con **social sign-in** (Google, Facebook, Amazon, Apple) y SAML/OIDC.
- Autorizar llamadas a [[APIGateway|API Gateway]] con un token del user pool, sin código.
- Que una app web o móvil acceda **directo** a S3 o DynamoDB con permisos por usuario (**[[federation|web identity federation]]**).
- **Acceso de invitado** (no autenticado) a recursos limitados.

## Características clave

### User pools

- Sign-up y sign-in, **interfaz web personalizable** (Hosted UI / **managed login**), **MFA**, verificación por email o teléfono, detección de credenciales comprometidas y protección contra account takeover (**threat protection**, en el plan **Plus**).
- **Tokens:**

| Token | Contenido / uso | Duración por defecto |
|---|---|---|
| **ID token** (JWT) | Identidad: `sub`, `email`, `cognito:groups`, atributos; `aud` = app client | 60 min (5 min – 1 día) |
| **Access token** (JWT) | Scopes, `client_id`, grupos; para llamar APIs | 60 min (5 min – 1 día) |
| **Refresh token** | Opaco, cifrado; renueva los otros dos | **30 días** (60 min – 10 años) |

- Los JWT se validan con las claves públicas (**JWKS**) en `https://cognito-idp.<región>.amazonaws.com/<poolId>/.well-known/jwks.json`. Revocar: `RevokeToken` o `GlobalSignOut`.
- **App clients:** públicos (SPA, móvil) **sin secret**; confidenciales (servidor) con secret, y entonces cada llamada lleva **`SECRET_HASH`**. Definen los flujos (`USER_SRP_AUTH`, `USER_PASSWORD_AUTH`, `REFRESH_TOKEN_AUTH`, `CUSTOM_AUTH`, `USER_AUTH` passwordless), los grants de OAuth (authorization code + PKCE, client credentials para máquina a máquina) y las callback URLs.

### Lambda triggers de los user pools

| Momento | Trigger | Uso típico |
|---|---|---|
| Registro | **Pre sign-up** | Validar, autoconfirmar o autoverificar |
| Registro | **Post confirmation** | Guardar el usuario en DynamoDB, email de bienvenida |
| Registro / login | **Migrate user** | Migrar usuarios de una base vieja **sin forzar reset de contraseña** |
| Login | Pre / Post authentication | Bloquear o registrar inicios de sesión |
| Login | **Pre token generation** | Agregar, sacar o cambiar **claims** y grupos (por ejemplo, un tenant ID) |
| Custom auth | Define / Create / Verify auth challenge | OTP, CAPTCHA, preguntas |
| Mensajes | Custom message / Custom email o SMS sender | Personalizar o usar otro proveedor |

Son **sincrónicos** con timeout de **5 s** (los custom sender son asíncronos y necesitan una clave de KMS).

### Identity pools

- Intercambian un token externo (**Google, Facebook, Twitter, SAML 2.0, OIDC o un user pool**) por credenciales temporales **asumiendo un IAM role** en nombre del usuario. Para el identity pool, un user pool es "un proveedor más".
- Un **authenticated role** y, si se habilita el acceso de invitados, un **unauthenticated role**.
- **Elección del rol:** el default; **reglas** sobre claims del token (hasta 25 por proveedor, en orden); o **basado en token** (`cognito:roles` / `cognito:preferred_role` que vienen de los grupos del user pool; gana el de menor precedencia). `AmbiguousRoleResolution` decide si usar el rol autenticado o denegar.
- **Trust policy** del rol: confía en `cognito-identity.amazonaws.com` con las condiciones `cognito-identity.amazonaws.com:aud` (el ID del identity pool) y `…:amr` (`authenticated` / `unauthenticated`).
- Cada proveedor externo es **una configuración aparte** en el identity pool (5 proveedores = 5 configuraciones).
- Llamar directo a `AssumeRoleWithWebIdentity` es posible, pero para apps web y móviles AWS recomienda Cognito. **Cognito Sync** está deprecado → **AppSync**.

**Carpeta privada por usuario en S3:** en la policy del authenticated role, `${cognito-identity.amazonaws.com:sub}` se reemplaza por el **identity ID del identity pool** (no por el `sub` del user pool):

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::mi-bucket/usuarios/${cognito-identity.amazonaws.com:sub}/*"
}
```

### Las tres arquitecturas

| Arquitectura | Qué obtiene la app | Para qué sirve |
|---|---|---|
| **Solo user pool** | Un JWT del user pool | Recursos autogestionados, **API Gateway** (`COGNITO_USER_POOLS` en REST, authorizer **JWT** en HTTP API), **ALB** (`authenticate-cognito`), AppSync |
| **Solo identity pool** | Credenciales de AWS a cambio del token del IdP externo | Acceso directo a AWS; la app maneja **un tipo de token por proveedor** |
| **User pool + identity pool** | Un **único tipo de token** (el JWT del pool), que se cambia por credenciales | Lo mismo con menos administración: el identity pool tiene **un solo proveedor**, el user pool |

![[Pasted image 20261115235019.png]]

## Integración con otros servicios

- [[APIGateway]] — authorizer `COGNITO_USER_POOLS` (REST) valida el **ID token** por defecto, o el **access token** si el método tiene OAuth scopes; header `Authorization`. En HTTP API, authorizer **JWT** → [[api-gateway-security]].
- **ALB** — acción de listener `authenticate-cognito` (listener HTTPS + app client con secret); pasa la identidad en los headers `x-amzn-oidc-*`.
- [[IAM]] / STS — los roles del identity pool (`AssumeRoleWithWebIdentity` por detrás).
- [[S3]], [[DynamoDB]] — acceso directo con las credenciales temporales; variables de policy por usuario.
- [[Lambda]] — los triggers del user pool.
- [[CloudFront]] — sirve la app estática de la demo de web identity federation.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Registro e inicio de sesión con JWT para una API" | **User pool** + authorizer `COGNITO_USER_POOLS` |
| "La app tiene que subir archivos **directo a S3** con el login de Google" | **Identity pool** (credenciales temporales de AWS) |
| "Cada usuario solo en su carpeta de S3" | Identity pool + policy con **`${cognito-identity.amazonaws.com:sub}`** |
| "Acceso de invitado a recursos de AWS" | Identity pool con **unauthenticated role** |
| "Agregar un claim personalizado al token" | Trigger **Pre token generation** |
| "Copiar el usuario a DynamoDB después de registrarse" | Trigger **Post confirmation** |
| "Migrar usuarios sin forzar reset de contraseña" | Trigger **Migrate user** |
| "Detectar credenciales comprometidas o logins riesgosos" | **Threat protection** (plan Plus) |
| "Un solo tipo de token aunque haya muchos proveedores sociales" | **User pool + identity pool** |
| "Usar el JWT del user pool para leer DynamoDB" | No sirve: la mayoría de los servicios exigen **credenciales de AWS** → identity pool |

## Demos del curso

- **Using Web Identity Federation** (5 partes): login con Google → token → **identity pool** → Cognito asume un IAM role → credenciales temporales → la app (servida desde S3 vía CloudFront) lee objetos de un **bucket privado**. [Parte 1](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/30268150) · [2](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/30290120) · [3](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/30290121) · [4](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/30290123) · [5](https://learn.cantrill.io/courses/aws-certified-developer-associate/lectures/30290125)

![[Pasted image 20261115235451.png]]

> 📖 Lectura profunda: [[19.34 Cognito — Conceptos y user pools]] · [[19.35 Cognito — Identity pools]] · [[19.36 Cognito — Arquitecturas (user pools, identity pools y ambos)]] · [[19.37 Demostración - Web Identity Federation]]

## Ver también

[[cognito-user-pools-vs-identity-pools]] · [[api-gateway-security]] · [[federation]] · [[jwt]] · [[temporary-credentials]] · [[IAM]] · [[dva-security]]
