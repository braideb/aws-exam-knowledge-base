---
title: "DVA-C02 · Dominio 2: Security"
category: domain
tags: [dva-c02, security, iam, cifrado, autenticacion]
exam: [DVA-C02]
sources: ["https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html"]
updated: 2026-11-16
---

# DVA-C02 · Dominio 2 — Security

## Peso en el examen

**26%**

## Resumen de lo que el examen evalúa

Implementar autenticación/autorización para las apps (IAM, roles, [[federation|federación]], Cognito), [[encryption-at-rest|cifrado en tránsito y en reposo]], y manejo de datos sensibles (secretos, claves).

## Task statements oficiales (exam guide)

**Task 1 — Autenticación/autorización**: federación con identity providers (Cognito, IAM), bearer tokens, acceso programático, llamadas autenticadas a servicios AWS, **asumir IAM roles**, permisos para [[principal|principals]], autorización app-level de grano fino, autenticación cross-service en microservicios.

**Task 2 — Cifrado con servicios AWS**: at rest vs in transit, gestión de certificados (AWS Private CA), client-side vs server-side, cifrar/descifrar con claves, certificados y llaves SSH para dev, **cifrado [[cross-account]]**, habilitar/deshabilitar rotación de claves.

**Task 3 — Datos sensibles en el código**: clasificación (PII/PHI), cifrar variables de entorno, **secret management** (Secrets Manager), sanitización y masking, patrones de acceso multi-tenant.

## Temas clave — cobertura actual

