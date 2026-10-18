---
title: Hyperplane ENI
category: glossary
tags: [lambda, vpc, eni, redes, performance]
exam: [DVA-C02, SAA-C03]
sources: ["raw/notas curso mejorado/05 Virtual private cloud (VPC) Basics/05.11 Lambda en una VPC.md", "raw/notas curso mejorado/14 Lambda en profundidad/14.06 Demostración - Lambda en VPC con EFS (TheCatAPI).md"]
updated: 2026-10-18
---

# Hyperplane ENI

> **En una línea:** la [[eni|ENI]] **compartida** que [[Lambda]] crea por cada combinación de **subnet + security group**, en vez de una ENI por ejecución.

## Definición

Antes de 2019, cada entorno de una Lambda conectada a una VPC necesitaba su propia ENI, y crearla sumaba varios segundos al cold start. Con Hyperplane, las funciones que comparten subnet y security group reusan la misma ENI administrada. La conexión a la VPC dejó de ser un problema de latencia.

## Dónde aparece

- [[lambda-in-vpc]] — red de una Lambda en tu VPC

## Dato de examen

- Respuestas que proponen "sacar la Lambda de la VPC para evitar el cold start de las ENIs" están **desactualizadas**.
- Las IPs libres de las subnets siguen siendo finitas: `ENILimitReached` sigue existiendo.

## Ver también

[[cold-start]] · [[eni]]
