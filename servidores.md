<!-- docs/servidores.md -->
# Tabla: servidores

Almacena los servidores disponibles, su porcentaje de uso y su capacidad.

## Columnas
- `codS` (NUMBER(2), PK): código numérico del servidor.
- `nombreS` (VARCHAR2(20)): nombre del servidor.
- `usoS` (NUMBER(5,2)): porcentaje de uso actual del servidor.
- `megabitsS` (NUMBER(9,2)): capacidad en megabits del servidor.

## Relaciones y reglas
- Se relaciona con `usuarios` mediante `servidores.codS = usuarios.servidor`.
