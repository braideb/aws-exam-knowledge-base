---
title: SNI (Server Name Indication)
category: glossary
tags: [tls, https, certificados, cloudfront, redes]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/13 R53 y CloudFront/13.17 CloudFront and SSL-TLS.md"]
updated: 2026-10-18
---

# SNI (Server Name Indication)

> **En una línea:** extensión de TLS (2003) que deja al cliente decir **a qué dominio** quiere ir **durante el handshake**, así una sola IP sirve muchos sitios HTTPS con certificados distintos.

## Definición

El handshake TLS ocurre **antes** de HTTP, así que el **host header** llega tarde para elegir el certificado. Sin SNI, el servidor no sabe qué certificado mostrar y solo puede tener **uno por IP**: un sitio HTTPS = una IP dedicada. Con SNI, el cliente nombra el dominio dentro del handshake y el servidor responde con el certificado correcto.

Analogía: edificio con una sola puerta (la IP) y muchos departamentos. Sin SNI el portero tiene que mostrar una credencial antes de saber a qué departamento vas; con SNI le decís "vengo al 4B".

## Dónde aparece

- [[CloudFront]] — HTTPS con alternate domain names
- [[ACM]] — certificados que se sirven por SNI

## Dato de examen

- En CloudFront, **SNI es gratis**. Para **navegadores viejos sin SNI** hace falta **IP dedicada** por edge location: unos **USD 600/mes por distribution**.

## Ver también

[[certificate-authority]]
