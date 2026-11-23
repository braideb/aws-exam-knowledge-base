---
title: CloudFront
category: service
tags: [cloudfront, cdn, edge, oac, signed-urls, https, sni, lambda-edge]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/doc oficial/Restrict access to an Amazon S3 origin.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.14 CloudFront Architecture.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.15 CloudFront Behaviours.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.17 CloudFront and SSL-TLS.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.18 Origin Types and Architecture.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.20 Security - OAI y Custom Origins.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.22 Geo Restriction.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.23 Field Level Encryption.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.24 Lambda@Edge.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md"]
updated: 2026-10-18
---

# CloudFront

> **Hub.** El mapa del servicio. Los clusters densos tienen página propia:
> - [[cloudfront-caching]]: TTL, invalidations, cache key y policies.
> - [[signed-urls-vs-signed-cookies]]: contenido privado.
> - [[cloudfront-functions-vs-lambda-edge]]: lógica en el edge.
> - [[ACM]]: certificados.

## ¿Qué es?

El **CDN** de AWS: cachea y sirve contenido desde las **[[edge-location|edge locations]]** ([[global-infrastructure]]) cerca de los usuarios. Ataca dos problemas de servir todo desde una región lejana: **latencia alta** y **baja velocidad de transferencia**. Además evita transferir globalmente lo mismo cada vez. Servicio **global** (sus eventos de API se registran en `us-east-1` — ver [[CloudTrail]]).

## Casos de uso

- Acelerar la entrega de contenido estático/dinámico a usuarios globales.
- Dar **HTTPS y dominio propio** a un sitio estático en [[S3]] (los website endpoints de S3 son solo HTTP).
- Distribuir **contenido privado** a escala (signed URLs/cookies).
- Restringir por país, cifrar campos sensibles en el edge, ejecutar lógica liviana cerca del usuario.

## Características clave

### Términos y arquitectura

| Término | Qué es |
|---|---|
| **Origin** | Dónde vive el contenido original: **S3 origin** o **custom origin** (cualquier servidor HTTP con IPv4 pública) |
| **Distribution** | La **unidad de configuración**; se despliega a la red. Dominio `dxxxx.cloudfront.net` + **alternate domain names** opcionales |
| **Edge location** | Donde se cachea (400+); ~90% storage; **no** podés lanzar EC2 ahí |
| **Regional edge cache** | Caché más grande, compartida por varias edge locations de una zona; guarda también lo menos pedido |
| **Behaviour** | Sub-configuración por **path pattern** dentro de la distribution |

Flujo: edge location → (**miss**) → regional edge cache → (**miss**) → **origin fetch**. Lo que trae uno queda cacheado para el siguiente usuario de la zona. Un **hit** en el edge es lo ideal: menos latencia y menos carga en el origin.

![[Pasted image 20261012155953.png]]

> **CloudFront es para descargas.** Las **subidas van directo al origin** y no se cachean. Puede **reenviar** PUT/POST/PATCH/DELETE si el behaviour lo permite (allowed HTTP methods), pero solo **cachea GET, HEAD y (opcional) OPTIONS**. Para **acelerar subidas** a S3 desde lejos → **S3 Transfer Acceleration**.

Opciones de la distribution que aparecen en preguntas:

- **Price classes** (All / 200 / 100): limitan qué edge locations se usan. Bajan costo a cambio de más latencia en algunas zonas.
- **AWS WAF**: reglas a nivel distribution.
- **Shield Standard**: incluido, contra DDoS.

### Behaviours

La configuración importante **no vive en la distribution sino en los behaviours**. Los origins se enlazan a behaviours, no a la distribution. Toda distribution tiene un **default behaviour** (`*`), y podés agregar behaviours más específicos (ej. `img/*`), que **tienen prioridad**. Por behaviour se configuran origins y origin groups, [[ttl|TTL]], viewer protocol policy y **acceso restringido** (público o privado).

Hoy el caching se gobierna con policies adjuntas al behaviour: **cache policy**, **origin request policy** y **response headers policy** → [[cloudfront-caching]].

![[Pasted image 20261012160857.png]]

### Origins y origin architecture

