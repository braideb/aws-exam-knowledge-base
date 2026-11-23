---
title: API Gateway — Integrations
category: concept
tags: [api-gateway, integrations, proxy, mapping-templates, vtl, vpc-link, timeout, lambda-proxy]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/16 APIs y API Gateway/16.03 Integrations.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.04 Tipos de integración.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.05 Mapping templates.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.16 Demostración - API Gateway integrations (Mock, Lambda y AWS Service).md"]
updated: 2026-10-26
---

# API Gateway — Integrations

> ⚠️ La teoría de las fases y los 5 tipos es del curso. Lambda proxy en detalle, integraciones directas, VPC Link y timeout son **agregados DVA** de las notas, sin clippings oficiales.

## Definición

Una **integration** conecta un **method** de [[APIGateway]] (el lado del **cliente**) con el **backend** que hace el trabajo. La pregunta clave siempre es: **¿los datos pasan tal cual (proxy) o se transforman (mapping template)?**

## Las cuatro fases

```text
Cliente → [Method request] → [Integration request] → BACKEND
Cliente ← [Method response] ← [Integration response] ← BACKEND
```

| Fase | Qué hace |
|---|---|
| **Method request** | Todo lo del cliente: ruta, headers, parámetros. Acá se **autoriza, valida y transforma** |
| **Integration request** | Entrega los datos al backend: **traducidos** (mapping template) o **tal cual** (proxy) |
| **Integration response** | Convierte lo que devolvió el backend (status, headers, body) al formato del method; con proxy, pasa directo |
| **Method response** | Lo que finalmente recibe el cliente |

> **Method = cliente. Integration = backend.**

![[Pasted image 20261019212428.png]]

## Cómo aplica en AWS: los 5 tipos

| Tipo | Backend | Integration request/response | Mapping templates | Cuándo |
|---|---|---|---|---|
| **MOCK** | Ninguno: API Gateway responde | La respuesta se arma en la integration response | Sí (arma la respuesta) | **Pruebas** sin backend |
| **HTTP** | Endpoint HTTP | **Obligatorio configurarlos** | Sí | Backend existente que **no podés modificar** |
| **HTTP_PROXY** | Endpoint HTTP | No se configuran: pasa tal cual | No | Backend que ya entiende el formato de API Gateway |
| **AWS** | Acción de un servicio de AWS (o Lambda sin proxy) | Obligatorio configurarlos | Sí | Integraciones directas ([[SQS]], [[DynamoDB]], [[SNS]]…) |
| **AWS_PROXY** | **Lambda** | No se configuran: pasa tal cual | No | El 90% de las APIs serverless |

> **En la consola solo ves "Lambda Function"**: marcar *Use Lambda Proxy integration* = **AWS_PROXY**; sin marcarlo = **AWS**.

![[Pasted image 20261019214642.png]]

**Trade-off:** HTTP/AWS dan más control y no obligan a cambiar el backend (API Gateway hace el trabajo pesado), a cambio de más configuración. Los PROXY son simples, pero **el backend hace todo el trabajo**.

### Lambda proxy (AWS_PROXY) en detalle

La función recibe **todo el request en el `event`** (`resource`, `path`, `httpMethod`, `headers`, `queryStringParameters`, `pathParameters`, `stageVariables`, `requestContext`, `body`, `isBase64Encoded`) y **tiene que devolver exactamente**:

```json
{
  "isBase64Encoded": false,
  "statusCode": 200,
  "headers": { "Content-Type": "application/json", "Access-Control-Allow-Origin": "*" },
  "body": "{\"ok\": true}"
}
```

- **`body` string** (de ahí el `json.dumps`) y **`statusCode` número**. Formato inválido o excepción sin manejar → **502 Bad Gateway**, y en los execution logs **"Malformed Lambda proxy response"**. Es de lo más preguntado.
- **HTTP APIs** usan el **payload format 2.0**; sin `statusCode`, asumen 200.
- **Binarios** (imágenes, PDF) en REST: declarar **binary media types** y devolver base64 con `isBase64Encoded: true`.
- API Gateway invoca la función **síncronamente** ([[lambda-invocation-models]]) y necesita permiso en su **resource policy** (`lambda:InvokeFunction`, principal `apigateway.amazonaws.com`). La consola lo agrega; si falta → error de permisos ([[execution-role-vs-resource-policy]]).

### Mapping templates

- Solo en integraciones **HTTP y AWS sin proxy**. Escritos en **VTL (Velocity Template Language)**.
- Renombran/modifican parámetros, cambian body y headers, **filtran** lo que sobra. Traducen al vuelo en la ida **y** en la vuelta.
- En la demo, la integración Mock arma su respuesta con un mapping template de la integration response, y la de SNS mapea `method.request.querystring.Message` → el parámetro `Message` de `Publish`.

> **Escenario clásico:** "integrar una **API SOAP/XML** existente" → integración **HTTP sin proxy con mapping templates** (JSON ↔ XML).

### Integraciones directas con servicios (tipo AWS)

Sin Lambda en el medio: **SQS** (`SendMessage`), **DynamoDB** (`PutItem`, `GetItem`, `Query`), **SNS** (`Publish`), **[[StepFunctions|Step Functions]]** (`StartExecution`), **[[Kinesis]]** (`PutRecord`), **EventBridge** (`PutEvents`). Siempre con un **IAM role que API Gateway asume** + mapping template. Más barato y con menos latencia que una Lambda "pasamanos".

> No confundir: para **Lambda** API Gateway usa la **resource policy de la función**; para **otros servicios** asume **un role** (el `api-gw-sns-role` de la demo).

## Patrones comunes

| Patrón | Diseño |
|---|---|
| **Absorber picos sin perder requests** | API Gateway → **SQS** directo → consumidor asíncrono |
| **Operación de minutos** (supera los 29 s) | API Gateway encola en SQS / Step Functions y devuelve un ID; el cliente consulta después (o WebSocket) |
| **Recursos privados en la VPC** (ECS, EC2) | **VPC Link**: REST → **NLB** (para un ALB privado, NLB delante); HTTP API → ALB, NLB o Cloud Map. Desde nov. 2025 REST puede usar **VPC Link V2** directo a un ALB |
| **Archivos grandes** (> 10 MB) | La API devuelve una [[presigned-url]] y el cliente va directo a [[S3]] |

**Timeout de la integración:** **29 s** el clásico de examen (rango 50 ms–29 s) → si se supera, **504**. HTTP API: hasta 30 s. Desde jun. 2024 se puede pedir aumento en REST regionales/privadas, y desde nov. 2025 hay response streaming; pero la respuesta esperada al "tarda 2 minutos" sigue siendo el **patrón asíncrono**.

## Preguntas de examen frecuentes

- **"502 Bad Gateway con Lambda proxy"** → la respuesta de la función no tiene el formato exacto (o lanzó excepción).
- **"Probar el frontend sin backend"** → **Mock**.
- **"Backend SOAP/XML"** → HTTP sin proxy + mapping templates.
- **"Escribir en SQS o DynamoDB sin Lambda"** → tipo **AWS** + IAM role + mapping template.
- **"Exponer contenedores privados de ECS"** → **VPC Link** (+ NLB en REST).
- **"Rechazar requests inválidos sin invocar Lambda"** → **request validator** con un model (REST) → 400.

> 📖 Lectura profunda: [[16.03 Integrations]] · [[16.04 Tipos de integración]] · [[16.05 Mapping templates]] · [[16.16 Demostración - API Gateway integrations (Mock, Lambda y AWS Service)]]
