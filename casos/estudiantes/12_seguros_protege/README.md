# Seguros Protege

**Sector:** Seguros  |  **Código del caso:** `12_seguros_protege`

## Contexto
Seguros Protege es una aseguradora con corredores en Lima y provincias. Registra a sus asegurados, su personal,
su catálogo de pólizas y planes, las operaciones del negocio, los pagos y las incidencias.
La dirección necesita **ordenar, auditar y gobernar** estos datos (semanas 9 a 15 del curso).

## Archivos
- `12_seguros_protege.db` — base SQLite oficial del caso.
- `schema.sql` — estructura de las 8 tablas y sus claves.
- `csv/` — cada tabla exportada a CSV (carga alternativa).
- `diccionario_datos.csv` — metadatos: tabla, columna, tipo, clave y sensibilidad.

## Tablas
| Tabla | Descripción |
|---|---|
| `sedes` | Locales / puntos de atención. |
| `empleados` | Personal (incluye datos personales y sueldo). |
| `clientes` | Asegurados — incluye datos personales y el dato confidencial financiero `monto_asegurado`. |
| `productos_servicios` | Catálogo de pólizas y planes. |
| `operaciones` | Transacciones (tabla de hechos). |
| `detalle_operacion` | Líneas por operación (N:M con productos). |
| `pagos` | Pagos por operación. |
| `incidencias` | Reclamos / observaciones. |

> ⚠️ **Aviso:** la base contiene, de forma intencional, problemas de calidad
> (nulos, duplicados, inconsistencias, valores inválidos, huérfanos y formatos mezclados)
> y **datos personales/sensibles** para que el equipo los audite y proponga gobierno de datos.
> Los datos son ficticios.

## Abrir y continuar en Google Colab

[**Abrir el cuaderno de Seguros Protege en Colab**](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/12_seguros_protege/inicio_colab.ipynb)

Ejecuta la primera celda para cargar la base de este caso y preparar una copia de trabajo. Guarda una copia del cuaderno en tu Drive para conservar tus cambios.

## Carga manual en Google Colab
```python
import requests, sqlite3, pandas as pd
caso = "12_seguros_protege"
url = "https://raw.githubusercontent.com/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/main/casos/estudiantes/12_seguros_protege/12_seguros_protege.db"
open("base.sqlite","wb").write(requests.get(url).content)
conn = sqlite3.connect("base.sqlite")
display(pd.read_sql_query("SELECT name FROM sqlite_master WHERE type='table' ORDER BY name", conn))
```
