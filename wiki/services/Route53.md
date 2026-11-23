---
title: Route 53
category: service
tags: [route53, dns, hosted-zones, records, ttl, dominios, health-checks, routing-policies]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.14 Route 53 (R53) — Fundamentos.md", "raw/notas curso mejorado/01 Fundamentos de AWS/01.15 DNS Record Types.md", "raw/doc oficial/Supported DNS record types - Amazon Route 53.md", "raw/doc oficial/Choosing between alias and non-alias records - Amazon Route 53.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.01 R53 Hosted Zones.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.02 R53 Public Hosted Zones.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.03 R53 Private Hosted Zones.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.06 Route 53 Health Checks.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.13 Interoperability.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md"]
updated: 2026-10-18
---

# Route 53

> **Hub.** Esta página cubre el servicio, las hosted zones, los records, los health checks y el registro de dominios. Las **8 routing policies** viven en [[route53-routing-policies]], y la decisión alias vs CNAME en [[alias-vs-cname]].

## ¿Qué es?

El **DNS administrado** de AWS: registra dominios y hospeda **zone files** en name servers gestionados. Es de los pocos servicios **globales con una única base de datos** → **[[globally-resilient]]**: sus name servers están repartidos por el mundo con los mismos datos, así que pueden caerse regiones enteras y sigue respondiendo. Es el único servicio AWS con **[[sla|SLA]] del 100%** (si el DNS se cae, no importa cuán resiliente sea el resto).

## Casos de uso

- Registrar dominios (R53 como **[[registrar]]** ante el **[[registry]]** de cada TLD).
- Resolver nombres hacia recursos AWS (ELB, [[CloudFront]], [[S3]] websites) con alias records.
- DNS interno privado para VPCs (private hosted zones) y DNS híbrido con on-premises.
- Enrutamiento inteligente: failover activo-pasivo, reparto ponderado, menor latencia, por ubicación ([[route53-routing-policies]]).

## Características clave

### Registro de un dominio (flujo)

1. R53 consulta al **registry** del TLD (ej: PIR para `.org`) por disponibilidad y cobra la registration fee (anual o cada 3 años).
2. Crea el **zone file** y lo hospeda en **4 managed name servers** (eso es el *domain hosting*).
3. El registry agrega **NS records** en la zone del TLD apuntando a esos name servers → **delegación**: pasan a ser **autoritativos** para el dominio.

![[Pasted image 20260627165735.png]]

> **Registry vs. Registrar vs. Registrant** (el examen los usa para confundir):
> - **[[registry|Registry]]**: administra un TLD y su base maestra (PIR para `.org`, Verisign para `.com`).
> - **[[registrar|Registrar]]**: la empresa donde **comprás** el dominio y habla con el registry (R53 actúa como registrar).
> - **Registrant**: **vos**, el dueño.

### Registrar y DNS hosting: dos trabajos separados

Al registrar con R53 hace **dos cosas a la vez**, pero son funciones distintas y se pueden usar por separado *(curso, [[13.13 Interoperability]])*:

| Escenario | Quién registra | Quién hospeda la zona | Comentario |
|---|---|---|---|
| **Both roles** (default) | R53 | R53 (public hosted zone) | Pagás el registro + cuota mensual de la zona |
| **Registrar only** | R53 | Externo (ej. Hover) | Pasos manuales: creás la zona afuera y le pasás los NS a R53. El instructor la considera la peor opción: el valor de R53 está en el hosting |
| **Hosting only** | Externo (GoDaddy, Hover) | R53 | Muy común (acuerdos comerciales, dominios históricos): creás la public hosted zone en R53 y **cambiás los NS en el registrar externo** |

> **Migrar los NS lleva tiempo:** los NS records en el TLD también tienen [[ttl|TTL]] (a menudo hasta **48 h**). Planificar la migración y bajar el TTL antes.

### Hosted Zones

Una **hosted zone** es la base DNS de un dominio dentro de R53. Se crea sola al registrar, o a mano si el dominio está en otro lado. **Costo mensual por zona + tarifa por query.** Aloja records (`A`, `AAAA`, `MX`, `NS`, `TXT`…).

