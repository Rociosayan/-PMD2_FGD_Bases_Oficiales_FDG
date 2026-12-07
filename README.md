# PMD2_FGD_Bases_Oficiales_FDG

Repositorio oficial de bases SQLite para el PMD2 del curso **Fundamentos de Gestión de Datos**.

La carpeta `casos/03_farmacia_medisur/` contiene el caso de demostración. Los otros catorce casos están en `casos/estudiantes/`. Cada caso contiene:

- una base SQLite (`.db`) con ocho tablas relacionadas;
- el esquema completo (`schema.sql`);
- un CSV por tabla para carga alternativa;
- el diccionario de datos (`diccionario_datos.csv`);
- un README con el contexto y el código de carga para Google Colab;
- en cada caso estudiantil, un cuaderno `inicio_colab.ipynb` listo para abrir en Colab.

Las bases incluyen datos ficticios contextualizados por sector y anomalías controladas para las prácticas de calidad, seguridad y gobierno de datos.

## Cuadernos de los estudiantes

En la tabla de casos, **Abrir Colab** lleva al cuaderno propio de cada grupo. La primera celda carga su base oficial y prepara una copia de trabajo. Para conservar el avance, cada grupo debe guardar una copia del cuaderno en Drive. MediSur sigue como caso de demostración.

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
| `01_clinica_vitalsalud` | Clínica VitalSalud | [Archivos](casos/estudiantes/01_clinica_vitalsalud/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/01_clinica_vitalsalud/inicio_colab.ipynb) |
| `02_banco_crediandes` | Banco CrediAndes | [Archivos](casos/estudiantes/02_banco_crediandes/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/02_banco_crediandes/inicio_colab.ipynb) |
| `03_farmacia_medisur` | Farmacia MediSur | [Abrir](casos/03_farmacia_medisur/) |
| `04_vet_cuidapatas` | Veterinaria CuidaPatas | [Archivos](casos/estudiantes/04_vet_cuidapatas/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/04_vet_cuidapatas/inicio_colab.ipynb) |
| `05_hotel_andes_stay` | Hotel Andes Stay | [Archivos](casos/estudiantes/05_hotel_andes_stay/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/05_hotel_andes_stay/inicio_colab.ipynb) |
| `06_logiexpress_urbano` | LogiExpress Urbano | [Archivos](casos/estudiantes/06_logiexpress_urbano/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/06_logiexpress_urbano/inicio_colab.ipynb) |
| `07_universidad_aula360` | Universidad Aula360 | [Archivos](casos/estudiantes/07_universidad_aula360/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/07_universidad_aula360/inicio_colab.ipynb) |
| `08_muni_data` | Municipalidad MuniData | [Archivos](casos/estudiantes/08_muni_data/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/08_muni_data/inicio_colab.ipynb) |
| `09_retail_online_market` | Retail Online Market | [Archivos](casos/estudiantes/09_retail_online_market/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/09_retail_online_market/inicio_colab.ipynb) |
| `10_agroexport_sol` | AgroExport Sol | [Archivos](casos/estudiantes/10_agroexport_sol/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/10_agroexport_sol/inicio_colab.ipynb) |
| `11_energyhome_servicios` | EnergyHome Servicios | [Archivos](casos/estudiantes/11_energyhome_servicios/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/11_energyhome_servicios/inicio_colab.ipynb) |
| `12_seguros_protege` | Seguros Protege | [Archivos](casos/estudiantes/12_seguros_protege/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/12_seguros_protege/inicio_colab.ipynb) |
| `13_fastfood_norte` | FastFood Norte | [Archivos](casos/estudiantes/13_fastfood_norte/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/13_fastfood_norte/inicio_colab.ipynb) |
| `14_manufactura_metaltec` | Manufactura MetalTec | [Archivos](casos/estudiantes/14_manufactura_metaltec/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/14_manufactura_metaltec/inicio_colab.ipynb) |
| `15_telconorte_movil` | TelcoNorte Móvil | [Archivos](casos/estudiantes/15_telconorte_movil/) · [Abrir Colab](https://colab.research.google.com/github/Rociosayan/-PMD2_FGD_Bases_Oficiales_FDG/blob/main/casos/estudiantes/15_telconorte_movil/inicio_colab.ipynb) |
