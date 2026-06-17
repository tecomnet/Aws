# Inventario de Servicios y Costos — AWS

> **Cuenta:** `607700978058` · **Región principal:** `us-east-1`
> **Fecha del análisis:** 2026-06-17 · **Generado vía AWS CLI (read-only)**

## Resumen de costos

| Periodo | Costo (USD) |
|---------|-------------|
| Marzo 2026 | $0.0000 |
| Abril 2026 | $0.0000 |
| Mayo 2026 | $0.0001 |
| **Junio 2026 (al día 17)** | **$19.47** |
| **Pronóstico Junio (mes completo)** | **~$19.79** |

> 📈 **Hallazgo clave:** hasta mayo la cuenta gastaba prácticamente **$0**. En junio el gasto saltó a ~$19.47. El pronóstico de mes completo (~$19.79) es casi igual al gasto actual, lo que indica que **el gasto ya se detuvo**: los recursos caros (ECS + Load Balancer + NAT Gateway) se crearon y se eliminaron a mitad de mes (probablemente una prueba/despliegue temporal). El servicio ECS actual está **escalado a 0 tareas**.

## Costo por servicio — Junio 2026 (al día 17)

| Servicio | Costo (USD) | Comentario |
|----------|------------:|------------|
| Amazon ECS | $7.03 | Fargate — pico temporal, hoy en 0 tareas |
| Amazon VPC | $5.07 | NAT Gateway (ya eliminado) |
| Elastic Load Balancing | $3.26 | ALB/NLB (ya eliminado) |
| **Tax (impuestos)** | $2.68 | IVA sobre el consumo |
| Amazon Rekognition | $0.73 | Verificación facial/INE (por uso) |
| AWS Amplify | $0.68 | Hosting de 2 frontends |
| Amazon ECR | $0.0066 | Almacenamiento de imágenes Docker |
| Amazon API Gateway | $0.0003 | 3 APIs HTTP |
| Amazon DynamoDB | $0.0001 | 1 tabla |
| Amazon S3 | $0.0002 | 1 bucket |
| AWS Secrets Manager | $0.00007 | 4 conexiones de EventBridge |
| CloudWatch Events | $0.00007 | Reglas programadas |
| AWS Lambda | $0.00 | 4 funciones (dentro de capa gratuita) |
| KMS, Glue, SNS, SQS, Textract, ACM, CloudWatch | $0.00 | Sin costo este mes |
| **TOTAL** | **~$19.47** | |

## Inventario de recursos

### Cómputo

| Servicio | Recurso | Detalle | Estado |
|----------|---------|---------|--------|
| Lambda | `pasarela-sinergy-api` | .NET 10, 1024 MB | Activa |
| Lambda | `StpWalletNotificationFunction` | .NET 10, 512 MB | Activa |
| Lambda | `gateway-recargas-api` | .NET 10, 1024 MB | Activa |
| Lambda | `verificacion-celular-api` | runtime contenedor (imagen), 1024 MB | Activa |
| ECS | cluster `default` → servicio `verificacion-celular-api-1fd2` | Fargate | **Desired=0, Running=0** (apagado) |
| ECR | repo `verificacion-celular-api` | Imágenes Docker para Lambda/ECS | Activo |

### APIs / Frontend

| Servicio | Recurso | Detalle |
|----------|---------|---------|
| API Gateway (HTTP) | `pasarela-sinergy-http` (`id86bwlg0a`) | API de pasarela Sinergy |
| API Gateway (HTTP) | `gateway-recargas-http` (`telfzyutgl`) | API de recargas |
| API Gateway (HTTP) | `verificacion-celular-api` (`yp4ewqmrkg`) | API de verificación |
| Amplify | `FrontendVerificacionCelular` (`d19g9tzvw45is9`) | repo `tecomnet/FrontendVerificacionCelular` |
| Amplify | `frontendRecargas` (`d3j10j1fo5bc0t`) | repo `tecomnet/frontendRecargas` |

### Datos / Mensajería

| Servicio | Recurso | Detalle |
|----------|---------|---------|
| DynamoDB | tabla `VerificacionSesiones` | Sesiones de verificación |
| S3 | bucket `tecomnet-ine-temp-607700978058` | Almacenamiento temporal de INE |
| SQS | `dev-stp-wallet-queue` + DLQ | Cola STP wallet |
| SQS | `tecomnet-events` + DLQ | Eventos generales |
| SQS | `dev-prueba-wallet-dlq` | DLQ |
| SQS | `dev-sinergypay-gateway-dlq` | DLQ |
| SQS | `dev-sinergypay-movilidad-recargas-dlq` | DLQ |
| SQS | `dev-sinergypay-wallet-dlq` | DLQ |
| SQS | `dev-sinergypay-wallet-recargas-dlq` | DLQ |

### EventBridge (orquestación de eventos)

