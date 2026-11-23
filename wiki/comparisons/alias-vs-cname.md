---
title: ALIAS vs CNAME
category: comparison
tags: [route53, dns, alias, cname, apex]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/01 Fundamentos de AWS/01.15 DNS Record Types.md", "raw/doc oficial/Choosing between alias and non-alias records - Amazon Route 53.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.04 R53 CNAME vs ALIAS.md"]
updated: 2026-10-18
---

# Comparativa: ALIAS vs CNAME en Route 53

## Tabla comparativa

| | **CNAME** (estándar DNS) | **ALIAS** (exclusivo R53) |
|---|---|---|
| Mapea | host → **otro host** | host → **recurso AWS** (o record de la zone) |
| ¿En el [[zone-apex\|apex]] (`dominio.com`)? | ❌ **Prohibido** | ✅ Sí |
| ¿A una IP? | ❌ (eso es un A record) | Se comporta como A/AAAA para el cliente |
| Costo de queries | Se cobra | **Gratis** hacia recursos AWS |
| [[ttl\|TTL]] | Configurable | **No** configurable (lo define R53 según el destino) |
| Destinos típicos | Cualquier hostname | ELB, [[CloudFront]], [[S3]] website, [[APIGateway\|API Gateway]], [[ElasticBeanstalk\|Elastic Beanstalk]], Global Accelerator, VPC interface endpoints, otro record de la zona |
| Qué ve el cliente | Un CNAME → resolución extra | Un A/AAAA con la IP (AWS la actualiza si cambia) |
| Health checks / routing policies | ✅ Sí | ✅ Sí, y además **Evaluate Target Health** (hereda la salud del destino) |
| Estándar | DNS estándar | Extensión de R53: **solo si R53 hospeda la zona** |

## Cuándo usar cada uno

- **Apuntar el apex** (`midominio.com` a secas) a un ELB/CloudFront/S3 → **ALIAS**, única opción.
- Alias de un host a otro **fuera de AWS** → CNAME clásico.
- Subdominios hacia recursos AWS → ALIAS también conviene (gratis y se actualiza solo si cambia la IP del recurso). Es la **respuesta por defecto en el examen** para cualquier record que apunte a AWS.
- **El tipo del alias tiene que coincidir con lo que devuelve el destino**: el nombre de un ELB resuelve a IPs → **alias de tipo A** *(curso, [[13.04 R53 CNAME vs ALIAS]])*.

## Trampa típica del examen

- "CNAME en el zone apex" → siempre inválido; la respuesta correcta incluye **ALIAS record**.
- Un CNAME **no puede apuntar a una IP**.
- **Un alias no puede apuntar al nombre DNS de una instancia EC2**: para eso, un A record con la IP (idealmente una [[elastic-ip|Elastic IP]]) o un CNAME si no es el apex.
- "Que el alias hacia el ALB deje de devolverse si los targets están caídos, sin crear un health check" → **Evaluate Target Health**.
- Detalle de la doc: un CNAME que encadena a otro record se factura como **dos** queries — el ALIAS a recurso AWS es gratis.

> 📖 Lectura profunda: [[01.15 DNS Record Types]] · [[13.04 R53 CNAME vs ALIAS]]
