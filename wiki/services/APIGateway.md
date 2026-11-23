---
title: Amazon API Gateway
category: service
tags: [api-gateway, rest, http-api, websocket, serverless, stages, caching, throttling, cors, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.01 Methods and Resources.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.08 OpenAPI y Swagger.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.10 Throttling y límites.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.11 Caching.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.12 CORS.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.13 Monitoreo y logging.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.14 Custom domain names.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.15 Códigos de error.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.16 Demostración - API Gateway integrations (Mock, Lambda y AWS Service).md", "raw/notas curso mejorado/16 APIs y API Gateway/16.17 Extra para el DVA.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.24 API Gateway 101 — Arquitectura.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.27 API Gateway — Códigos de error.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.28 API Gateway — Caching.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.29 Demostración - Serverless app (Pet-Cuddle-O-Tron).md"]
updated: 2026-11-16
---

# Amazon API Gateway

> **Hub.** El mapa del servicio. Los clusters densos tienen página propia:
> - [[rest-vs-http-vs-websocket-api]]: qué tipo de API elegir (la pregunta más frecuente).
> - [[api-gateway-integrations]]: method vs integration, los 5 tipos, proxy, mapping templates, VPC Link, timeout.
> - [[api-gateway-stages-and-deployments]]: deployments, stages, canary, stage variables + aliases de Lambda.
> - [[api-gateway-security]]: IAM, resource policies, Lambda/Cognito/[[jwt|JWT]] authorizers, API keys y usage plans.

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 16) y de sus **agregados DVA**, que el humano integró como texto normal. No hay clippings de API Gateway en `raw/doc oficial/`. Hay datos recientes que conviene cruzar: VPC Link V2 para REST (nov. 2025), aumento del timeout de 29 s (jun. 2024), response streaming (nov. 2025), routing rules (jun. 2025) y certificados de ACM como client certificate (sep. 2026).

## ¿Qué es?

Un servicio administrado para **crear, publicar y proteger APIs** que actúa como **intermediario entre los clientes y el backend** (las *integrations*): funciones [[Lambda]], endpoints HTTP (en AWS u on-premises) o directamente acciones de servicios de AWS. Es [[serverless]]: no administrás servidores, pagás por request (y por caché, si la activás).

## Casos de uso

- **Frontend serverless**: API Gateway → Lambda → [[DynamoDB]], el trío clásico del DVA.
- **Fachada sobre un backend existente** (incluso SOAP/XML) sin modificarlo, con mapping templates.
- **Integración directa con servicios** (SQS, DynamoDB, SNS, Step Functions, Kinesis, EventBridge) sin Lambda en el medio.
- **APIs de tiempo real** (chat, notificaciones, dashboards) con WebSocket.
- **Monetizar o limitar** el uso por cliente con API keys y usage plans.

## Características clave

### Anatomía de una API

La **invoke URL** tiene tres partes: `https://1nj7l16t37.execute-api.us-east-1.amazonaws.com` (endpoint) + `/dev` (**stage**) + `/listcats` (**resource**).

| Pieza | Qué es |
|---|---|
| **Resource** | Un punto del árbol de rutas (`/`, `/listcats`). Es con lo que interactúa el cliente |
| **Method** | El verbo HTTP sobre un resource (`GET /listcats`). Ahí se configura la integración |
| **Integration** | El backend que provee la funcionalidad (Lambda, HTTP, AWS service, Mock, VPC Link) → [[api-gateway-integrations]] |
| **Stage** | Configuración lógica (`dev`, `prod`, `v1`) donde se **despliega** la API; cada uno con su config → [[api-gateway-stages-and-deployments]] |

![[Pasted image 20261019205601.png]]

> **La trampa nº 1:** editar la API no la publica. Los cambios **solo surten efecto al desplegarlos en un stage**.

### Endpoint types

| Tipo | Para qué | Certificado ACM del custom domain |
|---|---|---|
| **Edge-optimized** | Clientes repartidos por el mundo (usa la red de [[CloudFront]]) | En **us-east-1** |
| **Regional** | Clientes de la misma región, o con tu propio CloudFront delante | En la región de la API |
| **Private** | Solo desde una VPC, vía **interface VPC endpoint** (`execute-api`) + resource policy | — |

Solo las **REST APIs** admiten los tres; HTTP y WebSocket son solo regionales ([[rest-vs-http-vs-websocket-api]]).

