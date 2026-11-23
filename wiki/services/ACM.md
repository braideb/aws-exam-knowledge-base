---
title: AWS Certificate Manager (ACM)
category: service
tags: [acm, certificados, tls, ssl, https, cloudfront, elb]
exam: [DVA-C02, SAA-C03, DOP-C02]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.17 CloudFront and SSL-TLS.md", "raw/notas curso mejorado/13 R53 y CloudFront/13.19 AWS Certificate Manager (ACM).md", "raw/notas curso mejorado/13 R53 y CloudFront/13.25 Extra para el DVA.md", "raw/notas curso mejorado/16 APIs y API Gateway/16.14 Custom domain names.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.17 HTTPS.md"]
updated: 2026-10-26
---

# AWS Certificate Manager (ACM)

> ⚠️ **Sin contraste con doc oficial:** sale del curso (módulo 13) y de sus agregados DVA. Los datos recientes (certificados exportables desde 2025, AWS Private CA como servicio aparte) conviene verificarlos con doc oficial.

## ¿Qué es?

El servicio que **genera, importa, guarda cifrados y despliega certificados SSL/TLS** en servicios de AWS integrados. Puede actuar como **[[certificate-authority|CA]] pública**, con certificados en los que confían navegadores y sistemas operativos. La **CA privada**, solo para tu organización, hoy es un servicio aparte: **AWS Private CA**. Los clientes tienen que configurarse para confiar en ella.

## Casos de uso

- HTTPS con dominio propio en [[CloudFront]], **ELB** (ALB/NLB) y **[[APIGateway|API Gateway]]** (custom domain names).
- Evitar certificados vencidos: los que genera ACM se **renuevan solos**.

## Características clave

### Generar vs importar

| | **Generado por ACM** | **Importado** |
|---|---|---|
| Prueba de propiedad | Validación **DNS** (preferida) o **email** | La hiciste con la CA externa |
| Renovación | **Automática** | **Tuya**: renovar afuera y reimportar |
| Aviso de vencimiento | — | Métrica **DaysToExpiry** en CloudWatch + eventos en **EventBridge** |

**DNS validation**: ACM te da un **CNAME** para tu zona; en [[Route53]] se crea con un clic. Mientras exista, la renovación es 100% automática. Con **email validation**, alguien tiene que aprobar el mail en cada renovación.

### Dónde se puede desplegar

Solo en **servicios integrados**: en la práctica **CloudFront, load balancers y API Gateway**. Los certificados viven **cifrados** dentro de ACM y se despliegan de forma gestionada.

> **EC2 no es compatible con ACM.** Con acceso root a la instancia siempre habría forma de extraer el certificado, y ACM existe para proteger su almacenamiento y despliegue. Lo mismo para un **custom origin** de CloudFront en EC2/on-premises: el certificado se instala **a mano**.
>
> ⚠️ Matiz reciente (notas del curso): desde 2025 ACM emite certificados públicos **exportables** (con costo) para EC2/on-premises. Para el examen DVA-C02 la respuesta clásica sigue siendo **"ACM no se integra con EC2"**.

### Regional, con una excepción global

- ACM es **regional**: un certificado **no sale de su región**. Un ALB en `ap-southeast-2` necesita un certificado del ACM de `ap-southeast-2`.
- **CloudFront** (global) se piensa como si corriera en **`us-east-1`**: su certificado se crea o importa **siempre ahí**. ACM lo entrega a la distribution y la distribution a las edge locations.
- Mismo criterio para **API Gateway edge-optimized** (usa CloudFront por debajo). Un endpoint **regional** de API Gateway necesita el certificado en su propia región.

![[Pasted image 20261014021639.png]]

### Por qué hacen falta certificados

HTTP no cifra ni autentica al servidor. **TLS** cifra en tránsito y **prueba la identidad** con un certificado firmado por una [[certificate-authority|CA]] confiable. El certificado queda **vinculado a un nombre DNS**, y el navegador verifica que coincida con el dominio pedido durante el **TLS handshake**, antes de que exista HTTP. Un certificado **self-signed** cifra igual, pero nadie de afuera le cree.

## Integración con otros servicios

- [[CloudFront]] — alternate domain names (certificado en `us-east-1`), viewer protocol.
- [[Route53]] — CNAME de DNS validation con un clic.
- **ELB / [[APIGateway]]** — certificados regionales. Custom domain de una API **edge-optimized** → certificado en **us-east-1** (igual que CloudFront); regional → en la región de la API.
- [[ElasticBeanstalk]] — HTTPS terminado en el load balancer del environment ([[elastic-beanstalk-customization]]).
- [[CloudWatch]] / [[EventBridge]] — vencimiento de certificados importados.

## Gotchas y trampas del examen

- **Generado → se renueva solo; importado → la renovación es tuya.**
- "El certificado no aparece al configurar CloudFront" → no está en **us-east-1**.
- "Usar el certificado de ACM en una instancia EC2" → **no se puede** (respuesta clásica).
- "Usar en `eu-west-1` un certificado creado en `us-west-2`" → **no**; ACM es regional.
- "Renovación sin intervención humana" → **DNS validation**.
- "Me avise antes de que venza un certificado importado" → **DaysToExpiry** + alarma, o regla de **EventBridge**.

## Demos del curso

- Adding a CDN to a static website: [parte 1](https://learn.cantrill.io/courses/1101194/lectures/27887481) · [parte 2](https://learn.cantrill.io/courses/1101194/lectures/27887482)
- [Adding an alternate CNAME and SSL](https://learn.cantrill.io/courses/1101194/lectures/29963892)

> 📖 Lectura profunda: [[13.17 CloudFront and SSL-TLS]] · [[13.19 AWS Certificate Manager (ACM)]]

## Ver también

[[CloudFront]] · [[certificate-authority]] · [[sni]] · [[dva-security]]
