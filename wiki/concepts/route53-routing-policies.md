---
title: Route 53 Routing Policies
category: concept
tags: [route53, dns, routing, health-checks, failover, weighted, latency, geolocation]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.05 Simple Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.06 Route 53 Health Checks.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.07 Failover Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.08 Multi Value Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.09 Weighted Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.10 Latency Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.11 Geolocation Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.12 Geoproximity Routing.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md"]
updated: 2026-10-18
---

# Route 53 Routing Policies

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 13); no hay clippings de routing policies en `raw/doc oficial/`. IP-based routing y el dato de Traffic Flow vienen de los agregados DVA de las notas.

## Definición

La **routing policy** de un record define **qué valor(es) devuelve [[Route53]]** cuando alguien consulta ese nombre. Salvo **Simple**, todas permiten varios records con el mismo nombre y se combinan con **health checks** (ver [[Route53]] → *Health checks*) para no devolver destinos caídos.

## Cómo aplica en AWS

### Las 8 policies

| Policy | ¿Health checks? | Cómo decide | Cuándo usarla |
|---|---|---|---|
| **Simple** | ❌ **No** (la única) | Un record por nombre con **varios valores**; devuelve **todos** en orden aleatorio, el cliente elige | Un solo recurso, sin chequeo de salud |
| **Failover** | ✅ (obligatorio en el primario) | Primary mientras esté healthy; si falla, **secondary** | **Activo-pasivo** |
| **Multi-value** | ✅ por record | Hasta **8 records healthy**; si hay más, 8 al azar | Varios recursos que atienden todo; activo-activo a nivel DNS |
| **Weighted** | ✅ | Cada record sale según **peso / peso total** | Repartir por porcentajes: canary, blue/green, probar versiones |
| **Latency** | ✅ | Menor **latencia estimada** usuario → region (1 record por region) | Performance de apps globales |
| **Geolocation** | ✅ | El record **más específico** para la ubicación: estado (EE. UU.) → país → continente → default | Restringir contenido, idioma, endpoints regionales |
| **Geoproximity** | ✅ | Menor **distancia**, ajustable con **bias** | "El más cercano", agrandando o achicando áreas |
| **IP-based** | ✅ | Según el **CIDR de origen** del cliente | Conocés las redes de tus usuarios (ej. un ISP) |

![[Pasted image 20261012023622.png]]

### Detalles por policy

**Simple.** Fácil pero limitada: nada controla que el destino esté vivo.

**Failover.** Patrón *out-of-band*: primario EC2 o ALB, secundario un **bucket S3** con sitio estático de "estamos en mantenimiento". El health check va en el primario (en el secundario es opcional). Con un ALB, el primario suele ser un alias con **Evaluate Target Health**.

**Multi-value.** Mezcla de simple (varios valores) y failover (health checks): cada record es independiente y los unhealthy **no se devuelven**. **No reemplaza a un load balancer**: solo mejora la disponibilidad desde el DNS.

**Weighted.** Con pesos 40/40/20, cada record sale el 40/40/20% de las veces (no hace falta que sumen 100).

- Un peso **0** significa que el record nunca se devuelve. Pero si **todos** están en 0, se consideran todos.
- Con health checks, si sale elegido uno unhealthy **se vuelve a tirar**. Los unhealthy **no se restan del peso total**.

**Latency.** AWS mantiene una base de latencias entre ubicaciones de usuarios y regiones. Esa base **no es en tiempo real** y no ve problemas de red locales. Si el elegido está unhealthy, se devuelve el siguiente de menor latencia.

**Geolocation.** Etiquetás cada record con una **subdivisión** (estado de EE. UU.), un **país** (ISO), un **continente** (ej. `SA`) o **default**. **No devuelve "el más cercano"**: devuelve el más **relevante**. Si nada coincide y no hay default → **NO ANSWER**.

![[Pasted image 20261012110637.png]]

**Geoproximity.** Las reglas indican la región AWS del recurso o su lat/long si es externo.

- Un **bias positivo** agranda el área de servicio del recurso (y achica la de los vecinos); uno **negativo**, lo contrario.
- Ejemplo del curso: con bias alto en Australia, Arabia Saudita deja de ir al Reino Unido y pasa a ir a Australia.

![[Pasted image 20261012113128.png]]

## Patrones comunes

```
¿Qué pide el enunciado?
 ├─ un solo recurso, sin health check ........... Simple
 ├─ primario + respaldo (activo-pasivo) ......... Failover
 ├─ varias IPs sanas al azar (activo-activo) .... Multi-value
 ├─ porcentajes (10% a la versión nueva) ........ Weighted
 ├─ "mejor performance / menor latencia" ........ Latency
 ├─ "según el país / idioma / restringir" ....... Geolocation
 ├─ "el más cercano" + agrandar un área ......... Geoproximity (bias)
 └─ "según la red/CIDR del cliente" ............. IP-based
```

| Confusión típica | Diferencia |
|---|---|
| **Latency vs Geoproximity** | Latency mide **latencia** estimada a una region; geoproximity mide **distancia** y admite bias |
| **Geolocation vs Geoproximity** | Geolocation devuelve el record **relevante** (país/continente), no el cercano; geoproximity, el **cercano** |
| **Geolocation (DNS) vs Geo Restriction (CDN)** | Si la pregunta habla de **DNS** → geolocation routing; si habla de la **CDN** → geo restriction de [[CloudFront]] |
| **Multi-value vs Simple** | Los dos devuelven varios valores, pero solo multi-value hace health checks por record |

## Preguntas de examen frecuentes

- *"Mandar el 10% del tráfico a una versión nueva por DNS"* → **Weighted**.
- *"Sitio de mantenimiento en S3 si cae el ALB"* → **Failover** (primario ALB con health check, secundario S3).
- *"Contenido solo para usuarios de EE. UU."* / *"por idioma"* → **Geolocation**.
- *"Usuarios de un país sin recursos que vayan a otra región que no es la más cercana"* → **Geoproximity con bias**.
- *"Bias" + "Traffic Flow"* (el editor visual de políticas) → **geoproximity**, que históricamente solo se configuraba ahí.
- *"Devolver solo IPs sanas, varias, sin load balancer"* → **Multi-value** (y aclarar que no reemplaza al ELB).
- *"¿Cuál policy no soporta health checks?"* → **Simple**.

## Demos del curso

- Using R53 and failover routing: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/27876488) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/30416859)

> 📖 Lectura profunda: [[13.05 Simple Routing]] · [[13.07 Failover Routing]] · [[13.08 Multi Value Routing]] · [[13.09 Weighted Routing]] · [[13.10 Latency Routing]] · [[13.11 Geolocation Routing]] · [[13.12 Geoproximity Routing]]

## Ver también

[[Route53]] · [[alias-vs-cname]] · [[failover]] · [[canary-deployment]] · [[blue-green-deployment]]