| Tema | Página | Estado |
|---|---|---|
| IAM: users, groups, roles, STS, federación | [[IAM]] | ✅ fuerte |
| Evaluación de policies, tipos, boundaries | [[iam-policy-evaluation]] | ✅ fuerte |
| ARNs y referencias a recursos | [[arn]] | ✅ |
| Root user, MFA, buenas prácticas de cuenta | [[aws-account]] | ✅ |
| KMS, [[envelope-encryption\|envelope encryption]], key policies | [[KMS]] | ✅ fuerte |
| Cifrado de datos en S3 (SSE-*, client-side) | [[s3-encryption]] | ✅ fuerte |
| Seguridad de S3: bucket policies, BPA, presigned, Object Lock | [[S3]] | ✅ fuerte |
| SCPs como techo organizacional | [[Organizations]] | ✅ |
| Responsabilidad del cliente vs AWS | [[shared-responsibility-model]] | ✅ |
| **Credenciales dentro de una instancia: IMDSv1 vs IMDSv2** | [[ec2-instance-metadata]] | ✅ fuerte |
| Roles asumidos por servicios (instance profile, execution role) | [[instance-profile]], [[execution-role]] | ✅ |
| **Secret management** (Task 3): Parameter Store SecureString + KMS, `--with-decryption`, rotación con Secrets Manager (Lambda o *managed*, single vs alternating users) | [[SSMParameterStore]], [[SecretsManager]], [[parameter-store-vs-secrets-manager]] | ✅ curso + doc oficial |
| **Autenticación a la base sin contraseña**: IAM DB auth (token de 15 min, `rds-db:connect`, autentica pero no autoriza) | [[RDS]] | ✅ |
| **Cifrado de bases**: KMS al crear, réplica = mismo estado, snapshot → copia cifrada; [[transparent-data-encryption\|TDE]]; compartir snapshots cifrados | [[RDS]], [[KMS]] | ✅ |
| Secretos fuera del **user data** (se lee en texto plano desde el IMDS) | [[ec2-bootstrapping]] | ✅ |
| Cifrado de volúmenes y snapshots ([[data-encryption-key\|DEK]] por volumen) | [[EBS]] | ✅ |
| File storage: EFS montado con **TLS** y aislado por access points (identidad [[posix\|POSIX]] + IAM); FSx for Windows con AD, KMS y cifrado en tránsito forzado | [[EFS]], [[FSx]] | ✅ solo curso |
| Acceso privado a servicios y [[endpoint-policy\|endpoint policies]] | [[vpc-endpoints]] | ✅ |
| Filtrado de red: SG vs NACL, diagnóstico con flow logs | [[security-groups-vs-nacls]], [[vpc-flow-logs]] | ✅ |
| **Permisos de containers**: [[task-role\|task role]] vs task execution role vs container instance role; [[irsa\|IRSA / Pod Identity]] en EKS | [[ECS]], [[EKS]] | ✅ solo curso |
| Seguridad de images: repository policies, image scanning (Inspector), tag immutability | [[ECR]] | ✅ solo curso |
| **Certificados y cifrado en tránsito** (Task 2): ACM generado vs importado (renovación), DNS validation, regional + **us-east-1 para CloudFront**, no EC2 | [[ACM]], [[certificate-authority]], [[sni]] | ✅ solo curso |
| HTTPS de punta a punta en CloudFront: viewer/origin protocol, certificados públicos, 502 por certificado inválido | [[CloudFront]] | ✅ solo curso |
| **Contenido privado**: signed URLs vs signed cookies, trusted key groups, private key en Secrets Manager | [[signed-urls-vs-signed-cookies]] | ✅ curso |
| Origin cerrado: **OAC**/OAI, custom headers, prefix list de CloudFront; field-level encryption de campos sensibles (PII) | [[CloudFront]] | ✅ curso + doc oficial (OAC) |
| **Permisos de Lambda**: execution role vs resource policy, cross-account, `SourceArn`/`SourceAccount` contra el [[confused-deputy]] | [[execution-role-vs-resource-policy]] | ✅ curso |
| Variables de entorno cifradas (KMS, encryption helpers) vs Secrets Manager / Parameter Store | [[Lambda]] | ✅ curso |
| Secretos en el pipeline (`env.secrets-manager`), protección de branches en CodeCommit, KMS CMK para artifacts cross-account | [[CodeBuild]], [[CodeCommit]], [[CodePipeline]] | ✅ agregado DVA |
| **Autenticación y autorización de APIs** (Task 1): IAM (SigV4), resource policies, Lambda authorizers (TOKEN vs REQUEST, caché de la policy), Cognito User Pool / JWT authorizers, API keys que **no** son seguridad, mTLS | [[api-gateway-security]] | ✅ agregado DVA (módulo 16) |
| **Usuarios de la app con Cognito** (Task 1): user pools (registro, login, MFA, [[jwt\|JWT]], Lambda triggers) vs identity pools (credenciales temporales de un IAM role, invitados, `${cognito-identity.amazonaws.com:sub}`), web identity federation | [[Cognito]], [[cognito-user-pools-vs-identity-pools]] | ✅ curso + agregado DVA (módulo 19) |
| **Permisos entre servicios de mensajería**: queue policy para el [[fanout]] SNS → SQS, claves KMS de colas y streams, resource policy vs IAM role en los targets de EventBridge | [[SNS]], [[SQS]], [[EventBridge]] | ✅ agregado DVA (módulo 19) |
| Permisos de [[APIGateway\|API Gateway]]: `execute-api:Invoke` del caller vs role que asume API Gateway vs resource policy de Lambda (por alias con stage variables) | [[api-gateway-integrations]], [[api-gateway-stages-and-deployments]] | ✅ |
| **Acceso fino a datos**: `dynamodb:LeadingKeys` (cada usuario solo sus items), cifrado de [[DynamoDB]] (owned / managed / CMK), gateway endpoint | [[DynamoDB]] | ✅ agregado DVA |
| Roles de [[ElasticBeanstalk\|Elastic Beanstalk]] (service role vs instance profile) y secretos fuera de `.ebextensions` | [[ElasticBeanstalk]], [[elastic-beanstalk-customization]] | ✅ curso + agregado DVA |

## Servicios más importantes para este dominio

