# Roles IAM

Roles IAM y su propósito. Los roles se usan para servicios AWS, acceso entre cuentas y federación.

| Rol | Cuenta | Confianza (quién lo asume) | Políticas | Descripción |
|-----|--------|----------------------------|-----------|-------------|
| ejemplo-lambda-exec | tecomnet-prod | lambda.amazonaws.com | AWSLambdaBasicExecutionRole | Ejecución de funciones Lambda |
| ejemplo-ec2-s3 | tecomnet-prod | ec2.amazonaws.com | AmazonS3ReadOnlyAccess | EC2 con acceso lectura a S3 |

## Notas

- **Confianza**: principal (servicio, cuenta o usuario) autorizado a asumir el rol.
- **ARN**: registrar el ARN completo si se necesita para referencia (ej. `arn:aws:iam::000000000000:role/ejemplo-lambda-exec`).
- Preferir roles sobre llaves de acceso de larga duración siempre que sea posible.
