# Control de AWS — TecomNet

Repositorio para llevar el control y la documentación de la infraestructura, cuentas, usuarios, roles y permisos de AWS de TecomNet.

> ⚠️ **Importante:** Este repositorio es **solo documentación e inventario**. Nunca subir credenciales, llaves de acceso (`accessKeys.csv`), archivos `.pem`, ni archivos `.env`. El `.gitignore` ya bloquea los formatos más comunes, pero revisa siempre antes de hacer commit.

## Estructura

| Carpeta | Contenido |
|---------|-----------|
| [`cuentas/`](cuentas/) | Inventario de cuentas AWS (IDs, alias, responsable, entorno) |
| [`iam/`](iam/) | Usuarios, grupos, roles y políticas IAM |
| [`permisos/`](permisos/) | Matriz de permisos: quién tiene acceso a qué |
| [`servicios/`](servicios/) | Inventario de servicios en uso (EC2, S3, RDS, Lambda, etc.) |
| [`plantillas/`](plantillas/) | Plantillas para solicitar/registrar accesos |

## Cómo usar este repo

1. Cada cambio de acceso o permiso en AWS se documenta aquí mediante un commit.
2. Usar las [plantillas](plantillas/) para registrar nuevas solicitudes de acceso.
3. Mantener actualizada la [matriz de permisos](permisos/matriz-permisos.md).
4. El historial de git sirve como **bitácora de auditoría** de los cambios.

## Convenciones

- Documentación en español, en formato Markdown.
- Un commit por cambio lógico, con mensaje descriptivo (ej. `iam: agrega rol lectura-s3 para usuario juan`).
- No registrar contraseñas ni secretos; solo referencias (nombre del usuario, ARN, política aplicada).
