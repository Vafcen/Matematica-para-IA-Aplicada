# Matemática para IA Aplicada · Guías y resoluciones de 4 cursos

Material de estudio y práctica en Jupyter Notebook para cuatro cursos de matemática aplicada a la inteligencia artificial y la ciencia de datos, resueltos con Python:

| Materia | Código | Guías | Herramientas principales |
|---|:--:|:--:|---|
| [Álgebra Lineal](#-álgebra-lineal-mat6130) | MAT6130 | 6 | NumPy, pandas, Matplotlib |
| [Cálculo Diferencial](#-cálculo-diferencial-mat3131) | MAT3131 | 6 | SymPy, NumPy, Matplotlib |
| [Estadística Descriptiva](#-estadística-descriptiva-mat4141) | MAT4141 | 8 | pandas, Matplotlib, SciPy |
| [Inferencia Estadística](#-inferencia-estadística-mat4152) | MAT4152 | 7 | SciPy, statsmodels, pandas |

- Las guías de cada carpeta **`Guías/`** están **sin resolver**: descárgalas y desarróllalas desde cero.
- Las **resoluciones** están incluidas para que puedas **autocorregirte** apenas termines cada actividad.

---

## Índice

1. [Estructura del repositorio](#-estructura-del-repositorio)
2. [Resumen de contenidos](#-resumen-de-contenidos)
3. [Instalación local paso a paso](#-instalación-local-paso-a-paso)
4. [Datasets de las actividades](#-datasets-de-las-actividades)
5. [Módulo de funciones gráficas (Álgebra Lineal, Labs 5 y 6)](#-módulo-de-funciones-gráficas-álgebra-lineal-labs-5-y-6)
6. [Alternativa sin instalar nada: Google Colab](#-alternativa-sin-instalar-nada-google-colab)
7. [Cómo trabajar las guías y autocorregirte](#-cómo-trabajar-las-guías-y-autocorregirte)
8. [Problemas frecuentes](#-problemas-frecuentes)
9. [Material de apoyo](#-material-de-apoyo)
10. [Autor](#-autor)

---

## 📂 Estructura del repositorio

Las cuatro materias usan la misma organización de carpetas:

```
.
├── Álgebra Lineal/
│   ├── Guías/              ← Laboratorios en blanco para resolver (.ipynb)
│   ├── Resoluciones/       ← Resoluciones para autocorrección
│   ├── Formularios/        ← Formularios de código para las evaluaciones
│   └── Material de apoyo/  ← Laboratorios en PDF y guías de repaso de las pruebas
├── Cálculo Diferencial/
│   ├── Guías/
│   ├── Resoluciones/
│   └── Formularios/
├── Estadística Descriptiva/
│   ├── Guías/
│   ├── Resoluciones/
│   ├── Formularios/
│   └── Material de apoyo/  ← Ejemplos de código
├── Inferencia Estadística/
│   ├── Guías/
│   ├── Resoluciones/
│   └── Formularios/
├── assets/                 ← Imágenes del README (esquemas de apoyo)
├── requirements.txt        ← Dependencias de Python (sirven para las 4 materias)
├── .gitignore
└── README.md
```

---

## 📘 Resumen de contenidos

### 🔢 Álgebra Lineal (MAT6130)

Seis laboratorios que combinan ejercicios con lápiz y papel (📝) y ejercicios con Python y NumPy (💻/🐍), aplicados a ciencia de datos e inteligencia artificial.

| Lab | Tema | Contenidos principales | Actividades |
|:--:|---|---|:--:|
| 1 | Vectores como representación de información | Componentes y su orden, suma, resta, producto por escalar, norma, distancia euclidiana | 17 |
| 2 | Matrices como organización y operación de datos | Indexación y *slicing*, transpuesta, productos matriz-vector y matriz-matriz, datos externos con pandas | 16 |
| 3 | Sistemas lineales $Ax=b$ en contextos aplicados | Planteamiento de sistemas, `np.linalg.solve`, rango, matriz aumentada, tipo de solución | 16 |
| 4 | Combinación lineal, dependencia y similitud entre registros | Dependencia lineal, redundancia, producto punto, similitud coseno, correlación | 16 |
| 5 | Transformaciones matriciales básicas | Escalamiento, rotación, reflexión, proyección, composición de transformaciones | 17 |
| 6 | Valores propios, vectores propios y direcciones dominantes | $Av=\lambda v$, `np.linalg.eig`, matriz de covarianza, dirección principal de variación (PCA) | 16 |

| Archivo | Contenido |
|---|---|
| `Resoluciones/Soluciones_Lab1_MAT6130.ipynb` … `Soluciones_Lab6_MAT6130.ipynb` | Desarrollo completo de cada laboratorio |
| `Formularios/Formulario_EA1_MAT6130.ipynb` | Evaluación 1: vectores, norma y distancia, matrices, *slicing*, operaciones y pandas + NumPy |
| `Formularios/Formulario_EA2_MAT6130.ipynb` | Evaluación 2: sistemas y rango, dependencia lineal, comparación de vectores y análisis de datos |
| `Material de apoyo/Laboratorios escritos/` | Los seis laboratorios en PDF |
| `Material de apoyo/Guías de repaso/` | Guías de repaso de las pruebas P2 y P3 con sus resoluciones, ejercicios de valores propios y resumen de matrices de transformación |

### 📈 Cálculo Diferencial (MAT3131)

Seis guías con problemas para resolver a mano (📝) y con Python (💻/🐍), usando principalmente SymPy para el cálculo simbólico.

| Guía | Tema | Contenidos principales | Problemas |
|:--:|---|---|:--:|
| G1 | Funciones y sus gráficas | Dominio contextualizado, funciones lineales, cuadráticas, polinómicas y exponenciales, ReLU, sigmoide, funciones por partes, `polyfit` | 22 |
| G2 | Composición de funciones, límites y continuidad | Funciones compuestas, límites laterales y al infinito, continuidad | 19 |
| G3 | Derivadas de funciones | Reglas de derivación, regla de la cadena, derivadas con SymPy, rectas secantes y tangentes | 15 |
| G4 | Aplicaciones de la derivada | Razón de cambio, segunda derivada, ingreso y costo marginal, recta tangente y aproximación lineal | 15 |
| G5 | Máximos y mínimos | Valores críticos, crecimiento y decrecimiento, criterio de la segunda derivada, extremos globales | 11 |
| G6 | Problemas de optimización | Función objetivo y restricciones, optimización con SymPy, descenso del gradiente | 12 |

| Archivo | Contenido |
|---|---|
| `Resoluciones/Soluciones_G1_MAT3131.ipynb` … `Soluciones_G6_MAT3131.ipynb` | Desarrollo completo de cada guía |
| `Formularios/MAT3131_Formulario_EA1.ipynb` | Funciones con NumPy y SymPy: tablas de valores, ecuaciones, ReLU, sigmoide, funciones por partes, gráficos, composición y límites |
| `Formularios/Formulas Python.ipynb` | Fórmulas básicas de SymPy: variables, polinomios, exponenciales, logaritmos y resolución de ecuaciones |

### 📊 Estadística Descriptiva (MAT4141)

Ocho laboratorios para analizar bases de datos reales con pandas, Matplotlib y SciPy.

| Lab | Tema | Contenidos principales | Actividades |
|:--:|---|---|:--:|
| 1 | Población, muestra y clasificación de variables | Población y muestra, variables cualitativas y cuantitativas, lectura de gráficos | 5 |
| 2 | Tablas de frecuencias | Frecuencias absolutas, relativas y acumuladas, tablas con intervalos (`pd.cut`) | 5 |
| 3 | Gráficos | Gráficos circulares, de barras e histogramas según el tipo de variable | 4 |
| 4 | Medidas de tendencia central y percentiles | Media, mediana, moda, percentiles, `describe()`, análisis por grupos | 4 |
| 5 | Medidas de dispersión | Rango, desviación estándar, coeficiente de variación | 3 |
| 6 | Modelos de regresión lineal | Covarianza, correlación de Pearson, recta de regresión, $R^2$, predicciones | 4 |
| 7 | Probabilidades | Probabilidad simple, conjunta y condicional, tablas de contingencia | 4 |
| 8 | Distribución normal | Asimetría, curtosis, histogramas y probabilidades con la distribución normal | 4 |

| Archivo | Contenido |
|---|---|
| `Resoluciones/Solucionario Lab 1.ipynb` … `Solucionario Lab 8.ipynb` | Desarrollo completo de cada laboratorio |
| `Formularios/Formulario EA1.ipynb` | Evaluación 1: carga de datos, tablas de frecuencia, gráficos y medidas de posición y dispersión |
| `Formularios/Formulario EA2.ipynb` | Evaluación 2: regresión lineal, $R^2$, probabilidades, asimetría, curtosis y distribución normal |
| `Material de apoyo/Ejemplos Modelo Regresión.ipynb` | Ejemplo de gráfico de dispersión, covarianza y correlación |
| `Material de apoyo/Ejemplos probabilidades.ipynb` | Ejemplo de tablas bivariadas con `pd.crosstab` y sus normalizaciones |

> Los ejemplos se incluyen como referencia de código: las bases de datos que utilizan no forman parte del repositorio.

### 📉 Inferencia Estadística (MAT4152)

Siete laboratorios desde la distribución de medias muestrales hasta la regresión lineal múltiple.

| Lab | Tema | Contenidos principales | Actividades |
|:--:|---|---|:--:|
| 1 | Distribución de medias muestrales | Error estándar, Teorema Central del Límite, simulación de muestras | 7 |
| 2 | Intervalos de confianza para la media | IC con $z$ y con $t$ de Student, efecto del tamaño muestral y del nivel de confianza | 7 |
| 3 | Intervalos de confianza para la proporción | Proporción muestral, condiciones de la aproximación normal, margen de error | 7 |
| 4 | Contraste de hipótesis para la media y la proporción | $H_0$ y $H_1$, estadístico de prueba, valor $p$, pruebas unilaterales y bilaterales | 15 |
| 5 | Contraste de hipótesis para dos poblaciones | Diferencia de medias (t de Welch) y diferencia de proporciones | 14 |
| 6 | Regresión lineal simple | Ajuste con `statsmodels`, interpretación de $\beta_0$ y $\beta_1$, valor $p$, $R^2$, residuos | 9 |
| 7 | Regresión lineal múltiple | Tabla OLS, estadístico $F$, $R^2_{aj}$, modelos reducidos y análisis de residuos | 8 |

| Archivo | Contenido |
|---|---|
| `Resoluciones/Soluciones_Laboratorio_1_MAT4152.ipynb` … `Soluciones_Laboratorio_7_MAT4152.ipynb` | Desarrollo completo de cada laboratorio |
| `Formularios/Formulario_MAT4152.ipynb` | Medidas descriptivas, distribución normal, muestreo, intervalos de confianza, contraste de hipótesis y regresión (OLS) |

---

## 💻 Instalación local paso a paso

Una sola instalación sirve para las cuatro materias.

### 1. Requisitos previos

| Herramienta | Versión | Para qué sirve | Descarga |
|---|---|---|---|
| **Python** | 3.10 o superior (recomendado 3.12) | Ejecutar los cuadernos | [python.org/downloads](https://www.python.org/downloads/) |
| **Git** | Cualquier versión reciente | Clonar el repositorio | [git-scm.com/downloads](https://git-scm.com/downloads) |

> **Windows:** al instalar Python, marca la casilla **“Add Python to PATH”**.

Comprueba que ambos quedaron instalados:

```bash
python --version
```

```bash
git --version
```

En Linux y macOS puede que el comando sea `python3` en vez de `python`.

### 2. Clonar el repositorio

```bash
git clone https://github.com/Vafcen/Matematica-para-IA-Aplicada.git
```

```bash
cd Matematica-para-IA-Aplicada
```

> **¿Sin Git?** En GitHub, usa **Code → Download ZIP**, descomprime el archivo y abre una terminal dentro de la carpeta.

### 3. Crear un entorno virtual

Un entorno virtual mantiene las librerías del curso separadas del resto de tu computador.

**Linux / macOS**

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

**Windows (PowerShell)**

```bash
python -m venv .venv
```

```bash
.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la activación, ejecuta primero `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y vuelve a intentarlo. En **CMD** usa `.venv\Scripts\activate.bat`.

Cuando el entorno está activo, la terminal muestra `(.venv)` al inicio de la línea.

### 4. Instalar las dependencias

```bash
pip install --upgrade pip
```

```bash
pip install -r requirements.txt
```

| Paquete | Uso | Materias |
|---|---|---|
| `numpy` | Vectores, matrices, cálculos numéricos y simulación | Todas |
| `pandas` | Cargar bases de datos (Excel o CSV) y trabajar con tablas | Todas |
| `openpyxl` | Lectura de archivos Excel (`.xlsx`) con pandas | Cálculo, Estadística, Inferencia |
| `matplotlib` | Gráficos de funciones, histogramas, dispersión y residuos | Todas |
| `sympy` | Cálculo simbólico: ecuaciones, límites y derivadas | Cálculo, Inferencia |
| `scipy` | Asimetría, curtosis, distribuciones $z$ y $t$, valores $p$ | Estadística, Inferencia |
| `statsmodels` | Modelos de regresión lineal simple y múltiple (tabla OLS) | Inferencia |
| `scikit-learn` | Coeficiente de determinación $R^2$ (`r2_score`) | Estadística, Inferencia |
| `seaborn` | Gráficos de regresión (`regplot`) | Inferencia |
| `ipywidgets` | Gráficos interactivos con deslizadores | Álgebra, Cálculo, Inferencia |
| `jupyterlab`, `notebook`, `ipykernel` | Entorno para abrir y ejecutar los cuadernos | Todas |

> `pandas` queda fijado en la versión 2.x, la misma que usa Google Colab, para que los cuadernos y los formularios se comporten igual en ambos entornos.

<details>
<summary><b>Alternativa con Anaconda / Miniconda</b></summary>

```bash
conda create -n matematica python=3.12 numpy "pandas<3" openpyxl sympy scipy statsmodels scikit-learn matplotlib seaborn ipywidgets jupyterlab notebook ipykernel -c conda-forge
```

```bash
conda activate matematica
```

</details>

### 5. Abrir Jupyter

```bash
jupyter lab
```

Se abrirá el navegador. Entra a la carpeta de la materia, luego a `Guías/`, y abre la guía que quieras resolver. Si prefieres la interfaz clásica, usa `jupyter notebook`.

Para cerrar Jupyter, vuelve a la terminal y presiona `Ctrl + C`. La próxima vez solo necesitas activar el entorno (paso 3) y ejecutar `jupyter lab`.

---

## 📊 Datasets de las actividades

Las bases de datos están alojadas en Google Drive. Los enlaces están en cada guía, y también aquí. **Guárdalas en la misma carpeta que el cuaderno que las usa** (por ejemplo, `Guías/` mientras resuelves, o `Resoluciones/` si quieres ejecutar una resolución). Así funciona directamente:

```python
import pandas as pd
df = pd.read_excel('Base8_1.xlsx')
```

<details>
<summary><b>Álgebra Lineal</b> (actividades 15 y 16 de los Labs 2 a 6)</summary>

| Lab | Actividad | Archivo | Descarga |
|:--:|:--:|---|---|
| 2 | 15 | `L2_A15_caracteristicas_productos.csv` | [Descargar](https://drive.google.com/uc?export=download&id=13npFlJLy3gYDEA05pol-F4jg9ZaWz2QK) |
| 2 | 15 | `L2_A15_ventas_tiendas_productos.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1kdBqYaxMQAilHV5H3juep6_O-oGgfjza) |
| 2 | 16 | `L2_A16_perfiles_recomendacion.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1gyWfyjb99ZmYNrtGuAIrI5u7dKt6IgJ7) |
| 2 | 16 | `L2_A16_valoraciones_usuarios.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1oWf0bII_JRRn8i4xMjS0ByRaIUTMjvej) |
| 3 | 15 | `L3_A15_servicios_tecnologicos.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1_6ZliX6D2BbWd7IWsv22yD58z8TuWnbb) |
| 3 | 16 | `L3_A16_prioridad_tickets.csv` | [Descargar](https://drive.google.com/uc?export=download&id=16Brp-U7Iq1ZYSon0hupELgxjoBXhrpWu) |
| 4 | 15 | `L4_A15_redundancia_clientes.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1a9FtYCQrFwj4XkbpbcZvEH7Wx53VMmTN) |
| 4 | 16 | `L4_A16_similitud_streaming.csv` | [Descargar](https://drive.google.com/uc?export=download&id=10vGxzPMbRH3s3BfuGQ2BeuZe3g2IKWwt) |
| 5 | 15 | `L5_A15_sensores_urbanos.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1LDYWgwUljQXkLCf8mgZKAbDBS3oHu-GM) |
| 5 | 16 | `L5_A16_perfiles_usuarios.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1a4dZYsKp3K_6xxxZeeuEb7V3AA9DSLFd) |
| 6 | 15 | `L6_A15_usuarios_covarianza.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1GfPwrHt6k2C97ySRfd2G8bFEFSYtJs21) |
| 6 | 16 | `L6_A16_latencias_balanceo.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1H9x2yjkpgY5EjL0XvLvNRxklVyFP4NQS) |

</details>

<details>
<summary><b>Cálculo Diferencial</b> (problemas 11 y 12 de la G6)</summary>

| Guía | Problema | Archivo | Descarga |
|:--:|:--:|---|---|
| G6 | 11 | `Base_de_datos_P11.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1rnJSwpUST7C5bu-GYk5PFJJo0bsXmMx6/export?format=xlsx) |
| G6 | 12 | `Base_de_datos_P12.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1GamUhdr-DOqkZxNNaQX9dzhXatWwVxgG/export?format=xlsx) |

Las demás guías entregan los datos directamente en el enunciado.

</details>

<details>
<summary><b>Estadística Descriptiva</b></summary>

| Lab | Actividades | Archivo | Descarga |
|:--:|:--:|---|---|
| 1 | 1 | `Encuesta_uso_redes.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/15PDo62bGOsSoQUg2qIT8OOqe5Y1tJ53T/export?format=xlsx) |
| 1 | 2 | `Problemas_redes.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1tgPbbtaf9svlo35Kjz8kf9z8gAu3o0yC/export?format=xlsx) |
| 2 | 1 | `Base_Netflix.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1E9w_qc7U09eaEcybEw08SOB5-JuIvSlM/export?format=xlsx) |
| 2 | 2 | `Calificaciones.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1Z2mrhxQnGgEfMqKrPyXBBPLnFPg52Woz) |
| 2 | 3 | `Reporte_felicidad_2024.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1bKzL1MFdbfXMy9aYpGNt-SXlTrxEEL_9) |
| 2 | 4 | `Llamadas.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1KtiWhqgBecg_sKsGur_OCog5a0sU69NQ/export?format=xlsx) |
| 2 | 5 | `SIMCE.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1fIGstVw-dQfA5WMq9mvhx3wVOHCXbrpj/export?format=xlsx) |
| 3 | 1, 2 y 3 | `BDActividad_1_2_3L3.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1-oqPhxbNrN3c4BFQjTn_TgMrD67djWEW/export?format=xlsx) |
| 3 | 4 | `BDActividad_4.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1s5Cm1m6xnZhAEqLVuwRba-RrPPX4ueOW) |
| 4 | 1, 2 y 3 | `Actividad_2_3_4.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1O7lb2OqNCSnqJaswSNqmD4HuI0BWfcsP/export?format=xlsx) |
| 4 | 4 | `Actividad_1.csv` | [Descargar](https://drive.google.com/uc?export=download&id=10tm66MrnBpkR1_aY10yxEAudwirzDcJK) |
| 5 | 1, 2 y 3 | `Actividad_1_2_3.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1Ry63iApbDJaY_C1HfR5s-kIX5ldWcGW8) |
| 6 | 1 | `Base6_1.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1bmYIXcn3SPyrJHi6IWzvj2t_fSkn6pyj/export?format=xlsx) |
| 6 | 2 | `Base6_2.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1ATKPCSFq2xcGzEUme2jEHKsSYcaf75LO) |
| 6 | 3 | `Base6_3.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1HQgGNDwDGoDqCU5YECgwNh724iLgUORz/export?format=xlsx) |
| 6 | 4 | `Base6_4.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1hcrtBDxzmLDxjFWzKvvS-4YPgGDT4lfR) |
| 7 | 2 | `Base7_2.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1HBf8V23teQNaeaGkWksi0d-HxZGohUgO/export?format=xlsx) |
| 7 | 3 | `Base7_3.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1x0Zxj-juwv0BXkLIDtKziTNihsL8AVjo/export?format=xlsx) |
| 7 | 4 | `Base7_4.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1MsQUDY51dL6a2s1O4h1i_uucAhliqOIF) |
| 8 | 1 | `Base8_1.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1eJ_4kf_vWJ9PVIzxiq7cN_B7qdZRFy21/export?format=xlsx) |
| 8 | 2 | `Base8_2.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1swwzoHtZu_e_MELga14aekX4iax8Wawq/export?format=xlsx) |
| 8 | 3 | `Base8_3.csv` | [Descargar](https://drive.google.com/uc?export=download&id=10evq5_VmY1Mim6NCl9hugGGzjm5pTE-A) |
| 8 | 4 | `Base8_4.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1x83rV02Af-8UrWEYX1tkQ_Y9w_bS7f_k) |

</details>

<details>
<summary><b>Inferencia Estadística</b></summary>

| Lab | Actividad | Archivo | Descarga |
|:--:|:--:|---|---|
| 1 | 2, 3 y 4 | `G1_A2_poblacion_latencias.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1mTT5xhVctRGs95yoXAG3TbfJbzShpt7J/export?format=xlsx) |
| 1 | 5 | `G1_A5_microservicio_latencias.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1Vj9dSb9MGrW92IWciHlHUNJ93av2kss2/export?format=xlsx) |
| 1 | 6 | `G1_A6_lotes_procesos.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1w2KBq3cXzKfd_3dSXVb5ROsFi_fFQNJI/export?format=xlsx) |
| 2 | 4 | `G2_A4_valoraciones_clientes.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1Y5-tGT4tJ6xh7g_HPy6yTNgQuP0-IX1w/export?format=xlsx) |
| 2 | 5 | `G2_A5_tiempos_espera.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1mlz1mRxZzicrxm5tzXa0LPNNqwf9CslA/export?format=xlsx) |
| 3 | 4 | `G3_A4_tratamiento_salud.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/14jQZkHA1M8iD4-q5KHAL5qydOEso7tCN/export?format=xlsx) |
| 3 | 5 | `G3_A5_opiniones_redes_sociales.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1kRZe090udX45FpcUwJYCHvebpBJu0X9q/export?format=xlsx) |
| 4 | 4 | `G4_A4_hipertension.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1KFZ5poxOX7E8s25-F6ffsWDPYIiwW3GK) |
| 4 | 5 | `G4_A5_latencia.csv` | [Descargar](https://drive.google.com/uc?export=download&id=17khmq84DTgEHlfD3zSzlmqCJb9UKZXwq) |
| 4 | 9 | `G4_A9_acceso_movil_usuarios.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1Pg867uCu0Z0gg2XgIjumJOpMvgwMXyOY/export?format=xlsx) |
| 4 | 10 | `G4_A10_errores_etiquetado.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1qW2hPfrU5UpjCdwnGuyH-G3NoeyaJDmu/export?format=xlsx) |
| 5 | 4 | `G5_A4_consumo_motores.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/154B6V7Ug2Kcd_4fPGTPp1--K-VjinZAV/export?format=xlsx) |
| 5 | 5 | `G5_A5_vitamina_A.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1gfcxetMoDk3Fg_aCFwD87_E5B3n8Zv9j/export?format=xlsx) |
| 5 | 9 | `G5_A9_Compras_online.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1N3DAv9JDKvFTCYbJlL3Zq7WGrlxmceBI) |
| 5 | 10 | `G5_A10_Transporte_publico.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1DLR5JTkw08gN2_oo_8C_rd_zVkXXbHlN) |
| 6 | 8 | `G6_A8_datos_transmision.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/128qjclJ0AoNyv4pHJvF8HtsAVVg_qSum/export?format=xlsx) |
| 6 | 9 | `G6_A9_Credit.csv` | [Descargar](https://drive.google.com/uc?export=download&id=1IBfklF0M-OvCF0-i1h7iWP-HIqYYI_IU) |
| 7 | 4 | `G7_A4_data.xlsx` | [Descargar](https://docs.google.com/spreadsheets/d/1qlmoa374nalX7QAcV6SI4G3AWNuoykJ8/export?format=xlsx) |
| 7 | 5 y 6 | `G7_A5_energia.csv` | [Descargar](https://drive.google.com/uc?export=download&id=10KfI815rJmKgIGnQg_H1NthLU3_FAcgd) |
| 7 | 7 | `G7_A6_rendimiento_academico.csv` | [Descargar](https://drive.google.com/uc?export=download&id=17J95AvgnkvF9yTGCEqtdPaUDrezMnwZs) |

</details>

---

## 📐 Módulo de funciones gráficas (Álgebra Lineal, Labs 5 y 6)

Los Labs 5 y 6 de Álgebra Lineal usan funciones de visualización del módulo `funciones_graficas_MAT6130.py`:

| Función | Se usa en |
|---|---|
| `visualizar_transformacion` | Labs 5 y 6 |
| `visualizar_proyeccion` | Lab 5 |
| `visualizar_variacion_pca` | Lab 6 |
| `visualizar_vectores_propios` | Lab 6 |

Este módulo **no está incluido en el repositorio**. Descárgalo desde la [Guía de funciones gráficas MAT6130](https://repositorio.duoc.cl/renders/repository/manual_de_funciones_graficas/), que también explica sus parámetros con ejemplos, y guárdalo en la misma carpeta que el cuaderno. Luego impórtalo así:

```python
from funciones_graficas_MAT6130 import (
    visualizar_transformacion,
    visualizar_proyeccion,
    visualizar_variacion_pca,
    visualizar_vectores_propios,
)
```

El Lab 5 ya trae la celda de importación. En el Lab 6 debes agregarla tú antes de las actividades 7, 13, 14 y 16.

---

## ☁️ Alternativa sin instalar nada: Google Colab

1. Abre [Google Colab](https://colab.research.google.com/) e inicia sesión con tu cuenta de Google.
2. Ve a **Archivo → Subir cuaderno** y elige una guía de la carpeta `Guías/` de la materia.
3. Si la actividad usa una base de datos o el módulo gráfico, súbelo en el panel **Archivos** (ícono de carpeta, a la izquierda).

Colab ya trae todas las librerías instaladas. Los archivos que subas al panel se borran cuando se cierra la sesión, así que vuelve a subirlos cada vez y descarga tu cuaderno (**Archivo → Descargar → .ipynb**) para no perder tu trabajo.

---

## ✍️ Cómo trabajar las guías y autocorregirte

- En Álgebra Lineal y Cálculo Diferencial, los problemas marcados con 📝 se resuelven con lápiz y papel, y los marcados con 💻/🐍, en Python.
- Bajo cada pregunta hay celdas vacías según lo que se pide: una de **código** para los cálculos, una de **texto** para interpretaciones y justificaciones, o ambas cuando la pregunta pide calcular e interpretar. Si necesitas más espacio, agrega celdas con el botón **+** o con la tecla `B` (en modo comando).
- Algunas preguntas se responden directamente en el enunciado, completando una tabla o lo que falta después de los dos puntos (por ejemplo, al interpretar $f_3$ o $H_5$ en Estadística Descriptiva).
- No basta con ejecutar el código: cada guía pide **interpretar los resultados en el contexto** del problema.
- Los **formularios** de cada materia reúnen el código que necesitas, y las secciones *Recordatorio* y *Consulta rápida* de las guías resumen las fórmulas de cada tema.
- Las presentaciones interactivas H5P (los recuadros con código QR) explican cada tema antes de las actividades.

**Autocorrección:** al terminar cada actividad, abre la resolución correspondiente en la carpeta `Resoluciones/` de la materia y compara tu resultado y tu procedimiento. Si no coinciden, busca en qué paso se separa tu desarrollo antes de seguir con la siguiente actividad. Las resoluciones ya muestran sus resultados, así que no necesitas ejecutarlas.

> 💡 **Tip:** trabaja sobre una copia de la guía (por ejemplo, `G1_MAT3131_mio.ipynb`). Si más adelante descargas una versión nueva del repositorio con `git pull`, evitarás conflictos con tus respuestas.
>
> Las actividades que simulan muestras aleatorias (por ejemplo, en Inferencia Estadística) pueden entregar resultados levemente distintos en cada ejecución. Compara el razonamiento y el orden de magnitud, no cada decimal.

---

## 🛠️ Problemas frecuentes

| Mensaje o síntoma | Causa | Solución |
|---|---|---|
| `SyntaxError: invalid character '💡'` en una celda de presentación | Esas celdas (`# @title` + `%%html`) usan un formato propio de Colab | No necesitas ejecutarlas: su contenido ya se ve. Evita **Ejecutar todo**, porque se detiene en el primer error; ejecuta las celdas una a una |
| `FileNotFoundError: ... .xlsx` o `.csv` | La base de datos no está en la carpeta del cuaderno | Descárgala desde la [tabla de datasets](#-datasets-de-las-actividades) y guárdala junto al cuaderno |
| `ImportError: Missing optional dependency 'openpyxl'` | Falta la librería que lee archivos Excel | `pip install -r requirements.txt` (o `pip install openpyxl`) |
| `ModuleNotFoundError: No module named 'sympy'` (u otra librería) | El entorno virtual no está activo o Jupyter usa otro Python | Activa el entorno, ejecuta `pip install -r requirements.txt` y abre Jupyter desde esa misma terminal |
| `ModuleNotFoundError: No module named 'funciones_graficas_MAT6130'` | Falta el módulo gráfico de Álgebra Lineal | Ver [Módulo de funciones gráficas](#-módulo-de-funciones-gráficas-álgebra-lineal-labs-5-y-6) |
| `KeyError: 0` al usar `coef[0]` del formulario de Inferencia | Con pandas 3 ya no se puede acceder por posición a una Serie con etiquetas | Instala las dependencias de `requirements.txt` (pandas 2.x) o usa `coef.iloc[0]` / `coef['const']` |
| `NameError` o `KeyError` en un formulario o en un *Recordatorio Python* | Esas celdas usan nombres de ejemplo | Reemplaza los nombres de ejemplo por los de tu problema; no es necesario ejecutarlas tal cual |
| Los deslizadores interactivos no aparecen | `ipywidgets` no está instalado en el entorno | `pip install ipywidgets` y reinicia Jupyter |
| `git status` muestra nombres como `"C\303\241lculo Diferencial/..."` | Git escapa las tildes por defecto | `git config --global core.quotepath false` |

---

## 💡 Material de apoyo

**Estadística Descriptiva.** Esquema para identificar el tipo de variable que se está trabajando, su clasificación y el gráfico más adecuado para representarla:

<p align="center">
  <img src="assets/clasificacion_variables.svg" alt="Esquema de clasificación de variables estadísticas: cualitativas (nominal y ordinal) y cuantitativas (discreta y continua), con ejemplos y el gráfico sugerido para cada una" width="900" />
</p>

Regla de Sturges para calcular la cantidad de intervalos de una tabla de frecuencias o de un histograma:

<p align="center">
  <img src="assets/regla_sturges.svg" alt="Regla de Sturges: k = 1 + 3,3 · log10(n), con un ejemplo para n = 500 datos y el código en Python" width="900" />
</p>

---

## 👤 Autor

**[Vafcen](https://github.com/Vafcen)** · Ingeniería Informática

## 📄 Nota

Este repositorio reúne material de los cursos MAT6130, MAT3131, MAT4141 y MAT4152 con fines de estudio. Los enunciados y recursos originales pertenecen a sus respectivos autores.