[[IAM]], [[KMS]], [[S3]], [[Organizations]], [[ACM]], [[SecretsManager]] — todos con página.

> 🔐 **El gotcha de seguridad del módulo 08:** en [[ECS]] hay **tres roles** y el examen los mezcla. El código de la app usa el **task role**. El pull de la image, el envío de logs y la lectura de secrets usa el **task execution role**. En EC2 mode, registrar la instancia en el cluster usa el **container instance role**. Nunca se le dan permisos a la app vía el rol de la instancia. En EKS la misma idea es IRSA / Pod Identity, en vez del role del node.

> 🔐 **El gotcha de seguridad más rentable del ingest de EC2:** si una app web en una instancia tiene un **[[ssrf|SSRF]]**, con **IMDSv1** alcanza para robar las credenciales temporales del IAM role. La mitigación esperada en el examen es **exigir IMDSv2** (`HttpTokens: required`), que obliga a un `PUT` con header — algo que un SSRF no puede armar. Ver [[ec2-instance-metadata]].

> 🔐 **El gotcha del módulo 09:** un **SecureString** necesita **dos** permisos para leerse descifrado: el de SSM sobre el parámetro y **`kms:Decrypt`** sobre la key. Si el enunciado pide **rotación automática**, la respuesta es Secrets Manager, no Parameter Store. Y ningún secreto va en el **user data**. Ver [[SSMParameterStore]] y [[parameter-store-vs-secrets-manager]].

> 🔐 **El gotcha del módulo 10:** IAM DB auth **autentica pero no autoriza**: los permisos dentro de la base siguen siendo del usuario local. El cifrado de RDS se elige **al crear** y no se activa después: snapshot → copia cifrada → restore. Y un snapshot cifrado con la **AWS managed key** no se puede compartir con otra cuenta. Ver [[RDS]] y [[SecretsManager]].

> ⚠️ **Huecos pendientes de ingest** (actualizado 2026-11-16): ~~Cognito~~ *(módulo 19: [[Cognito]] y [[cognito-user-pools-vs-identity-pools]])*. No quedan servicios del dominio sin página; lo pendiente es **contraste con doc oficial** de Cognito, Lambda y API Gateway. *ACM salió de esta lista con el módulo 13 (2026-10-18), y Secrets Manager con el módulo 10.* El dominio con mejor cobertura actual de la wiki.

> 🔐 **El gotcha de seguridad de los módulos 13–15:**
> - En [[Lambda]], el **execution role** dice qué puede hacer la función y la **resource policy** dice quién la invoca. S3 events → resource policy; leer SQS → execution role.
> - En [[CloudFront]], el certificado de ACM va en **us-east-1**, ningún certificado puede ser **self-signed**, y el bucket se cierra con **OAC**.
> - En el pipeline, los secretos **nunca** van en texto plano en el buildspec.

> 🔐 **El gotcha de seguridad de los módulos 16–18:**
> - En [[APIGateway]], las **API keys no autentican**: identifican al cliente para usage plans. Autenticar es IAM, un Lambda authorizer o Cognito. Y con la caché del authorizer activa, la policy tiene que cubrir **todos** los methods o aparecen 403 "al azar".
> - En [[ElasticBeanstalk]], la app obtiene permisos por el **instance profile**, nunca con access keys; los secretos van en Secrets Manager / Parameter Store, no en `.ebextensions`.
> - En [[DynamoDB]], el aislamiento por usuario es **IAM + `dynamodb:LeadingKeys`**, sin código.

> **Lo que aporta el módulo 19 (Cognito):** la pregunta más frecuente del Task 1 se resuelve con una frase: **el user pool te loguea y te da un JWT; el identity pool cambia ese token (o uno de Google) por credenciales de AWS**. API Gateway acepta el JWT; S3 y DynamoDB, no. Para "cada usuario solo en su carpeta", identity pool + `${cognito-identity.amazonaws.com:sub}`.
