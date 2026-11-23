---
title: REST API vs HTTP API vs WebSocket API
category: comparison
tags: [api-gateway, rest, http-api, websocket, jwt, costos]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.02 Tipos de API - REST, HTTP y WebSocket.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.17 Extra para el DVA.md"]
updated: 2026-10-26
---

# REST API vs HTTP API vs WebSocket API

> ⚠️ **Material DVA agregado a las notas, no transcripción de la clase** (el curso se centra en REST). Sin clippings de [[APIGateway|API Gateway]]: el "71% más barata / 60% menos latencia" es el dato de marketing de AWS citado en la nota.

[[APIGateway]] tiene tres tipos de API. **Elegir el correcto es de las preguntas más frecuentes del examen.**

> **Regla oficial de AWS:** elegí **REST** si necesitás API keys, throttling por cliente, request validation, AWS WAF o private endpoints. Si no necesitás nada de eso → **HTTP API** (más barata y menos latencia).

## Tabla comparativa

| Feature | REST API | HTTP API | WebSocket API |
|---|---|---|---|
| **Endpoint edge-optimized / regional / private** | Los tres | Solo regional | Solo regional |
| **API keys, usage plans, throttling por cliente** | ✅ | ❌ | ❌ |
| **Caching** | ✅ | ❌ | ❌ |
| **Request validation (models)** | ✅ | ❌ | ✅ |
| **Mapping templates VTL** (transformar el body) | ✅ | ❌ (solo parameter mapping) | ✅ |
| **Mock integration** | ✅ | ❌ | ✅ |
| **AWS WAF y resource policies** | ✅ | ❌ | ❌ |
| **Autorización** | IAM, Lambda authorizer (TOKEN o REQUEST), [[Cognito]] User Pools | IAM, Lambda authorizer (REQUEST), **[[jwt\|JWT]] authorizer nativo** (OIDC/OAuth 2.0) | IAM, Lambda authorizer (REQUEST, en `$connect`) |
| **CORS** | A mano (OPTIONS + headers) | Integrado, declarativo | No aplica |
| **Canary deployments** | ✅ | ❌ | ❌ |
| **Deploy automático** | ❌ | ✅ (stage `$default` con auto-deploy) | ❌ |
| **X-Ray** | ✅ | ❌ | ❌ |
| **Costo y latencia** | Más cara, más latencia | Hasta 71% más barata, 60% menos latencia | Por mensajes y minutos de conexión |
| **Payload de Lambda proxy** | Format 1.0 | Format **2.0** (`rawPath`, `cookies`; sin `statusCode` asume 200) | — |

## Cuándo usar X vs Y

| Si el enunciado menciona… | Respuesta |
|---|---|
| Usage plans, API keys, caching, validación, transformar el body (VTL, SOAP, XML), WAF, private API, resource policy, canary, X-Ray, edge-optimized, mock | **REST API** |
| "Lo más barato", "menor latencia", "proxy simple a Lambda", "JWT/OIDC nativo" | **HTTP API** |
| Chat, notificaciones push, dashboards en tiempo real, comunicación bidireccional | **WebSocket API** |

### WebSocket API en un vistazo

- **Routes predefinidas:** `$connect` (autorización acá), `$disconnect` (best-effort) y `$default` (mensajes que no matchean ninguna route).
- **Route selection expression:** `$request.body.action` → `{"action": "sendMessage"}` va a la route `sendMessage`.
- Cada conexión tiene un **`connectionId`** (`event.requestContext.connectionId`). Patrón clásico: guardarlo en [[DynamoDB]] en `$connect` y borrarlo en `$disconnect`.
- **El backend no escribe en el socket**: hace un POST firmado con [[sigv4|SigV4]] a `https://{api-id}.execute-api.{region}.amazonaws.com/{stage}/@connections/{connectionId}`, con permiso `execute-api:ManageConnections`. **410 Gone** = la conexión ya no existe.
- **Límites:** mensajes de **128 KB**, idle timeout de **10 min**, conexión máxima de **2 h**.

## Trampa típica del examen

- **HTTP API no tiene caching, usage plans, WAF ni X-Ray.** Si el escenario pide cualquiera de esos, aunque diga "lo más barato", la respuesta sigue siendo REST.
- **Edge-optimized solo existe en REST.** Para clientes globales con HTTP API, poné tu propio CloudFront delante de una API regional.
- **Cognito con HTTP API** se resuelve con el **JWT authorizer**, no con el "Cognito User Pool authorizer" (que es de REST) → [[api-gateway-security]].

> 📖 Lectura profunda: [[16.02 Tipos de API - REST, HTTP y WebSocket]]
