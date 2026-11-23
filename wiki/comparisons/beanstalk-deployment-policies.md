---
title: Elastic Beanstalk — Deployment policies
category: comparison
tags: [elastic-beanstalk, deployment, rolling, immutable, traffic-splitting, blue-green, configuration-updates]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/17 Elastic Beanstalk/17.07 Deployment Policies — Overview.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.08 All at once.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.09 Rolling.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.10 Rolling with additional batch.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.11 Immutable.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.12 Traffic splitting.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.13 Blue-green.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.14 Configuration updates, managed platform updates y enhanced health.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.20 Extra para el DVA.md"]
updated: 2026-10-26
---

# Elastic Beanstalk — Deployment policies

Cómo [[ElasticBeanstalk]] despliega una **application version** nueva en un environment. Es **la** pregunta de Beanstalk en el DVA: costo vs capacidad vs velocidad de rollback.

## Tabla comparativa

| Método | Downtime | Capacidad durante el deploy | Costo extra | ¿Cambia DNS? | Rollback | Dónde va el código |
|---|---|---|---|---|---|---|
| **All at once** | **Sí** | Cae a cero un momento | Ninguno | No | Redeploy manual | Instancias existentes |
| **Rolling** | No | **Reducida** en un batch | Ninguno | No | Redeploy manual | Instancias existentes |
| **Rolling with additional batch** | No | **Completa** | Pequeño (un batch temporal) | No | Redeploy manual | Nuevas y existentes |
| **Immutable** | No | Completa | Alto (hasta duplicar) | No | **Rápido**: terminar las nuevas | Instancias nuevas (ASG temporal) |
| **Traffic splitting** | No | Completa | Alto (flota duplicada) | No | Devuelve el tráfico; **automático** si fallan los health checks | Instancias nuevas |
| **Blue/green** | No | Completa (otro environment) | Alto (environment duplicado) | **Sí (CNAME swap)** | Otro swap | Environment nuevo |

![[Pasted image 20261022003654.png]]

### Cómo funciona cada uno

- **All at once**: todas las instancias reciben la versión a la vez → offline durante el deploy; o queda todo bien o todo mal. Solo dev/test.
- **[[rolling-deployment|Rolling]]**: de a un **batch**, que sale del load balancer, se actualiza y vuelve cuando pasa los health checks. Cada paso **resta capacidad** (6 instancias en batches de 2 → corrés con 4). Detecta problemas antes de seguir.
- **Rolling with additional batch**: primero **agrega** un batch nuevo con v2 (capacidad al 150%), después actualiza los originales de a uno manteniendo el 100%, y al final retira el batch extra. Más lento y algo más caro, **sin bajar capacidad** → bueno para producción. Con Rolling y este, conviven **dos versiones** a la vez.
- **Immutable**: **no toca las instancias originales**. Crea un **ASG temporal** con instancias nuevas, y cuando pasan los health checks las mueve al ASG original y termina las viejas. Costo más alto, **menor riesgo y rollback más rápido**.
- **Traffic splitting**: como immutable, pero reparte el tráfico (ej. 50/50) entre versión nueva y vieja durante un tiempo de evaluación → es básicamente **[[canary-deployment|canary]]**. Se configura con **`NewVersionPercent`** y **`EvaluationTime`**; si fallan los health checks, **vuelve solo**. Requiere **ALB**.
- **[[blue-green-deployment|Blue/green]]**: **no es una deployment policy** de EB. Dos environments y un **CNAME swap** (`eb swap`) o cambio de DNS. Control total del momento del corte.

### Reglas de configuración

- **Default: All at once** (con la EB CLI y no single instance: **Rolling**).
- All at once e Immutable: load-balanced y single instance. Rolling y Rolling + batch: solo load-balanced. Traffic splitting: solo load-balanced **con ALB**.
- Namespace **`aws:elasticbeanstalk:command`**, opción **`DeploymentPolicy`** (`AllAtOnce`, `Rolling`, `RollingWithAdditionalBatch`, `Immutable`, `TrafficSplitting`).
- Batch size: `BatchSizeType: Percentage` o `Fixed`. **Ignore health check** sigue con el próximo batch aunque uno no llegue a healthy.
- Si Rolling falla a mitad de camino, quedan **dos versiones**: rollback = redesplegar una versión conocida.
- Immutable y traffic splitting **requieren enhanced health** y reemplazan todas las instancias (las de tipo T pierden sus [[burst-credit|créditos de CPU]]).

## Cuándo usar X vs Y

| Escenario | Respuesta |
|---|---|
| "El deploy más rápido en desarrollo, el downtime no importa" | **All at once** |
| "Minimizar costo, aceptando menos capacidad pero sin caída total" | **Rolling** |
| "Cero downtime sin reducir capacidad, con costo mínimo" | **Rolling with additional batch** |
| "Rollback más rápido y seguro; un fallo no debe afectar a las instancias existentes" | **Immutable** |
| "10% del tráfico a la versión nueva y volver atrás automáticamente si falla" | **Traffic splitting** (ALB) |
| "Probar en un environment separado y pasar todo de golpe, con rollback inmediato" | **Blue/green** (`eb swap`) |
| "Cambiar de platform branch, versión major o tipo de load balancer" | **Environment nuevo + CNAME swap** |
| "Mantener la plataforma parchada sin downtime" | **Managed platform updates** |

## Trampa típica del examen

### Deployment policies ≠ configuration updates

Las **deployment policies** aplican al **desplegar una application version nueva**. Si cambiás **configuración que reemplaza instancias** (tipo de instancia, launch template, key pair, VPC), se aplican los **rolling updates de configuración**: namespace `aws:autoscaling:updatepolicy:rollingupdate`, opción **`RollingUpdateType`**:

| Valor | Qué hace |
|---|---|
| **Health** | Espera a que cada batch esté healthy |
| **Time** | Espera un `PauseTime` fijo entre batches |
| **Immutable** | ASG temporal con la nueva configuración |
| **Disabled** | No intenta evitar downtime |

> **Immutable en los dos casos** → configurar **ambas**: `DeploymentPolicy: Immutable` **y** `RollingUpdateType: Immutable`.

### Managed platform updates

Aplican automáticamente versiones **patch** o **minor + patch** de la **misma platform branch** en una ventana semanal, **siempre como immutable** (sin downtime), con enhanced health. **Nunca cambian de branch ni de major**: eso es a mano o con blue/green.

### Otras confusiones

- **Traffic splitting** (EB, reparte entre flotas de EC2) vs **canary de [[CodeDeploy]]** (aliases de Lambda / ECS) vs **canary de [[api-gateway-stages-and-deployments|API Gateway]]** (deployments de la API): mismo concepto, servicios distintos.
- **Blue/green no aparece** en el desplegable de deployment policies: es un procedimiento con dos environments.

> 📖 Lectura profunda: [[17.07 Deployment Policies — Overview]] · [[17.08 All at once]] · [[17.09 Rolling]] · [[17.10 Rolling with additional batch]] · [[17.11 Immutable]] · [[17.12 Traffic splitting]] · [[17.13 Blue-green]] · [[17.14 Configuration updates, managed platform updates y enhanced health]]
