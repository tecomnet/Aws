# Grupos IAM

Grupos IAM y las políticas que tienen asignadas.

| Grupo | Cuenta | Políticas asignadas | Descripción | Miembros |
|-------|--------|---------------------|-------------|----------|
| desarrolladores | tecomnet-prod | AmazonS3ReadOnlyAccess | Acceso de lectura para devs | ejemplo.usuario |
| administradores | tecomnet-prod | AdministratorAccess | Acceso total | — |

## Notas

- Preferir asignar permisos a **grupos** en vez de a usuarios individuales.
- Documentar el propósito de cada grupo para mantener el principio de mínimo privilegio.
