# CarbonTracker

<p align="center">
  <img src="docs/readme/banner.jpg" alt="CarbonTracker, aplicación de escritorio para analizar emisiones de CO2 desde Excel" width="100%">
</p>

<p align="center">
  <strong>Aplicación de escritorio en Python para importar emisiones desde Excel, procesar la jerarquía del producto y generar un informe PDF.</strong>
</p>

<p align="center">
  HackaTec 2025 · ITNL · TecNM · ZF Group
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10">
  <img src="https://img.shields.io/badge/CustomTkinter-escritorio-0057b7?style=for-the-badge" alt="CustomTkinter">
  <img src="https://img.shields.io/badge/Pandas-datos-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Matplotlib-gráfico-11557c?style=for-the-badge&logo=matplotlib&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Salida-PDF-d71920?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Salida PDF">
</p>

---

## Qué es

**CarbonTracker** es un prototipo de escritorio que convierte una hoja de cálculo de emisiones en dos salidas legibles:

- una tabla procesada en consola con emisiones por nivel jerárquico;
- un informe PDF con un gráfico de distribución y su leyenda.

La interfaz permite seleccionar un archivo `.xlsx`, muestra un gráfico circular y ofrece un botón para abrir el informe generado. El proyecto fue desarrollado para **ZF Group** en el marco de **HackaTec 2025**, etapa local del **ITNL**, y utiliza la identidad visual de ZF.

## Vista del proyecto

| Interfaz de escritorio | Gráfico por sector incluido |
| --- | --- |
| [![Interfaz de CarbonTracker](docs/readme/01-interfaz.png)](docs/readme/01-interfaz.png) | [![Gráfico de emisiones por sector](docs/readme/02-grafico-sector.png)](docs/readme/02-grafico-sector.png) |

<p align="center">
  <img src="docs/readme/03-informe-emisiones.png" alt="Informe de emisiones de CO2 generado en PDF" width="62%">
</p>

> La interfaz abre con el logo de ZF y el botón para importar el archivo. El informe PDF incluye título, gráfico circular y leyenda de componentes.

## Flujo de uso

1. Ejecuta la aplicación desde la raíz del proyecto.
2. Pulsa **Importar archivo .xlsx**.
3. Selecciona un libro con la estructura esperada, por ejemplo [`BDD.xlsx`](./BDD.xlsx).
4. `programa.py` recorre la jerarquía, calcula las emisiones del nivel 2 y del nivel 3 y las imprime en consola.
5. La interfaz muestra el panel del nivel, el gráfico circular y el botón **Abrir PDF**.
6. El informe queda guardado como `Informe_Emisiones_CO2.pdf` en la carpeta de trabajo.

## Datos de ejemplo

El archivo de ejemplo [`BDD.xlsx`](./BDD.xlsx) tiene 2,124 filas y 16 columnas. La lógica actual omite las primeras cuatro filas de encabezado y toma la última columna como emisión.

Con la configuración actual (`nivel_consulta = 2`), algunas filas del resultado son:

| Elemento | Nivel | Emisión (kg CO2 eq.) | % del producto |
| --- | ---: | ---: | ---: |
| Part 1 | 2 | 337.672258 | 99.9996% |
| Component E | 3 | 193.926285 | 57.4301% |
| Component F | 3 | 66.947742 | 19.8262% |
| Component H | 3 | 33.463398 | 9.9100% |
| Component B | 3 | 15.803459 | 4.6801% |

El total del producto en la hoja es `337.673613` kg CO2 eq. La tabla completa se muestra en la terminal al importar el archivo.

## Stack

- **Python 3.10** como lenguaje principal.
- **CustomTkinter** para la interfaz de escritorio.
- **Pandas** para leer el archivo Excel y procesar la jerarquía.
- **openpyxl** como motor de lectura de `.xlsx` para Pandas.
- **Matplotlib** para el gráfico circular.
- **Pillow** para cargar el logotipo en la interfaz.
- **fpdf** para generar el informe PDF.
- **PyPDF2** importado como dependencia preparada para trabajo futuro con PDF.
- **Tkinter** para el diálogo de selección de archivos.

## Estructura del proyecto