| | **S3 origin** | **Custom origin** |
|---|---|---|
| Qué es | REST endpoint del bucket | ALB, EC2, [[APIGateway\|API Gateway]], servidor on-premises… **y el S3 website endpoint** |
| Certificado hacia el origin | S3 lo maneja nativo | Público y válido (ALB: puede ser de ACM; EC2/on-prem: **manual**, no ACM) |
| Protección del origin | **OAC** (u OAI legacy) + bucket policy | **Custom header** secreto y/o **firewall por IP** de CloudFront |
| Opciones extra | — | Origin protocol policy (HTTP only / HTTPS only / **match viewer**), puertos, TLS mínimo, timeouts |

Patrones de arquitectura:

- **Varios origins por path**: `/images/*` → S3, `/api/*` → ALB, con un behaviour por origin.
- **Origin groups**: primario + secundario con **[[failover|origin failover]]**. Se dispara ante códigos configurables (500, 502, 503, 504, 403, 404), errores de conexión o timeout. Solo aplica a **GET/HEAD/OPTIONS**.
- **Origin Shield**: capa de caché centralizada extra en una región cercana al origin. Mejora el [[cache-hit-ratio|cache hit ratio]] y protege origins de poca capacidad.

### Proteger el origin (que nadie saltee CloudFront)

**Origin Access Control (OAC)**: para que el bucket S3 de origen **no sea público** pero CloudFront sí pueda leerlo.

1. El bucket queda privado (Block Public Access on).
2. Se crea un **OAC** en la distribución.
3. La bucket policy permite al [[principal]] de CloudFront (`cloudfront.amazonaws.com`) con condición `AWS:SourceArn` = el ARN de la distribución (evita el [[confused-deputy|confused deputy]]).

> **OAC** es el mecanismo actual; **OAI** es el legacy que aparece en material viejo. Una OAI es una identidad virtual que "adoptan" las edge locations; la bucket policy le da allow explícito y el resto queda en [[implicit-deny]]. Diferencias que caen en el examen: solo OAC soporta **PUT/DELETE dinámicos**, **SSE-KMS** y todas las regiones (incluidas opt-in). Si el origen usa SSE-KMS, la **key policy** debe permitir a `cloudfront.amazonaws.com` (`kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKey*`) con condición `AWS:SourceArn` = ARN de la distribución (ver [[s3-encryption]]).
>
> Gotcha: un **S3 website endpoint no puede usar OAC ni OAI** — CloudFront lo trata como custom origin (el website endpoint es HTTP puro y anónimo). OAC solo aplica al REST endpoint del bucket.

**Custom origins** tienen dos caminos:

- **Custom headers**: CloudFront inyecta un header secreto y el origin rechaza lo que no lo traiga. Todo el camino va por HTTPS para que nadie lo vea. Se implementa típicamente con una regla del listener del ALB o con WAF.
- **Firewall por IP**: permitir solo los rangos publicados de CloudFront (`IP_RANGES`). En un SG, mejor la [[prefix-list]] administrada `com.amazonaws.global.cloudfront.origin-facing`.

![[Pasted image 20261014235344.png]]

### HTTPS, certificados y SNI

- La distribution trae un certificado `*.cloudfront.net`; para un **alternate domain name** necesitás un certificado que coincida **aunque no uses HTTPS** (prueba de que controlás el dominio).
- **El certificado de [[ACM]] para CloudFront va siempre en `us-east-1`.**
- **Viewer protocol policy** (por behaviour): *HTTP and HTTPS*, *Redirect HTTP to HTTPS* o *HTTPS only*.
- Hay **dos conexiones**: viewer ↔ edge (*viewer protocol*) y edge ↔ origin (*origin protocol*). **Ambas exigen certificados públicos válidos**; **nada de self-signed** (ver [[certificate-authority]]).
- **[[sni|SNI]]** permite varios sitios HTTPS por IP. En CloudFront, **SNI es gratis**; la **IP dedicada** por edge location, para navegadores viejos sin SNI, cuesta ~**USD 600/mes por distribution**.
- La **security policy** fija la versión mínima de TLS y los ciphers del lado del viewer (ej. `TLSv1.2_2021`).

![[Pasted image 20261012204716.png]]

### Contenido privado

Un behaviour se vuelve **privado** al asignarle un **signer**. Desde entonces solo acepta requests con **signed URL** o **signed cookie**.

- **Forma vieja: trusted signers.** CloudFront key creada por el **root user**. Si ves el término, es un behaviour privado.
- **Forma nueva y preferida: trusted key groups.** Se administran por API, sin root, y admiten varias public keys.

