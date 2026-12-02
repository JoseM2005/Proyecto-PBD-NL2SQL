# Tabla / Dataset: callejero_ejes_calles

Contiene los ejes de vías públicas del callejero municipal (predominantemente de Cáceres y sus núcleos de población), con su geometría, denominación, longitud, fecha de alta/aprobación, ficha web, reseña histórica y nombre anterior.

- **Total de registros:** 983 filas.
- **Formato de fechas en `fecha_de_a`:** cadenas de texto en formato `DD/MM/YYYY` (ej. `17/06/2004`). Hay 506 valores nulos/vacíos.

## Columnas

- `FID` (TEXT): identificador único de la entidad/registro en el dataset (ej. `'callejero_ejes_calles.1'`). 983 valores únicos, sin nulos.
- `geom` (TEXT): geometría espacial en formato WKT (`MULTILINESTRING (...)` con coordenadas). 983 valores únicos, sin nulos.
- `tipo_via` (TEXT): tipo de vía en mayúsculas. Valores presentes y frecuencia:
  - `CALLE` (840)
  - `PLAZA` (52)
  - `AVDA` (47)
  - `CTRA` (9) — carretera
  - `RONDA` (9)
  - `CUSTA` (7)
  - `TRVA` (5) — travesía
  - `PASEO` (4)
  - `CLLON` (4) — callejón
  - `PLZLA` (4) — plazuela
  - `TRASE` (1)
  - `BARRO` (1)
- `nombre_via` (TEXT): denominación oficial de la vía en mayúsculas (ej. `'DE TRUJILLO'`, `'PIZARRO'`, `'CASTRA CAECILIA'`). 960 valores únicos, sin nulos.
- `codigo_via` (INTEGER): código numérico identificador de la vía (ej. `514`, `1393`). 977 valores únicos, sin nulos.
- `nucleo` (TEXT): núcleo de población en mayúsculas. Valores presentes y frecuencia:
  - `CACERES` (952)
  - `VALDESALOR` (11)
  - `RINCON DE BALLESTEROS` (11)
  - `ESTACION DE ARROYO-MALPARTIDA` (6)
  - `ESTACION ARROYO-MALPARTIDA` (3) — ojo: aparece escrito con y sin la preposición `DE`.
- `longitud` (FLOAT): longitud de la vía (valor numérico decimal, ej. `23167.83`, `103.13`). 924 valores únicos, sin nulos.
- `fecha_de_a` (TEXT / DATE): fecha asociada a la vía (alta/aprobación) en formato `DD/MM/YYYY`. Tiene 506 valores nulos.
- `web` (TEXT): URL de la ficha SIG municipal (ej. `'http://sig.caceres.es/serweb/fichasig/fichacalle.php?codigo=514'`). 977 valores únicos, sin nulos.
- `historia` (TEXT): texto descriptivo o histórico sobre el nombre o lugar de la vía. Tiene 127 valores nulos.
- `nombre_ant` (TEXT): denominación anterior que tuvo la vía (ej. `'"DON JUAN SOLANAS" Y "SOLANAS"'`, `'ESPIRITU SANTO'`). Tiene 825 valores nulos.
- `mslink` (INTEGER): identificador interno de enlace SIG (ej. `1930`). 977 valores únicos, sin nulos.
- `mapid` (INTEGER): identificador de mapa. En este dataset vale `3` en todos los registros (983 filas).

## Reglas y notas para generar SQL

- Los textos de `tipo_via`, `nombre_via`, `nucleo` y `nombre_ant` están en **mayúsculas** en los datos: al filtrar por texto o buscar nombres, conviene usar comparaciones insensibles a mayúsculas/minúsculas (ej. `UPPER(nombre_via) LIKE '%PIZARRO%'` o `nombre_via ILIKE '%pizarro%'` según el motor SQL).
- En `nucleo`, para referirse a la estación de Arroyo-Malpartida conviene tener en cuenta tanto `'ESTACION DE ARROYO-MALPARTIDA'` como `'ESTACION ARROYO-MALPARTIDA'` si se busca por coincidencia exacta.
- Para consultas sobre vías con nombre anterior o con fecha registrada, filtrar `WHERE nombre_ant IS NOT NULL` o `WHERE fecha_de_a IS NOT NULL` según corresponda.
- `longitud` es numérica (`REAL`/`FLOAT`/`NUMERIC`); para las vías más largas se ordena con `ORDER BY longitud DESC`.
