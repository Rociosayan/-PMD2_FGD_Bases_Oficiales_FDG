# LogiExpress Urbano

**Sector:** Logística y reparto  |  **Código del caso:** `06_logiexpress_urbano`

## Contexto
LogiExpress Urbano es una operador de última milla con centros de distribución en Lima. Registra a sus clientes, su personal,
su catálogo de servicios de envío, las operaciones del negocio, los pagos y las incidencias.
La dirección necesita **ordenar, auditar y gobernar** estos datos (semanas 9 a 15 del curso).

## Archivos
- `06_logiexpress_urbano.db` — base SQLite oficial del caso.
- `schema.sql` — estructura de las 8 tablas y sus claves.
- `csv/` — cada tabla exportada a CSV (carga alternativa).
- `diccionario_datos.csv` — metadatos: tabla, columna, tipo, clave y sensibilidad.

## Tablas
| Tabla | Descripción |
|---|---|
| `sedes` | Locales / puntos de atención. |
| `empleados` | Personal (incluye datos personales y sueldo). |
| `clientes` | Clientes — incluye datos personales y el dato personal restringido de entrega `direccion_entrega`. |
| `productos_servicios` | Catálogo de servicios de envío. |
| `operaciones` | Transacciones (tabla de hechos). |
| `detalle_operacion` | Líneas por operación (N:M con productos). |
| `pagos` | Pagos por operación. |
| `incidencias` | Reclamos / observaciones. |

> ⚠️ **Aviso:** la base contiene, de forma intencional, problemas de calidad
> (nulos, duplicados, inconsistencias, valores inválidos, huérfanos y formatos mezclados)
> y **datos personales/sensibles** para que el equipo los audite y proponga gobierno de datos.
> Los datos son ficticios.

## Abrir y continuar en Google Colab

[**Abrir el cuaderno de LogiExpress Urbano en Colab**](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/06_logiexpress_urbano/inicio_colab.ipynb)

Ejecuta la primera celda para cargar la base de este caso y preparar una copia de trabajo. Guarda una copia del cuaderno en tu Drive para conservar tus cambios.

## Carga manual en Google Colab
```python
import requests, sqlite3, pandas as pd
caso = "06_logiexpress_urbano"
url = "https://raw.githubusercontent.com/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/main/casos/estudiantes/06_logiexpress_urbano/06_logiexpress_urbano.db"
open("base.sqlite","wb").write(requests.get(url).content)
conn = sqlite3.connect("base.sqlite")
display(pd.read_sql_query("SELECT name FROM sqlite_master WHERE type='table' ORDER BY name", conn))
```
