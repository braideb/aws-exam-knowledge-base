---
title: Elastic Beanstalk — Personalización (.ebextensions, .platform y HTTPS)
category: concept
tags: [elastic-beanstalk, ebextensions, platform-hooks, procfile, cloudformation, https, precedencia]
exam: [DVA-C02, DOP-C02]
sources: ["raw/notas curso mejorado/17 Elastic Beanstalk/17.16 Advanced customisation via .ebextensions.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.17 HTTPS.md", "raw/notas curso mejorado/17 Elastic Beanstalk/17.20 Extra para el DVA.md"]
updated: 2026-10-26
---

# Elastic Beanstalk — Personalización

## Definición

[[ElasticBeanstalk]] crea cada environment con un **stack de [[wiki/services/CloudFormation|CloudFormation]]** (`awseb-e-…-stack`). Ese stack **no se edita a mano**: se personaliza desde el **source bundle**, con archivos que viajan junto al código. Hay dos mecanismos: **`.ebextensions`** (formato CloudFormation) y, en las plataformas modernas, **`.platform`** + `Procfile`/`Buildfile`.

![[Pasted image 20261022015619.png]]

## Cómo aplica en AWS

### `.ebextensions`

Carpeta `.ebextensions/` en la raíz del bundle; cada archivo **YAML o JSON con extensión `.config`** se procesa en **orden alfabético** (`01-…`, `02-…`).

| Sección | Para qué |
|---|---|
| **`option_settings`** | Opciones de configuración del environment (namespaces `aws:…`) |
| **`Resources`** | **Recursos nuevos** en formato CFN (ej. un [[ElastiCache]]). Forman parte del stack → **se borran con el environment** |
| `packages`, `sources`, `files`, `users`, `groups`, `services` | Lo mismo que [[cfn-init-and-signals\|cfn-init]]: instalar, descargar, crear archivos/usuarios |
| **`commands`** | Corren **antes** de extraer la aplicación |
| **`container_commands`** | Corren **después** de extraer el bundle y **antes** de desplegarlo; **`leader_only: true`** → una sola instancia (migraciones de base) |

### Plataformas modernas (AL2 / AL2023)

| Archivo o carpeta | Para qué |
|---|---|
| **`Procfile`** | Procesos de larga duración (`web: gunicorn app:app`); EB los reinicia si mueren |
| **`Buildfile`** | Comandos cortos de build |
| **`.platform/hooks/{prebuild,predeploy,postdeploy}`** | Scripts en cada momento de un **deploy de código** |
| **`.platform/confighooks/…`** | Lo mismo, en **deploys de configuración** |
| **`.platform/nginx/`** | Configuración del proxy |
| **`env.yaml`** | Environment manifest (nombre, plataforma, tier) |
| **`cron.yaml`** | Tareas del worker tier |

**Orden en la instancia:** extraer bundle → `prebuild` → app y proxy → `Buildfile` → `predeploy` → deploy → `Procfile` → `postdeploy`.

> **Recomendación actual de AWS:** **`.platform`** para personalizar la instancia; **`.ebextensions`** para `option_settings` y `Resources`.

```text
mi-app.zip
├── .ebextensions/01-options.config
├── .platform/hooks/postdeploy/01-avisar.sh
├── .platform/nginx/conf.d/proxy.conf
├── Procfile
├── cron.yaml
└── app.py
```

### Precedencia de opciones (de mayor a menor)

1. Aplicadas **directamente** al environment (consola, EB CLI, AWS CLI, SDK; incluidos los valores recomendados de la consola).
2. **Saved configurations**.
3. **`.ebextensions`**.
4. Valores por defecto.

> "Un setting de `.ebextensions` **no se aplica**" → casi siempre lo **pisa un valor directo** o una saved configuration.

### HTTPS

Certificado SSL **en el load balancer**, desde la consola o con `.ebextensions/securelistener-[alb|nlb].config`: un **listener 443** (`option_settings`) + una regla de **security group** que deja entrar al LB y al LB llegar a las instancias (`Resources`, con `Fn::GetAtt` sobre `AWSEBSecurityGroup` y `AWSEBLoadBalancer`).

```yaml
option_settings:
  aws:elbv2:listener:443:
    ListenerEnabled: 'true'
    Protocol: HTTPS
    SSLCertificateArns: arn:.....
```

- Lo recomendado: **terminar HTTPS en el ALB con [[ACM]]**. Forzar HTTPS → regla en el **listener 80 que redirige a 443**.
- **Single instance** (sin LB): el certificado va **en la instancia** (nginx/Apache) y se abre el 443 en su SG.
- Si redirigís en el servidor web, **no redirijas los health checks** (esperan HTTP 200).

## Patrones comunes

| Querés… | Usá… |
|---|---|
| Instalar un paquete o crear un recurso extra junto al deploy | `.ebextensions` (`packages` / `Resources`) |
| Una migración de base **una sola vez por deploy** | `container_commands` + `leader_only: true` |
| Correr un script después del deploy en AL2023 | `.platform/hooks/postdeploy` (+ `confighooks` si también en cambios de config) |
| Definir el proceso web | `Procfile` |
| HTTPS forzado | ACM en el ALB + listener 443 + redirect del 80 |

## Preguntas de examen frecuentes

- **`commands` vs `container_commands`**: antes vs después de extraer la app; solo el segundo tiene `leader_only`.
- **Recursos de `Resources` se borran con el environment** — por eso una base no va ahí ([[ElasticBeanstalk]], sección RDS).
- **Secretos en `.ebextensions`** → nunca; Secrets Manager / Parameter Store.
- **Precedencia**: lo aplicado directo le gana a `.ebextensions`.

> 📖 Lectura profunda: [[17.16 Advanced customisation via .ebextensions]] · [[17.17 HTTPS]] · [[12.09 cfn-init (CloudFormation Init)]]
