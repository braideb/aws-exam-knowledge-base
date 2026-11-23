---
title: AWS Lambda
category: service
tags: [lambda, serverless, faas, handler, layers, container-images, alb, monitoring, dva-development]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/14 Lambda en profundidad/14.01 Lambda Function Handler.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.04 Environment Variables.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.05 Monitoring, Logging y Tracing.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.07 Lambda Layers.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.08 Lambda Container Images.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.09 Lambda y ALB Integration.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.11 Extra para el DVA.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.03 Integrations.md", "raw/notas curso mejorado/18 NoSQL Databases y DynamoDB/18.13 DynamoDB Streams y Triggers.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.02 Lambda — Fundamentos y límites.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.05 Lambda — Logging y observabilidad.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.06 Lambda — Invocación sincrónica y asincrónica.md", "raw/notas curso mejorado/19 Application Services, Event-Driven y Serverless/19.38 Extra para el DVA.md"]
updated: 2026-11-16
---

# AWS Lambda

> **Hub.** El mapa del servicio. Los clusters densos tienen página propia:
> - [[lambda-invocation-models]]: sync / async / event source mappings, reintentos, DLQ vs Destinations.
> - [[lambda-concurrency]]: cold starts, reserved vs provisioned, throttling.
> - [[lambda-versions-and-aliases]]: versiones, aliases y traffic shifting.
> - [[lambda-in-vpc]]: red, NAT, EFS.
> - [[execution-role-vs-resource-policy]]: quién puede qué.
> - [[SAM]]: IaC serverless.

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulos 14 y 19) y de sus agregados DVA. Los límites y features recientes (payload async de 1 MB, SnapStart para Python/.NET, advanced logging controls) vienen de las notas y conviene cruzarlos con doc oficial. La serie **Lambda in-depth** del módulo 19 (19.02–19.09) repite el núcleo del 14 desde la arquitectura: coincide en todos los números.

## ¿Qué es?

**Function as a Service**: subís código y Lambda lo ejecuta ante un evento, sin servidores que administrar ([[serverless]]). Cada ejecución corre en un **execution environment** donde viven tu código y el **runtime** (ej. Python 3.12). Pagás por **cantidad de requests y GB-segundo** (memoria × duración, redondeada al ms). **arm64 (Graviton)** es más barato.

Una **función** es el **deployment package más su configuración** (runtime, memoria, timeout, rol, variables). Las funciones son **[[stateless]]**: el diseño tiene que asumir siempre un entorno nuevo y limpio, aunque a veces se reutilice. Runtimes: Python, Node.js, Java, Go, C#, Ruby, y **custom runtimes** (por ejemplo, Rust) vía layers.

> **Para el examen:** si el enunciado dice **"Docker"**, pensá en **ECS/EKS, no en Lambda**. Lambda acepta *container images*, pero eso es empaquetar con tu pipeline de containers una imagen hecha para Lambda (ver *Container images* abajo).

## Casos de uso

- Backends de APIs (detrás de [[APIGateway|API Gateway]], un **ALB** o una **Function URL**).
- Procesamiento event-driven: S3 events, SNS, EventBridge (incluidos schedules), CloudWatch Logs.
- Consumir colas y streams (SQS, Kinesis, [[DynamoDB]] Streams) en lotes.
- Glue de infraestructura: custom resources de CloudFormation, rotación de [[SecretsManager]], acciones de [[CodePipeline]].

## Características clave

### Ciclo de vida del execution environment

| Fase | Qué pasa |
|---|---|
| **INIT** | Crea el entorno: extension init → runtime init → **function init** (corre el código **fuera del handler**) |
| **INVOKE** (primera) | Ejecuta el **handler** → todo junto es un **[[cold-start\|cold start]]** |
| **INVOKE** (siguientes) | Reusa el mismo entorno y solo corre el handler → **warm start** |
| **SHUTDOWN** | Tras un rato sin invocaciones, el entorno muere; la próxima vuelve a ser cold start |

![[Pasted image 20261018135533.png]]

- **Lo reutilizable va fuera del handler**: conexiones a bases, clientes del SDK, secretos descifrados. Corre una vez por cold start (o por adelantado con provisioned concurrency) y lo aprovechan los warm starts. Lo mismo para lo que se guarda en **`/tmp`** ([[ephemeral-storage]]): sirve como caché, nunca como almacenamiento persistente.
- Diseñá **asumiendo cold start siempre**, pero aprovechá los warm starts. Cómo reducirlos → [[lambda-concurrency]].

### Handler, event y context

