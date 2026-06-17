# Inventario de Servicios AWS

> 📊 **Inventario real con costos (snapshot 2026-06-17):** ver [`inventario-y-costos.md`](inventario-y-costos.md)

Registro de los servicios AWS en uso, por cuenta y región.

| Servicio | Cuenta | Región | Recurso (nombre/ID) | Propósito | Responsable | Costo aprox. |
|----------|--------|--------|---------------------|-----------|-------------|--------------|
| EC2 | tecomnet-prod | us-east-1 | i-0000000000 | Servidor backend | — | — |
| S3 | tecomnet-prod | us-east-1 | mi-bucket | Almacenamiento de archivos | — | — |
| RDS | tecomnet-prod | us-east-1 | db-instancia | Base de datos | — | — |
| Lambda | tecomnet-prod | us-east-1 | mi-funcion | Procesamiento | — | — |

## Notas

- Registrar también servicios como CloudFront, API Gateway, Cognito, SES, Amplify, etc. según se vayan usando.
- **Región**: importante porque los recursos son regionales.
- Mantener actualizado para control de costos y para saber qué se puede apagar/eliminar.
