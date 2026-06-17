# Políticas IAM

Registro de políticas, tanto **administradas por AWS** como **personalizadas (custom)**.

## Políticas administradas por AWS en uso

| Política | Usada por | Notas |
|----------|-----------|-------|
| AdministratorAccess | grupo administradores | Acceso total — usar con cuidado |
| AmazonS3ReadOnlyAccess | grupo desarrolladores | Lectura de buckets |

## Políticas personalizadas

| Nombre | Cuenta | Recursos / acciones | Asignada a | Descripción |
|--------|--------|---------------------|------------|-------------|
| ejemplo-s3-bucket-especifico | tecomnet-prod | s3:GetObject sobre `mi-bucket/*` | rol ejemplo-ec2-s3 | Acceso a un solo bucket |

## Notas

- Para políticas personalizadas, considerar guardar el JSON de la política en un archivo dentro de `iam/politicas-json/` (sin secretos).
- Aplicar el principio de **mínimo privilegio**: otorgar solo las acciones y recursos necesarios.
