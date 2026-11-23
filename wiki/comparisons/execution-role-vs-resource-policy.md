---
title: Execution Role vs Resource Policy (Lambda)
category: comparison
tags: [lambda, iam, execution-role, resource-policy, cross-account, permisos]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.10 Lambda Resource Policies.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.07 Stage variables.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.13 DynamoDB Streams y Triggers.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.04 Lambda — Seguridad (execution role y resource policy).md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.10 CloudWatch Events y EventBridge.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.12 SNS — Fanout y funcionalidades.md"]
updated: 2026-11-16
---

# Comparativa: Execution Role vs Resource Policy en Lambda

> **Regla de oro:** **execution role = qué puede hacer la función; resource policy = quién puede hacer qué con la función.**

## Tabla comparativa

| | **[[execution-role\|Execution role]]** | **Resource policy** |
|---|---|---|
| Qué es | IAM role con [[trust-policy]] hacia [[Lambda]]; la función lo **asume** al invocarse | Policy adjunta **a la función** (como una bucket policy) |
| Dirección | **Salida**: la función → otros recursos | **Entrada**: otros → la función |
| Pregunta que responde | "¿Puede la función leer S3 / escribir [[DynamoDB]] / leer la cola?" | "¿Puede S3 / otra cuenta / el ALB invocar la función?" |
| Default | Lo elegís al crear la función | **Vacía** — solo la confianza implícita en la propia cuenta |
| Dónde se ve | IAM | Configuration → Permissions → *Resource-based policy* (edición limitada; control total por CLI/API) |

## Cuándo usar X vs Y

| Caso | Cómo se dan los permisos |
|---|---|
| **Servicios que invocan** la función (S3, SNS, EventBridge, [[APIGateway\|API Gateway]], ALB, CloudWatch Logs) | **Resource policy**, con el servicio como [[principal]] |
| **[[event-source-mapping\|Event source mappings]]** ([[SQS]], [[Kinesis]], DynamoDB Streams) | **Execution role** (permisos para **leer del origen**) |
| Lo que hace la función adentro (S3, DynamoDB, logs, X-Ray) | **Execution role** |
| Identidad de **la misma cuenta** | Identity policy **o** resource policy (alcanza con una) |
| Identidad de **otra cuenta** | Identity policy en su cuenta (**salida**) **y** resource policy en la función (**entrada**) |

**¿Por qué alcanza una en la misma cuenta?** Por la **cadena de confianza**: la función confía implícitamente en su cuenta, y la cuenta confía en la identidad mediante su identity policy. Entre cuentas no hay confianza implícita (son "vecinos hostiles"), así que hace falta el allow explícito en ambos lados ([[cross-account]], [[iam-policy-evaluation]]).

Los **S3 events** son el ejemplo clásico: S3 **no puede asumir un role**, así que al configurar el evento la consola agrega por detrás un statement a la resource policy:

```bash
aws lambda add-permission --function-name lambda-skynet \
  --statement-id s3-invoke \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::humanlocations \
  --source-account 226329766099

aws lambda get-policy --function-name lambda-skynet
```

![[Pasted image 20261018185915.png]]

- **Siempre** con `SourceArn` y `SourceAccount`: sin ellas, cualquier bucket de cualquier cuenta podría invocar la función ([[confused-deputy]]).
- Cross-account: `--principal 111122223333`. Por versión o alias: `--qualifier`.

## Trampa típica del examen

- *"S3 no puede invocar la función"* → falta la **resource policy** (`add-permission` con `s3.amazonaws.com`).
- *"La función no puede leer de la cola SQS"* → faltan permisos en el **execution role**, no en la resource policy.
- *"La función no escribe logs"* → execution role sin **AWSLambdaBasicExecutionRole**.
- *"Una identidad de otra cuenta tiene que invocar la función"* → identity policy en su cuenta **+** resource policy en la función.
- *"Un usuario de la misma cuenta con identity policy no puede invocar"* → no es la resource policy (alcanza con una): revisar la identity policy o un Deny explícito.
- *"API Gateway con una stage variable en el ARN devuelve error de permisos"* → la consola no pudo agregar la resource policy: `add-permission` **por cada alias** ([[api-gateway-stages-and-deployments]]).
- *"La Lambda no puede leer el DynamoDB stream"* → **execution role** (`AWSLambdaDynamoDBExecutionRole`), no resource policy ([[dynamodb-streams]]).
- No confundir con lo que pasa **en API Gateway**: para Lambda usa la resource policy de la función; para otros servicios (SNS, SQS) **asume un IAM role** ([[api-gateway-integrations]]).
- *"La regla de EventBridge se dispara pero la Lambda no se invoca"* → falta la **resource policy** para `events.amazonaws.com`. Ojo: para Kinesis, [[StepFunctions|Step Functions]] o ECS como target, EventBridge **asume un IAM role** ([[EventBridge]]).
- La misma lógica fuera de Lambda: en el **[[fanout]] SNS → SQS**, la que manda es la **queue policy** de la cola (resource policy), no un rol de SNS ([[SNS]]).

## Lectura profunda

[[14.10 Lambda Resource Policies]] · [[19.04 Lambda — Seguridad (execution role y resource policy)]]