| | **Public hosted zone** | **Private hosted zone** |
|---|---|---|
| Accesible desde | Internet **y** VPCs (vía Route 53 Resolver) | Solo las **VPCs asociadas** |
| Name servers | 4 públicos asignados por R53 | — |
| Cómo se llega | *Walking the tree*: root → TLD → NS de R53 | Resolver de la VPC (**VPC +2 address**) |
| Asociar otras cuentas | — | VPCs de otras cuentas solo por **CLI/API** |
| Requisito | Delegar los NS del dominio | `enableDnsSupport` + `enableDnsHostnames` en la VPC |

![[Pasted image 20261011173056.png]]

**[[split-horizon-dns|Split-view (split-horizon)]]**: una zona **pública y una privada con el mismo nombre**. Desde internet se ve la pública; desde las VPCs asociadas, la privada, que suele ser un **superset** con los registros sensibles (ej. `accounting` solo interno). Mismo dominio, distinto set de registros según quién pregunta.

![[Pasted image 20261011183538.png]]

**DNS híbrido** con **Route 53 Resolver endpoints**: un **inbound** endpoint deja que el DNS on-premises resuelva las private hosted zones; un **outbound** endpoint (con forwarding rules) deja que las VPCs resuelvan dominios on-premises.

### Tipos de record DNS

| Tipo | Mapea | Nota de examen |
|---|---|---|
| **NS** | Delegación de zona | Cómo `.com` apunta a los NS de `amazon.com` |
| **A / AAAA** | Host → IPv4 / IPv6 | Se suelen crear ambos |
| **CNAME** | Host → host (alias) | ❌ no apunta a IP, ❌ prohibido en el **apex** |
| **MX** | Correo del dominio | Priority: menor = más prioritario; valor sin punto final = host de la misma zone |
| **TXT** | Texto arbitrario | Probar propiedad del dominio; SPF/DKIM/DMARC (el record type **SPF está deprecado** — se usa TXT) |
| **CAA** | Qué CAs pueden emitir certs | Del clipping oficial — cae en SAA |
| **SOA** | Autoridad de la zona | R53 lo crea automáticamente junto con los NS |
| **PTR** | IP → nombre (reverse DNS) | El inverso del A record |
| **SRV** | Descubrir servicios (priority/weight/port + host) | Usado por protocolos como SIP/LDAP |

**Trío anti-spam (todos TXT):** **SPF** (qué servidores pueden enviar mail del dominio) · **DKIM** (firma criptográfica que prueba no-alteración) · **DMARC** (qué hacer con los que fallan + a dónde reportar). Casi obligatorio al usar **Amazon SES**. **MX [[failover]]:** varios MX con prioridades escalonadas (10/20/30); menor número = mayor prioridad; mismo número = reparto de carga. El destino de un MX debe resolver a un **A record**, nunca a una IP ni CNAME.

### TTL y caching

- [[ttl|TTL]] en segundos = cuánto puede **cachearse** un record.
- Respuesta **authoritative** (del name server de la zone) vs. **non-authoritative** (cache del resolver).
- Tip práctico: **bajar el TTL con anticipación** (días antes, para que expire el TTL viejo) antes de migrar; tras estabilizar, **volver a subirlo**. TTL bajo (60 s) también en registros de **failover de DR**.
- Trade-off: TTL alto = menos consultas/más barato pero cambios lentos; TTL bajo = cambios casi inmediatos pero más consultas/costo. Explica el clásico *"cambié el registro y sigo viendo la IP vieja"*.

![[Pasted image 20260627180030.png]]

### ALIAS records (exclusivos de R53)

- Funcionan **en el [[zone-apex|apex]]** (donde el CNAME está prohibido).
- Apuntan directo a recursos AWS: ELB, CloudFront, S3 website, [[APIGateway|API Gateway]], VPC interface endpoints, [[ElasticBeanstalk|Elastic Beanstalk]], Global Accelerator, AppSync, otro record de la misma hosted zone. **No** al DNS de una instancia EC2.
- **Gratis** hacia recursos AWS (los CNAME se cobran); no permiten TTL custom.
- **Evaluate Target Health**: el alias hereda la salud del recurso (ej. los targets de un ELB) sin health check aparte.
- Ver [[alias-vs-cname]].

### Health checks