```text
Carbon Tracker/
|-- interfaz.py                    Aplicación de escritorio y flujo de UI
|-- programa.py                    Procesamiento de la jerarquía de emisiones
|-- imagenes/
|   `-- zf.png                     Logotipo de ZF
|-- BDD.xlsx                       Libro de ejemplo con datos de emisiones
|-- prueba.xlsx                    Archivo de prueba de estructura
|-- Informe_Emisiones_CO2.pdf      Ejemplo de informe generado
|-- grafico_emisiones.pdf          Ejemplo de gráfico por sector
|-- docs/readme/                   Capturas e imágenes de este README
`-- 00 Formato definicion...pdf    Lineamientos del reto HackaTec 2025
```

## Instalación

### Requisitos

- Python 3.10 o superior.
- Windows para ejecutar la interfaz tal como se probó (Python 3.10.11).
- Las dependencias de Python del proyecto.

### Dependencias

```bash
pip install pandas openpyxl customtkinter matplotlib pillow fpdf PyPDF2
```

`openpyxl` es necesario para que Pandas pueda leer archivos `.xlsx`.

### Ejecutar

Desde la raíz del proyecto, para que la aplicación encuentre `imagenes/zf.png`:

```bash
python interfaz.py
```

Luego pulsa **Importar archivo .xlsx** y selecciona [`BDD.xlsx`](./BDD.xlsx).

## Estructura esperada del Excel

La lógica de `programa.py` asume lo siguiente:

- las primeras cuatro filas son encabezados y se ignoran;
- las columnas iniciales contienen la jerarquía del producto, desde la categoría raíz hasta el componente;
- la última columna contiene la emisión asociada a cada fila;
- las filas con valores vacíos en las columnas intermedias representan nodos de un nivel superior;
- el nivel se calcula contando las columnas jerárquicas no vacías de cada fila, menos uno.

El cálculo actual está fijado en `nivel_consulta = 2`, por lo que se imprimen las filas de nivel 2 y 3, junto con su porcentaje respecto al producto y, cuando aplica, su porcentaje respecto al padre.

## Salidas

### Consola

Al importar el archivo, `programa.logica()` imprime un `DataFrame` con estas columnas:

```text
Nombre | Emision | Porcentaje Total | Porcentaje Padre | Nivel
```

Esta es la parte del proyecto que ya procesa el archivo Excel real.

### Interfaz

La ventana de `interfaz.py` muestra:

- el botón para importar el `.xlsx`;
- el campo **Ingrese el nivel** y el botón **Buscar**;
- el gráfico circular con la distribución de componentes;
- el botón **Abrir PDF**.

### Informe PDF

El archivo `Informe_Emisiones_CO2.pdf` se genera automáticamente al importar un archivo e incluye:

- título del informe;
- gráfico circular;
- leyenda con el color y porcentaje de cada componente.

El PDF se abre con el navegador predeterminado mediante una URL `file://`.

## Estado actual y limitaciones

Este repositorio es un **prototipo funcional**. Conviene conocer estos puntos antes de utilizarlo:

- El cálculo de emisiones de `programa.py` imprime el resultado en consola; todavía no devuelve el `DataFrame` a la interfaz.
- El gráfico de la interfaz y el PDF usan una lista de ejemplo con cinco componentes al 20% cada uno. Aún no consumen los componentes reales calculados desde el Excel.
- El campo **Ingrese el nivel** y el botón **Buscar** están presentes en la interfaz, pero no están conectados a la lógica.
- El nivel de consulta está fijo en `nivel_consulta = 2`.
- [`grafico_emisiones.pdf`](./grafico_emisiones.pdf) es una salida de ejemplo por sector (industria, transporte, energía, agricultura y residencial) y no se regenera con el flujo actual.
- **Abrir PDF** abre el archivo y termina la aplicación con `exit()`.
- No hay pruebas automatizadas ni archivo `requirements.txt`.

## Posibles mejoras

- Permitir que el usuario escriba y ejecute el nivel de consulta desde la interfaz.
- Hacer que `programa.logica()` devuelva el `DataFrame` procesado.
- Construir el gráfico circular con los datos reales del Excel.
- Generar el PDF desde el mismo resultado que alimenta la interfaz.
- Añadir pruebas para el cálculo de niveles, porcentajes y lectura del Excel.
- Incorporar `requirements.txt` y un ejecutable para Windows.
- Agregar más reportes por nivel, producto o sector.

## Créditos

- **HackaTec 2025**
- **ITNL / TecNM**
- **ZF Group**
- Equipo desarrollador del proyecto CarbonTracker

## Licencia

Proyecto académico desarrollado para ZF Group en HackaTec 2025 (etapa local del ITNL). El repositorio no incluye un archivo `LICENSE`; consulta al equipo antes de reutilizar el código.
