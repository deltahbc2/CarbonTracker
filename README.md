# Carbon Tracker

CarbonTracker es una herramienta diseñada para evaluar y medir las emisiones de carbono asociadas a diversos componentes y procesos. 
Creado para ZF Group en el Hackatec llevado a cabo por el ITNL en su etapa local.
Permite ingresar un archivo de excel y, a través de algoritmos predefinidos, calcula las emisiones estimadas, presentándolas de manera gráfica y comprensible.

## Arquitectura

- [`interfaz.py`](./interfaz.py): entrada principal de la aplicacion. Crea la interfaz, permite cargar el archivo `.xlsx` y lanza el flujo de trabajo.
- [`programa.py`](./programa.py): contiene la logica de procesamiento del archivo Excel y el calculo de emisiones.

## Requisitos

- Python 3.8 o superior
- Dependencias:
  - `pandas`
  - `customtkinter`
  - `matplotlib`
  - `pillow`
  - `fpdf`
  - `PyPDF2`

## Instalacion

```bash
pip install pandas customtkinter matplotlib pillow fpdf PyPDF2
```

## Uso

1. Ejecuta la interfaz principal:

```bash
python interfaz.py
```

2. En la ventana de la aplicacion, haz clic en `Importar archivo .xlsx`.
3. Selecciona el archivo de Excel que contiene los datos.
4. La logica de procesamiento se ejecuta desde `programa.py`.

## Estructura del proyecto

```text
Carbon Tracker/
|-- interfaz.py
|-- programa.py
|-- imagenes/
|   `-- zf.png
|-- BDD.xlsx
|-- prueba.xlsx
```

## Notas

- Los demas scripts del repositorio fueron prototipos o versiones intermedias.
- `programa.py` actualmente usa un nivel fijo de consulta (`nivel_consulta = 2`).
- La interfaz esta pensada para trabajar con archivos `.xlsx` que sigan la estructura esperada por la logica del proyecto.
