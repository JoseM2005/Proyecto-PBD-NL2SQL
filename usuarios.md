<!-- docs/usuarios.md -->
# Tabla: usuarios

Almacena los usuarios registrados en el sistema y su consumo/asignación.

## Columnas
- `cod` (VARCHAR2(3), PK): código identificador del usuario (ej. 'U01').
- `nombre` (VARCHAR2(12)): nombre del usuario.
- `fechaalta` (DATE): fecha en la que el usuario se dio de alta.
- `cp` (VARCHAR2(5)): código postal del usuario.
- `sexo` (VARCHAR2(1)): sexo del usuario. Valores habituales: 'H' o 'M'.
- `megabits` (NUMBER(7,2)): ancho de banda o megabits asignados al usuario.
- `servidor` (NUMBER(2), FK -> servidores.codS): código del servidor asignado.

## Relaciones y reglas
- Para obtener datos del servidor de un usuario, hacer JOIN entre `usuarios.servidor` y `servidores.codS`.
