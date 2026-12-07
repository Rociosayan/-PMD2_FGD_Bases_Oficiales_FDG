# Banco CrediAndes

**Sector:** Finanzas  |  **Código del caso:** `02_banco_crediandes`

## Contexto
Banco CrediAndes es una banco de microfinanzas con agencias en Lima Norte y Callao. Registra a sus clientes, su personal,
su catálogo de productos financieros, las operaciones del negocio, los pagos y las incidencias.
La dirección necesita **ordenar, auditar y gobernar** estos datos (semanas 9 a 15 del curso).

## Archivos
- `02_banco_crediandes.db` — base SQLite oficial del caso.
- `schema.sql` — estructura de las 8 tablas y sus claves.
- `csv/` — cada tabla exportada a CSV (carga alternativa).
- `diccionario_datos.csv` — metadatos: tabla, columna, tipo, clave y sensibilidad.

## Tablas
| Tabla | Descripción |
|---|---|
| `sedes` | Locales / puntos de atención. |
| `empleados` | Personal (incluye datos personales y sueldo). |
| `clientes` | Clientes — incluye datos personales y el dato confidencial financiero `saldo_cuenta`. |
| `productos_servicios` | Catálogo de productos financieros. |
| `operaciones` | Transacciones (tabla de hechos). |
| `detalle_operacion` | Líneas por operación (N:M con productos). |
| `pagos` | Pagos por operación. |
| `incidencias` | Reclamos / observaciones. |

> ⚠️ **Aviso:** la base contiene, de forma intencional, problemas de calidad
> (nulos, duplicados, inconsistencias, valores inválidos, huérfanos y formatos mezclados)
> y **datos personales/sensibles** para que el equipo los audite y proponga gobierno de datos.
> Los datos son ficticios.

## Abrir y continuar en Google Colab

[**Abrir el cuaderno de Banco CrediAndes en Colab**](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/02_banco_crediandes/inicio_colab.ipynb)

Ejecuta la primera celda para cargar la base de este caso y preparar una copia de trabajo. Guarda una copia del cuaderno en tu Drive para conservar tus cambios.

## Carga manual en Google Colab
```python
import requests, sqlite3, pandas as pd
caso = "02_banco_crediandes"
url = "https://raw.githubusercontent.com/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/main/casos/estudiantes/02_banco_crediandes/02_banco_crediandes.db"
open("base.sqlite","wb").write(requests.get(url).content)
conn = sqlite3.connect("base.sqlite")
display(pd.read_sql_query("SELECT name FROM sqlite_master WHERE type='table' ORDER BY name", conn))
```
