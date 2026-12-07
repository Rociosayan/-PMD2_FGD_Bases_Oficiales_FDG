# PMD2_FGD_Bases_Oficiales_FDG

Repositorio oficial de bases SQLite para el PMD2 del curso **Fundamentos de Gestión de Datos**.

La carpeta `casos/03_farmacia_medisur/` contiene el caso de demostración. Los otros catorce casos están en `casos/estudiantes/`. Cada caso contiene:

- una base SQLite (`.db`) con ocho tablas relacionadas;
- el esquema completo (`schema.sql`);
- un CSV por tabla para carga alternativa;
- el diccionario de datos (`diccionario_datos.csv`);
- un README con el contexto y el código de carga para Google Colab.

Las bases incluyen datos ficticios contextualizados por sector y anomalías controladas para las prácticas de calidad, seguridad y gobierno de datos.

## Carga rápida en Google Colab

```python
import requests
import sqlite3
import pandas as pd

caso = "01_clinica_vitalsalud"  # cada equipo cambia su caso
url = f"https://raw.githubusercontent.com/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/main/casos/estudiantes/{caso}/{caso}.db"

r = requests.get(url)
r.raise_for_status()
open("base.sqlite", "wb").write(r.content)

conn = sqlite3.connect("base.sqlite")
tablas = pd.read_sql_query("SELECT name FROM sqlite_schema WHERE type='table' ORDER BY name", conn)
display(tablas)
```

## Modelo común

Cada caso utiliza las tablas `sedes`, `empleados`, `clientes`, `productos_servicios`, `operaciones`, `detalle_operacion`, `pagos` e `incidencias`. Algunos campos de `clientes` cambian según el sector para incorporar el dato específico del caso.

## Clasificación de datos

El campo `sensibilidad` de cada diccionario utiliza cuatro categorías:

- `No sensible`: dato operativo o contextual sin protección especial.
- `Personal`: dato que identifica o puede asociarse con una persona.
- `Confidencial`: dato personal o empresarial que requiere acceso restringido, aunque no sea sensible según la ley.
- `Sensible legal`: dato comprendido en las categorías de protección reforzada, como salud o ingresos económicos.

La última columna de `clientes` es el dato contextual del rubro. Su clasificación depende de su naturaleza y no se considera sensible automáticamente.

## Casos disponibles

| Caso | Nombre | Ruta |
|---|---|---|
| `01_clinica_vitalsalud` | Clínica VitalSalud | [Abrir](casos/estudiantes/01_clinica_vitalsalud/) |
| `02_banco_crediandes` | Banco CrediAndes | [Abrir](casos/estudiantes/02_banco_crediandes/) |
| `03_farmacia_medisur` | Farmacia MediSur | [Abrir](casos/03_farmacia_medisur/) |
| `04_vet_cuidapatas` | Veterinaria CuidaPatas | [Abrir](casos/estudiantes/04_vet_cuidapatas/) |
| `05_hotel_andes_stay` | Hotel Andes Stay | [Abrir](casos/estudiantes/05_hotel_andes_stay/) |
| `06_logiexpress_urbano` | LogiExpress Urbano | [Abrir](casos/estudiantes/06_logiexpress_urbano/) |
| `07_universidad_aula360` | Universidad Aula360 | [Abrir](casos/estudiantes/07_universidad_aula360/) |
| `08_muni_data` | Municipalidad MuniData | [Abrir](casos/estudiantes/08_muni_data/) |
| `09_retail_online_market` | Retail Online Market | [Abrir](casos/estudiantes/09_retail_online_market/) |
| `10_agroexport_sol` | AgroExport Sol | [Abrir](casos/estudiantes/10_agroexport_sol/) |
| `11_energyhome_servicios` | EnergyHome Servicios | [Abrir](casos/estudiantes/11_energyhome_servicios/) |
| `12_seguros_protege` | Seguros Protege | [Abrir](casos/estudiantes/12_seguros_protege/) |
| `13_fastfood_norte` | FastFood Norte | [Abrir](casos/estudiantes/13_fastfood_norte/) |
| `14_manufactura_metaltec` | Manufactura MetalTec | [Abrir](casos/estudiantes/14_manufactura_metaltec/) |
| `15_telconorte_movil` | TelcoNorte Móvil | [Abrir](casos/estudiantes/15_telconorte_movil/) |