Cuándo URL y cuándo cookie, y el contraste con las presigned URLs de S3 → [[signed-urls-vs-signed-cookies]].

### Geo Restriction

| | **CloudFront Geo Restriction** | **3rd party geolocation** |
|---|---|---|
| Criterio | **Solo país** (allow list o block list), base GeoIP ~99,8% | **Cualquier cosa**: usuario, login, licencias, navegador |
| Alcance | **Toda la distribution** | Lo que defina tu app |
| Requisitos | Ninguno | App server + **distribution privada** + **signed URLs/cookies** |
| Respuesta si no pasa | **403** (reemplazable por custom error page) | 403 |

Para restringir solo algunos paths por país → regla **geo match de AWS WAF**.

### Field-Level Encryption

Además del túnel HTTPS, la edge location **cifra campos específicos** de un formulario con una **public key**. Esos campos viajan cifrados hasta el origin y la base, y solo quien tenga la **private key** los lee. Es control separado para PII, datos de tarjeta o salud, porque con HTTPS solo el servidor web ve todo en texto plano.

- Hasta **10 campos**.
- Solicitudes **POST**.
- Requiere **HTTPS** viewer ↔ CloudFront.
- La public key va en un **field-level encryption profile**.

![[Pasted image 20261015230815.png]]

### Lógica en el edge

**Lambda@Edge** corre funciones en 4 puntos: viewer request/response y origin request/response. **CloudFront Functions** son más livianas: solo viewer request/response, JavaScript, menos de 1 ms. Límites, casos de uso y despliegue → [[cloudfront-functions-vs-lambda-edge]].

## Integración con otros servicios

- [[S3]] — origen típico; OAC para mantenerlo privado; website endpoint = custom origin.
- [[Route53]] — **alias tipo A** hacia la distribución (funciona en el apex).
- [[ACM]] — certificados TLS para dominio propio (en `us-east-1`).
- [[Lambda]] — Lambda@Edge; también como backend detrás de API Gateway en arquitecturas con signed cookies.
- [[SecretsManager]] — guardar la private key con la que la app firma URLs/cookies.
- [[CloudWatch]] — métrica `CacheHitRate`.

## Gotchas y trampas del examen

- "Sitio S3 con HTTPS y dominio custom" → **S3 + CloudFront + ACM (us-east-1) + Route53 alias** (S3 website solo hace HTTP).
- "El bucket no debe ser público pero el sitio sí" → **OAC** + bucket policy (OAI si la opción es la legacy).
- No confundir CloudFront (CDN, cachea) con S3 Transfer Acceleration (acelera **subidas**, no cachea).
- "El certificado no aparece al configurar CloudFront" → crearlo o importarlo en **us-east-1**.
- "Certificado autofirmado en el origin" → **no funciona**; si el certificado del origin es inválido, vencido, autofirmado o no coincide → **502 Bad Gateway**.
- "403 contra un S3 origin" → bucket policy sin permiso para OAC/OAI, o el objeto no existe (sin `s3:ListBucket`, S3 devuelve 403 en vez de 404).
- "Soportar navegadores muy viejos con HTTPS y certificado propio" → **IP dedicada** (paga); si no, **SNI** gratis.
- "Bloquear por país" → geo restriction si es la **CDN**; geolocation routing si es **DNS** ([[route53-routing-policies]]).
- "Cifrar el número de tarjeta para que solo un componente lo lea" → **field-level encryption**.
- "Usuarios ven la versión vieja tras el deploy" → invalidation o nombres versionados ([[cloudfront-caching]]).

## Demos del curso

- [Behaviours](https://learn.cantrill.io/courses/1101194/lectures/27887477) *(muy recomendable)*
- [Origin types and origin architecture](https://learn.cantrill.io/courses/1101194/lectures/27887480)
- Adding a CDN to a static website: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/27887481) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/27887482)
- [Adding an alternate CNAME and SSL](https://learn.cantrill.io/courses/1101194/lectures/29963892)
- [Using Origin Access Control (OAC)](https://learn.cantrill.io/courses/1101194/lectures/27887490)

> 📖 Lectura profunda: [[13.00 R53 y CloudFront — Índice|Módulo 13, parte CloudFront (13.14–13.25)]]

## Ver también

[[cloudfront-caching]] · [[signed-urls-vs-signed-cookies]] · [[cloudfront-functions-vs-lambda-edge]] · [[ACM]] · [[Route53]] · [[edge-location]]