Existen **separados** de los records (se crean y configuran aparte) y los records los **usan** para decidir qué devolver. Los hace una **flota global de health checkers** → si chequeás algo público, **permití su tráfico** (bloquearlos genera falsas alarmas). Sirven para cualquier cosa con IP pública, no solo AWS.

- **Intervalo:** 30 s por defecto, **10 s** con costo extra.
- **Healthy** si **≥ 18%** de los checkers lo reportan sano. Un record unhealthy, en general, **no se devuelve**.

| Forma de chequeo | Qué exige |
|---|---|
| **TCP** | Conexión en **10 s** |
| **HTTP/HTTPS** | TCP en **4 s** + código **2xx/3xx** en **2 s** |
| **HTTP/HTTPS + string matching** | Lo anterior + el string en los **primeros 5120 bytes** del body |

| Tipo de check | Qué evalúa |
|---|---|
| **Endpoint** | Un endpoint real (IP o dominio) |
| **CloudWatch Alarm** | El estado de una alarma de [[CloudWatch]] → la vía para recursos **privados** |
| **Calculated** (*check of checks*) | Hasta **256** checks hijos con AND / OR / "al menos X sanos" |

El estado de cada health check se publica como **métrica en CloudWatch** → alarmas y notificaciones [[SNS]].

![[Pasted image 20261012001121.png]]

### Routing policies

Cada record usa una routing policy: **Simple** (única sin health checks), **Failover**, **Multi-value**, **Weighted**, **Latency**, **Geolocation**, **Geoproximity** e **IP-based**. Detalle, tabla de decisión y trampas → [[route53-routing-policies]].

## Integración con otros servicios

- [[S3]] — alias hacia website endpoints (bucket = nombre del dominio); bucket como secundario de un failover.
- [[CloudFront]] — alias tipo A hacia distribuciones; validación DNS de certificados de [[ACM]].
- [[VPC]] — private hosted zones, Resolver en la VPC +2, atributos DNS.
- [[CloudWatch]] — health checks basados en alarmas y métricas de estado.

## Gotchas y trampas del examen

- "Apuntar `midominio.com` (apex) a un ELB/CloudFront/S3" → **ALIAS** tipo A, nunca CNAME.
- CNAME a una dirección IP → inválido; eso es un A record.
- Un CNAME en un nombre **bloquea cualquier otro record** con ese mismo nombre (limitación del estándar DNS). **Por eso** está prohibido en el apex: el apex lleva obligatoriamente **SOA y NS**, y el CNAME no puede convivir con ellos. Además agrega una consulta extra (resolver el alias y después el destino).
- PTR (reverse DNS) para una **[[elastic-ip|Elastic IP]]** → se pide a AWS por soporte/formulario; no se crea en una hosted zone propia.
- MX con valor terminado en punto = FQDN absoluto; sin punto = relativo a la zone.
- R53 = globally resilient; buen candidato en escenarios de failover DNS multi-region.
- "Health check de un recurso en una **subnet privada**" → health check basado en **CloudWatch Alarm** (los checkers están en internet).
- "Las instancias no resuelven los registros de la private hosted zone" → faltan `enableDnsSupport` / `enableDnsHostnames`, o la VPC no está **asociada**.
- "Mismo dominio, distintos registros para empleados y público" → **split-view**.
- "El DNS on-premises tiene que resolver la private hosted zone" → **Resolver inbound endpoint**.
- "Cambié los NS y todavía no propagó" → TTL de los NS en el TLD (hasta 48 h).

## Demos del curso

- [Registering a Domain with Route53](https://learn.cantrill.io/courses/1101194/lectures/25301533)
- [Health checks](https://learn.cantrill.io/courses/1101194/lectures/27832823)
- Using R53 and failover routing: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/27876488) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/30416859)

> 📖 Lectura profunda: [[01.14 Route 53 (R53) — Fundamentos]] · [[01.15 DNS Record Types]] · [[13.01 R53 Hosted Zones]] · [[13.02 R53 Public Hosted Zones]] · [[13.03 R53 Private Hosted Zones]] · [[13.06 Route 53 Health Checks]] · [[13.13 Interoperability]]

## Ver también

[[route53-routing-policies]] · [[alias-vs-cname]] · [[CloudFront]] · [[split-horizon-dns]] · [[zone-apex]]