### Throttling y límites

- **Por cuenta y región**, compartido por todas las APIs: **10.000 rps con burst de 5.000** (el rate se amplía, el burst no — [[soft-limit]]).
- Se puede limitar más **por stage, por method y por cliente** (usage plans). Gana el más restrictivo.
- Si se supera → **429 Too Many Requests**; el cliente reintenta con [[exponential-backoff|exponential backoff]] con jitter.
- Como el límite es compartido, una API con un pico puede ahogar a las demás → throttling por stage/method.
- **Payload máximo: 10 MB** (pero una invocación síncrona de Lambda acepta **6 MB**). Archivos grandes → la API devuelve una [[presigned-url|S3 presigned URL]].

### Caching (solo REST)

- **Por stage**: un cache cluster dedicado (**0,5 GB a 237 GB**), cobrado por hora, sin free tier.
- **TTL por defecto 300 s**, rango **0–3600**. Por defecto solo cachea **GET**.
- **Cache keys**: por defecto el path. Si la respuesta depende de un query string o header → agregarlo como **cache key parameter**, o `?id=1` y `?id=2` devuelven lo mismo.
- El cliente fuerza datos frescos con `Cache-Control: max-age=0`; para que no lo haga cualquiera → exigir **`execute-api:InvalidateCache`**.
- Se puede vaciar (*Flush entire cache*) y cifrar. Métricas: `CacheHitCount` / `CacheMissCount` ([[cache-hit-ratio]]).

### CORS

El navegador manda un **preflight `OPTIONS`**. En una REST API sin proxy, **Enable CORS** crea ese method (integración Mock) y agrega `Access-Control-Allow-Origin` → **redeploy**.

> **La trampa:** con **Lambda proxy** no hay integration response, así que **la función tiene que devolver los headers CORS**. "Habilité CORS y sigue fallando con Lambda proxy" → falta el header en la respuesta de la Lambda o falta redesplegar. En HTTP API, CORS es declarativo y API Gateway responde el preflight solo. Mismo concepto que el CORS de [[S3]].

### Monitoreo y logging

| Herramienta | Qué da |
|---|---|
| **Métricas** ([[CloudWatch]]) | `Count`, `4XXError`, `5XXError`, **`Latency`** (total), **`IntegrationLatency`** (solo backend), `CacheHitCount`, `CacheMissCount` |
| **Execution logs** (REST/WebSocket) | Nivel ERROR o INFO; depurar mapping templates, 502 y authorizers. Requieren un **IAM role a nivel de cuenta** con permisos de CloudWatch Logs |
| **Access logs** | Una línea por request con variables `$context` → **auditoría** |
| **[[XRay]]** | Por stage, solo REST: API Gateway → Lambda → DynamoDB |

> **¿Backend o API Gateway?** `IntegrationLatency ≈ Latency` → el backend es lento. Diferencia grande → el tiempo se va en API Gateway (authorizer sin caché, mapping templates, validación).

### Custom domain names

Dominio propio (`api.catagram.io`) con certificado de [[ACM]] (us-east-1 si es edge-optimized) + **alias de [[Route53]]**. **Base path mappings** mandan `/v1` a una API o stage y `/v2` a otro. Desde 2025 las REST APIs admiten **routing rules** (también por header).

### OpenAPI / Swagger

**Swagger = OpenAPI v2**; **OpenAPI/OAS = v3**. Formato YAML/JSON que describe resources, operaciones, parámetros y auth: "el CloudFormation de una API". API Gateway **importa y exporta** (backup, migrar entre endpoints), con o sin las extensiones de API Gateway (`x-amazon-apigateway-integration`). Al importar sobre una API existente: **overwrite** o **merge**. Desde un stage de REST también se **generan SDKs** (resuelven SigV4 y API keys).

> En el export se ve `"httpMethod": "POST"` aunque el cliente use `GET`: **API Gateway siempre invoca a Lambda por POST**.

### Códigos de error

| Código | Causa típica |
|---|---|
| **400** | Falla la request validation (model) o JSON inválido |
| **401** | Falta el token en un Lambda/Cognito authorizer |
| **403** | Deny (IAM, resource policy, authorizer), API key faltante/inválida, WAF, o ruta inexistente en REST (**"Missing Authentication Token"**) |
| **429** | Throttling o quota del usage plan agotada |
| **502** | **Respuesta mal formada de Lambda proxy**, excepción sin manejar o sin permiso para invocar la función |
| **504** | El backend superó el **timeout de la integración (29 s)** |