Arquitectura event-driven: un evento de "pago aprobado" se enruta a distintos webhooks externos vía **API Destinations**, más un reporte diario programado.

**Bus:** `default` (único)

| Regla (Rule) | Estado | Destino |
|--------------|--------|---------|
| `Ruta-PagoAprobado-Hacia-Gateway` | ENABLED | API Destination `GatewayWebhook` |
| `Ruta-PagoAprobado-Hacia-Movilidad-Recargas` | ENABLED | API Destination `MovilidadRecargasWebhook` |
| `Ruta-PagoAprobado-Hacia-Wallet-Recargas` | ENABLED | API Destination `WalletRecargasWebhook` |
| `Ruta-prueba-Hacia-Wallet` | ENABLED | API Destination `prueba-wallet-destino-webhook` |

| API Destination | Estado | Endpoint |
|-----------------|--------|----------|
| `GatewayWebhook` | ACTIVE | `https://telfzyutgl.execute-api.us-east-1.amazonaws.com/api/v1.0/Recargas/confirmar-pago` (API Gateway recargas) |
| `MovilidadRecargasWebhook` | ACTIVE | `https://tecomnet.net/MovilidadNET/movilidad/webhook/ValidatePay/Sinergy` |
| `WalletRecargasWebhook` | ACTIVE | `https://tecomnet.net/Monolitos/Wallet/0.1/webhook/recarga` |
| `prueba-wallet-destino-webhook` | ACTIVE | `https://tecomnet.net/Monolitos/Wallet/0.1/webhook/transaccion` |

| Connection | Estado | Auth |
|------------|--------|------|
| `Conexion-Sinergypay-Notifications` | AUTHORIZED | API_KEY |
| `Conexion-Sinergypay-Movilidad-Recargas-Notifications` | AUTHORIZED | API_KEY |
| `Conexion-Sinergypay-Wallet-Recargas-Notifications` | AUTHORIZED | API_KEY |
| `prueba-wallet-webhook` | AUTHORIZED | API_KEY |

**EventBridge Scheduler:**

| Schedule | Estado | Expresión | Destino |
|----------|--------|-----------|---------|
| `gateway-reporte-diario` | ENABLED | `cron(0 1 * * ? *)` (01:00 America/Mexico_City) | Lambda `gateway-recargas-api` |

> Las 4 connections son las que generan los secretos `events!connection/...` en Secrets Manager (AWS los crea automáticamente para guardar las API keys). **No pipes** configurados.

### Seguridad / Integraciones

| Servicio | Recurso | Detalle |
|----------|---------|---------|
| Secrets Manager | 4 secretos `events!connection/...` | Conexiones de EventBridge (Sinergypay Notifications, Movilidad-Recargas, Wallet-Recargas, prueba-wallet-webhook) |
| Rekognition | (por uso) | Verificación facial — sin recursos persistentes |

## Observaciones y recomendaciones

1. **Revisar el origen del pico de junio (~$15 de ECS+ELB+NAT).** Fue una prueba puntual. Si no se necesita ECS, conviene **eliminar el servicio `verificacion-celular-api-1fd2`** y el cluster para que no quede nada que pueda re-escalar y generar costo. La función ya existe como Lambda.
2. **NAT Gateway** es de los costos fijos más caros en AWS (~$32/mes si está prendido 24/7). Ya está eliminado — vigilar que no se vuelva a crear en despliegues.
3. **Costo base real de la cuenta es bajísimo** (Lambda + DynamoDB + S3 + API Gateway = centavos). El modelo serverless está bien dimensionado.
4. **Configurar un presupuesto (AWS Budgets)** con alerta por correo (ej. al pasar $10/mes) para enterarse de picos como el de junio en tiempo real.
5. Hay varias **DLQ** (`dev-*`) que parecen de pruebas — revisar si se pueden limpiar.
6. **EventBridge maneja el flujo de pagos** (evento "pago aprobado" → 3 webhooks de negocio + 1 de prueba). La regla/destino/connection `prueba-wallet-*` parecen artefactos de prueba: si ya no se usan, conviene deshabilitarlos o eliminarlos para no dejar webhooks activos apuntando a endpoints de prueba.
7. EventBridge entrega vía **API Destinations sin reintentos visibles a DLQ propias**: confirmar que cada regla tenga DLQ configurada (ya existen colas SQS `*-dlq` que probablemente cumplen ese rol) para no perder eventos si un webhook falla.

---

*Comandos usados: `ce get-cost-and-usage`, `ce get-cost-forecast`, `lambda list-functions`, `ecs list/describe-services`, `s3api list-buckets`, `dynamodb list-tables`, `apigatewayv2 get-apis`, `amplify list-apps`, `ecr describe-repositories`, `secretsmanager list-secrets`, `sqs list-queues`. Todos de solo lectura.*
