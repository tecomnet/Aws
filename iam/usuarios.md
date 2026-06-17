# Usuarios IAM

Registro de usuarios IAM por cuenta.

| Usuario IAM | Cuenta | Persona real | Grupos | MFA | Acceso consola | Access Keys | Estado |
|-------------|--------|--------------|--------|-----|----------------|-------------|--------|
| ejemplo.usuario | tecomnet-prod | Nombre Apellido | desarrolladores | ✅ | ✅ | ❌ | Activo |

## Notas

- **MFA**: indicar si el usuario tiene activada la autenticación multifactor (obligatorio).
- **Access Keys**: indicar si tiene llaves de acceso programático activas (✅/❌). Nunca pegar las llaves aquí.
- **Estado**: Activo / Suspendido / Eliminado.
- Al dar de baja a una persona: deshabilitar usuario, rotar/eliminar llaves y actualizar este registro.