- El handler se configura como `archivo.función` (`lambda_function.lambda_handler`). Si no coincide → `Runtime.HandlerNotFound`.
- **`event`**: los datos de la invocación; su forma depende de quién invoca (S3, API Gateway, SQS…).
- **`context`**: `aws_request_id`, `function_name`, `memory_limit_in_mb` y **`get_remaining_time_in_millis()`**, útil para cortar antes del timeout.

### Límites de memoria

| Recurso | Límite |
|---|---|
| **Memoria** | 128 MB – 10.240 MB; **la CPU escala con la memoria** (1.769 MB ≈ 1 vCPU) |
| **Timeout** | Default **3 s**, máximo **900 s (15 min)** |
| **`/tmp`** | 512 MB (default) – 10.240 MB |
| **Variables de entorno** | **4 KB** en total |
| **Paquete .zip** | 50 MB comprimido (subida directa) / **250 MB** descomprimido con layers |
| **Container image** | **10 GB** |
| **Layers** | **5** por función |
| **Payload síncrono** | **6 MB** (request y response) |
| **Payload asíncrono** | **256 KB** (AWS anunció 1 MB en 2025; el clásico de examen es 256 KB) |
| **Concurrencia por región** | **1.000** ([[soft-limit\|soft limit]]) |

> **¿Más CPU? → subir la memoria.** No hay ajuste de CPU separado.

### Environment variables

- Pares clave/valor ligados a la **versión**: editables en `$LATEST`, **congeladas al publicar** una versión.
- Se leen como variables del sistema operativo (`os.environ['ENV']`). Uso típico: cambiar comportamiento por entorno (`ENV=PROD`).
- **Cifradas en reposo siempre** con KMS (clave de Lambda por defecto, o una customer managed key).
- Los **encryption helpers** cifran del lado del cliente, así el valor no se ve en la consola. El código descifra con `kms:Decrypt`, una vez, en el init.
- **Reservadas:** `AWS_REGION`, `AWS_LAMBDA_FUNCTION_NAME`, `AWS_LAMBDA_FUNCTION_VERSION`, `AWS_LAMBDA_FUNCTION_MEMORY_SIZE`, `_HANDLER` y las credenciales temporales del [[execution-role|execution role]].

> **Secretos de verdad** (passwords, API keys) → [[SecretsManager]] o [[SSMParameterStore]], no variables de entorno. La **AWS Parameters and Secrets Lambda Extension** (una layer) los cachea localmente.

### Monitoring, logging y tracing

**Métricas** ([[CloudWatch]], namespace Lambda):

- **Dimensiones:** Function name, Resource (alias/versión), **Executed version** (comparar las dos versiones de un weighted alias) y All functions.

| Métrica | Qué indica |
|---|---|
| Invocations · Errors · Duration · ConcurrentExecutions | Lo básico |
| **Throttles** | Rechazos por falta de concurrencia (**no cuentan como Errors**) |
| **IteratorAge** | Kinesis/DynamoDB Streams: si sube, la función se atrasa respecto del stream |
| DeadLetterErrors · DestinationDeliveryFailures | Fallas al entregar eventos fallidos |
| ProvisionedConcurrencySpilloverInvocations | Invocaciones que no entraron en la provisioned concurrency (cold start) |
| AsyncEventAge · AsyncEventsDropped | Espera y descartes en la cola interna async |

- Métricas del SO → **CloudWatch Lambda Insights** (extension).
- Métricas propias sin `PutMetricData` → **Embedded Metric Format (EMF)**, un log JSON del que CloudWatch extrae la métrica ([[custom-metric]]).

**Logs** ([[CloudWatchLogs]]):

- Va todo lo que sale por **stdout/stderr**, a un log group `/aws/lambda/<función>`, con streams `YYYY/MM/DD/[$LATEST|versión]…`.
- Al final de cada invocación queda una línea **REPORT**: Duration, Billed Duration, Memory Size, Max Memory Used y **Init Duration** (solo en cold starts).
- **Advanced logging controls** (fines de 2023): formato JSON, filtro por nivel, log group propio.
- Los log groups **no vencen** por defecto: configurá retención.

**Tracing** ([[XRay]]):

- Se activa con **active tracing**: `aws lambda update-function-configuration --function-name f --tracing-config Mode=Active`.
- Lambda corre el daemon por vos; el execution role necesita **`AWSXRayDaemonWriteAccess`**.
- Variables: `_X_AMZN_TRACE_ID`, `AWS_XRAY_DAEMON_ADDRESS`, `AWS_XRAY_CONTEXT_MISSING`.
- Para filtrar trazas → **annotations**.

