# Carbon Tracker

Carbon Tracker es una aplicacion de escritorio en Python para cargar un archivo Excel y procesar datos de emisiones de CO2 mediante una interfaz grafica.

## Archivos definitivos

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

## Posibles mejoras

- Permitir que el usuario ingrese el nivel de consulta desde la interfaz.
- Conectar los datos procesados al grafico y al PDF de forma dinamica.
- Separar la generacion de PDF en un modulo propio.