## Integración con otros servicios

- [[Lambda]] — la integración más común (AWS_PROXY); API Gateway invoca de forma **síncrona** ([[lambda-invocation-models]]) y necesita permiso en la **resource policy** de la función ([[execution-role-vs-resource-policy]]).
- [[DynamoDB]] — backend de datos típico, o integración directa (`PutItem`, `Query`) sin Lambda; en WebSocket, guardar los `connectionId`.
- [[SQS]] / [[SNS]] / [[StepFunctions|Step Functions]] / [[Kinesis]] / [[EventBridge]] — integraciones directas de tipo AWS ([[api-gateway-integrations]]).
- [[Cognito]] — authorizer `COGNITO_USER_POOLS` (REST) o JWT (HTTP API) con los tokens del user pool ([[api-gateway-security]]).
- [[CloudFront]] y [[ACM]] — endpoint edge-optimized y custom domains.
- [[Route53]] — alias al custom domain.
- [[CloudWatch]], [[CloudWatchLogs]], [[XRay]] — monitoreo.
- [[SAM]] — `AWS::Serverless::Api` / `HttpApi`.
- [[vpc-endpoints]] — private APIs (interface endpoint `execute-api`) y VPC Link hacia NLB/ALB.

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Los cambios en la API no se ven" | Falta **desplegar en el stage** |
| "502 con Lambda proxy" | Formato inválido (body no string, sin `statusCode`) o excepción → [[api-gateway-integrations]] |
| "504 en operaciones largas" | Timeout de 29 s → patrón **asíncrono** (SQS / Step Functions) o WebSocket |
| "429" | Throttling → backoff, revisar límites de stage / usage plan |
| "Reducir latencia en GET repetidos" | **Caching** en el stage (REST) |
| "La caché devuelve lo mismo para distintos `?id=`" | Agregar el query string como **cache key parameter** |
| "CORS falla con Lambda proxy" | La **función** devuelve `Access-Control-Allow-Origin` + redeploy |
| "¿La lentitud es del backend o de API Gateway?" | `Latency` vs `IntegrationLatency`; X-Ray para el detalle |
| "Auditar quién llamó a la API" | **Access logs** |
| "Subir archivos de más de 10 MB" | **S3 presigned URL** |
| "Proteger contra SQL injection / XSS / bots" | **AWS WAF** en un stage de REST API |
| "API accesible solo dentro de la VPC" | **Private API** + interface endpoint + resource policy |

Más escenarios por tema: [[rest-vs-http-vs-websocket-api]], [[api-gateway-security]], [[api-gateway-stages-and-deployments]].

## Demos del curso

- [API Gateway and Lambda](https://learn.cantrill.io/courses/1101194/lectures/30250385) — API regional, 2 resources, 2 GET con Lambda proxy.
- [OpenAPI & Swagger](https://learn.cantrill.io/courses/1101194/lectures/30237671) — export desde el stage e import.
- [API Gateway integrations: Mock, Lambda y AWS Service](https://learn.cantrill.io/courses/1101194/lectures/45851105) — `/mock`, `/lambda` (proxy, devuelve la IP) y `/sns` (AWS Service + IAM role + mapeo de query strings) → [[16.16 Demostración - API Gateway integrations (Mock, Lambda y AWS Service)]].

- **Serverless app — Pet-Cuddle-O-Tron** (módulo 19, 6 partes): sitio en S3 → API Gateway → Lambda → Step Functions → [[StepFunctions|ver la página de Step Functions]].

> 📖 Lectura profunda: [[16.00 APIs y API Gateway — Índice|Módulo 16 completo (16.01–16.17)]] · la versión 101 del módulo 19: [[19.24 API Gateway 101 — Arquitectura]] · [[19.25 API Gateway — Autenticación y tipos de endpoint]] · [[19.26 API Gateway — Stages]] · [[19.27 API Gateway — Códigos de error]] · [[19.28 API Gateway — Caching]]

## Ver también

[[rest-vs-http-vs-websocket-api]] · [[api-gateway-integrations]] · [[api-gateway-stages-and-deployments]] · [[api-gateway-security]] · [[Lambda]] · [[DynamoDB]] · [[dva-development]]