![[Pasted image 20261018153810.png]]

### Layers

- Un **.zip con bibliotecas, un custom runtime u otras dependencias**, compartido entre funciones.
- Se extrae en **`/opt`**: el código de cada función queda chico y la layer se reutiliza.
- **5 por función**; el total descomprimido (función + layers) no puede pasar de **250 MB**.
- Las bibliotecas van en una carpeta por runtime (`python/` → `/opt/python`, `nodejs/node_modules/`).
- **Versionadas e inmutables**: la función referencia una versión concreta.
- Se comparten con otras cuentas con `add-layer-version-permission`.
- **Custom runtime**: runtime `provided.al2023` + un ejecutable `bootstrap` (puede venir en una layer).

> Ojo: `update-function-configuration --layers` **reemplaza la lista completa** de layers.

![[Pasted image 20261018170738.png]]

### Container images

Forma **alternativa de empaquetar** para orgs con CI/CD basado en containers ([[containers]]).

- La imagen (hasta **10 GB**) vive en **[[ECR]]**, no en Docker Hub directo, y tiene que incluir el **runtime interface client**, que implementa la Lambda Runtime API. Las imágenes base de AWS ya lo traen.
- Para **pruebas locales**: el **Runtime Interface Emulator (RIE)** en la imagen local, o `sam local invoke`.
- **No admiten layers** (todo va en la imagen). La arquitectura (x86_64/arm64) tiene que coincidir.
- Se actualiza con `update-function-code --image-uri`.

![[Pasted image 20261018174652.png]]

### Detrás de un ALB, API Gateway o Function URL

El **ALB invoca la función de forma síncrona**. Traduce el request HTTP a un **event JSON** (`requestContext`, `httpMethod`, `path`, `queryStringParameters`, `headers`, `body`, `isBase64Encoded`) y traduce la respuesta JSON de la función (`statusCode`, `headers`, `body`…) de vuelta a HTTP. El cliente no se entera.

- **Multi-value headers** (atributo `lambda.multi_value_headers.enabled` del target group):
  - Desactivados: la función recibe **solo el último valor** de una clave repetida.
  - Activados: recibe un **array** en `multiValueQueryStringParameters` / `multiValueHeaders`, y la respuesta también tiene que usar `multiValueHeaders`.
- Una función por target group de Lambda.
- Health checks **apagados** por defecto; si se activan, cuentan como invocaciones.
- Hasta **1 MB** de request/response.
- Hace falta una **resource policy** para `elasticloadbalancing.amazonaws.com` (la consola la agrega).

| Aspecto | **ALB** | **API Gateway** |
|---|---|---|
| Autenticación | Cognito u OIDC en el listener | IAM, Cognito, Lambda authorizers, API keys |
| Control de tráfico | Sin throttling ni usage plans | Throttling, usage plans, cuotas |
| Caché | No | Sí (REST APIs) |
| Otras funciones | Mezclar targets Lambda, EC2 y containers | Transformación, validación, WebSockets, stages |
| Timeout | El de la función (hasta 15 min) | 29 s por defecto en REST |

**Function URLs**: un endpoint HTTPS dedicado a una función (o alias), con auth `AWS_IAM` ([[sigv4|SigV4]]) o `NONE`, controlado por resource policy (`lambda:InvokeFunctionUrl`) y con CORS. Es la forma más simple de exponer una función, ideal para webhooks.

![[Pasted image 20261018180740.png]]

### Otros puntos

- **Bucles recursivos**: una función que escribe en el **mismo bucket** que la dispara se invoca sin fin. Usá otro bucket o prefijo. **Recursive loop detection** corta el bucle después de unas **16 invocaciones** del mismo evento: cubre SQS, SNS, Lambda, S3 (desde oct. 2024) y buses custom de EventBridge, pero **no DynamoDB**. Si el bucle es intencional, se habilita con `PutFunctionRecursionConfig`.
- **Orquestar** varias funciones con pasos, esperas y reintentos → **[[StepFunctions|Step Functions]]**, no Lambdas que se llaman entre sí (cada una sigue limitada a 15 min y no comparte estado).
- **Usos comunes** (la lista del curso): backends serverless (**S3 + API Gateway + Lambda**), procesamiento de archivos con S3 events (marca de agua), triggers de base de datos (DynamoDB Streams), **cron serverless** con EventBridge, y streaming en tiempo real con [[Kinesis]].

## Integración con otros servicios

