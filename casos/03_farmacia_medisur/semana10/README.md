# Semana 10 · Resultado del ETL de MediSur

`medisur_destino.db` es la base **destino** que se obtiene al ejecutar el núcleo del
Laboratorio Dirigido N.º 10 (`LAB-D10-FGD-2026II-ESTUDIANTE`) sobre la base de origen
`../03_farmacia_medisur.db`.

Se publica aquí para que el Laboratorio Dirigido N.º 11 (metadatos) arranque desde el
resultado de la semana anterior sin repetir la limpieza ni el ETL, y para que quien no
conserve su archivo pueda continuar el curso.

## Cómo se generó

Se ejecutaron las celdas 1 a 7 del LAB-D10 (extracción, diagnóstico, transformación,
carga, validación, procedimiento equivalente e integración del CSV del repositorio).
**No** se ejecutaron los tres retos del laboratorio: el reto 2 incorpora un lote
simulado que no proviene de la base publicada, y no debe formar parte del archivo
oficial.

## Qué contiene

Trece tablas y 99 columnas, en dos grupos:

| Grupo | Tablas | Columnas |
|---|---|---|
| Negocio | `sedes`, `empleados`, `clientes`, `productos_servicios`, `operaciones`, `detalle_operacion`, `pagos`, `incidencias` | 62 |
| Control del ETL | `etl_corridas`, `etl_log`, `rechazados`, `duplicados`, `stg_operaciones` | 37 |

Filas cargadas:

| Tabla | Filas |
|---|---|
| sedes | 6 |
| empleados | 40 |
| clientes | 202 |
| productos_servicios | 30 |
| operaciones | 987 |
| detalle_operacion | 2 489 |
| pagos | 977 |
| incidencias | 153 |
| rechazados | 112 |
| duplicados | 25 |

`etl_corridas` registra dos corridas: la carga inicial desde la base de GitHub y la
reintegración del CSV del repositorio, que no agrega filas de negocio porque la carga
es idempotente.

El diccionario oficial (`../diccionario_datos.csv`) documenta las 62 columnas de
negocio. Las 37 columnas de control del ETL no están en el diccionario: su
documentación de negocio es trabajo de la Semana 11.

## Carga en Google Colab

```python
import urllib.request, sqlite3, pandas as pd

URL = ("https://raw.githubusercontent.com/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/"
       "main/casos/03_farmacia_medisur/semana10/medisur_destino.db")
urllib.request.urlretrieve(URL, "medisur_destino.db")

destino = sqlite3.connect("medisur_destino.db")
print(pd.read_sql("SELECT name FROM sqlite_master WHERE type='table' ORDER BY name", destino))
```

Los datos son ficticios.
