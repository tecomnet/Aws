# Matriz de Permisos

Vista rápida de **quién tiene acceso a qué**. Es la fuente principal para auditorías de acceso.

| Persona / Rol | Cuenta | Servicio / Recurso | Nivel de acceso | Vía (grupo/rol/política) | Aprobado por | Fecha |
|---------------|--------|--------------------|-----------------|--------------------------|--------------|-------|
| Nombre Apellido | tecomnet-prod | S3 | Lectura | grupo desarrolladores | — | 2026-01-01 |

## Niveles de acceso

- **Lectura**: solo consultar.
- **Escritura**: crear/modificar recursos.
- **Admin**: control total sobre el servicio.

## Proceso

1. Toda solicitud de acceso se registra primero con la [plantilla de acceso](../plantillas/plantilla-acceso.md).
2. Una vez aprobada y aplicada en AWS, se agrega una fila a esta matriz.
3. Al revocar un acceso, marcar la fila como revocada (no borrar, para mantener historial) o mover a una sección de "Accesos revocados".