- [[S3]] — S3 events (async; requiere **resource policy**); ojo con los bucles.
- [[EventBridge]] — reglas y **schedules** (la demo del curso invoca cada 2 minutos).
- [[CloudFront]] — Lambda@Edge ([[cloudfront-functions-vs-lambda-edge]]).
- [[EFS]] — storage persistente/compartido montado en `/mnt/…` ([[lambda-in-vpc]]).
- [[RDS]] / [[Aurora]] — RDS Proxy o Data API.
- [[ECR]] — container images.
- [[CodeDeploy]] / [[SAM]] — traffic shifting de aliases.
- [[wiki/services/CloudFormation]] — custom resources.
- [[APIGateway]] — el frente HTTP más común (AWS_PROXY, invocación síncrona); formato exacto de respuesta y 502 → [[api-gateway-integrations]]; aliases por stage → [[api-gateway-stages-and-deployments]].
- [[DynamoDB]] — triggers por **DynamoDB Streams** ([[event-source-mapping]]) → [[dynamodb-streams]].
- [[Athena]] — los connectors de Federated Query corren en Lambda.
- [[SQS]] / [[Kinesis]] — consumo en lotes por **event source mapping** ([[lambda-invocation-models]]).
- [[SNS]] — subscriber (asíncrono, resource policy) y destino/DLQ de invocaciones asíncronas.
- [[StepFunctions]] — el Task más común de una state machine.
- [[Cognito]] — los **Lambda triggers** del user pool (sincrónicos, 5 s de timeout).

## Gotchas y trampas del examen

| Si la pregunta dice… | La respuesta es… |
|---|---|
| "Tarda mucho al principio o en ráfagas" | Cold starts: provisioned concurrency (o SnapStart) + init fuera del handler ([[lambda-concurrency]]) |
| "Necesito más CPU" | **Subir la memoria** |
| "Corta a los 3 segundos" | Subir el **timeout** (máx. 15 min); más que eso → Step Functions, ECS o Batch |
| "No aparecen los logs" | Al execution role le falta **AWSLambdaBasicExecutionRole** (`logs:CreateLogGroup/CreateLogStream/PutLogEvents`) |
| "Filtrar trazas por ID de cliente" | **Annotation** |
| "Compartir bibliotecas entre funciones" | **Layers** |
| "Dependencias de varios GB o pipeline de containers" | **Container image en ECR** |
| "Exponer por HTTPS lo más simple, sin API Gateway" | **Function URL** |
| "Secretos para la función" | Secrets Manager / Parameter Store (+ la extension), no env vars en texto plano |
| "Throttles subiendo pero Errors no" | Throttles **no cuentan como Errors**: mirar la métrica Throttles |
| "IteratorAge creciendo" | La función no da abasto con el stream: más paralelismo (parallelization factor) o menos duración |
| "El enunciado dice Docker" | **No es Lambda**: ECS/EKS (salvo que hable de *container images* para Lambda) |
| "Proceso de más de 15 minutos o con muchos pasos" | **Step Functions** (no encadenar Lambdas) |
| "Bucle infinito S3 → Lambda → mismo bucket" | Otro bucket o prefijo; la recursive loop detection lo corta a las ~16 vueltas |

## Demos del curso

- [Uso general de Lambda](https://learn.cantrill.io/courses/1101194/lectures/30176082)
- [Environment variables](https://learn.cantrill.io/courses/1101194/lectures/28014605)
- [Monitoring, logging and tracing](https://learn.cantrill.io/courses/1101194/lectures/28014607)
- [Lambda layers](https://learn.cantrill.io/courses/1101194/lectures/28014613)
- Aliases y versiones, y Lambda en VPC con EFS → ver [[lambda-versions-and-aliases]] y [[lambda-in-vpc]]

> 📖 Lectura profunda: [[14.00 Lambda en profundidad — Índice|Módulo 14 completo (14.01–14.11)]] · [[19.02 Lambda — Fundamentos y límites]] · [[19.05 Lambda — Logging y observabilidad]] · la serie Lambda in-depth completa en [[19.00 Application Services, Event-Driven y Serverless — Índice|el módulo 19 (19.02–19.09)]]

## Ver también

[[lambda-invocation-models]] · [[lambda-concurrency]] · [[lambda-versions-and-aliases]] · [[lambda-in-vpc]] · [[execution-role-vs-resource-policy]] · [[SAM]] · [[APIGateway]] · [[dynamodb-streams]] · [[StepFunctions]] · [[event-driven-architecture]] · [[serverless]] · [[dva-development]]
