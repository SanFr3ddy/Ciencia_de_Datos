# Optativa III – Ciencia de Datos

**Alumno:** Alfredo Santos Gutiérrez
**Universidad de Especialidades UNE · Plantel Centro**
**Ingeniería en Computación · 9.º semestre**

Repositorio de las prácticas de la materia.

---

## Contenido del repositorio

### Semana 1 — Entorno y exploración inicial

| Archivo | Qué es |
|---|---|
| `semana01_exploracion.ipynb` | Carga y exploración inicial del dataset (ejecutado, con salidas visibles). |
| `data/winequality-red.csv` | Dataset *Wine Quality – Red Wine* (UCI). 1599 registros, 12 variables numéricas. Separador `;`. |
| `distribucion.png` | Histograma de la primera columna numérica (`fixed acidity`), generado por el notebook. |

### Semana 2 — Estadística avanzada y probabilidad aplicada

**Práctica en Python (entregable principal):**

| Archivo | Qué es |
|---|---|
| `semana02_estadistica.ipynb` | Entregable de la Semana 2. Media, mediana, moda y desviación estándar de `alcohol`; histograma con curva normal teórica superpuesta y verificación con Q-Q plot y Shapiro-Wilk; distribuciones binomial y Poisson con `scipy.stats`; teorema del límite central e intervalo de confianza; mini clasificador de spam con el teorema de Bayes. 10 celdas de código ejecutadas, 6 gráficas, con celdas Markdown interpretando cada resultado. |

**Otros entregables de la semana:**

| Archivo | Qué es |
|---|---|
| `semana02_foro.md` | Foro de mediación: análisis crítico del titular "el 90 % de los usuarios prefiere nuestra aplicación" (247 palabras) más dos réplicas a compañeros. |
| `semana02_caso_practico.md` | Caso práctico de la prueba médica resuelto con Bayes: P(enfermo \| positivo) = 16.67 %, efecto de la prevalencia y relación con el diseño de detectores automáticos. |
| `semana02_quiz.md` | Respuestas justificadas del quiz de autoevaluación. |

**Material de clase:**

| Archivo | Qué es |
|---|---|
| `Semana02_scipy.ipynb` | Cuaderno guiado de la sesión 1. Medidas de tendencia central y dispersión, distribuciones normal, binomial y Poisson, y comprobación empírica del teorema del límite central. 22 celdas de código ejecutadas, 13 gráficas. Incluye los cuatro retos de modificación (`sigma=10` vs `20`, `mu=70` vs `78`, `p=0.25` vs `0.5`, `lambda=8` vs `15`, y un barrido de `n` de 10 a 200) y el reto integrador del Paso 6. |
| `actividad_bayes_probabilidad.ipynb` | Actividad guiada de la sesión 2: filtro de spam con Bayes y 6 problemas de probabilidad e inferencia sobre el dataset `tips`. 20 preguntas contestadas. |
| `actividad_guiada_integradora.ipynb` | Actividad integradora sobre el repositorio público California Housing (Google): estadística descriptiva, intervalos de confianza y Bayes aplicados a una decisión de inversión. 18 preguntas contestadas. |
| `data/california_housing_train.csv` | Dataset California Housing (censo EE.UU. 1990), copia local para poder ejecutar la actividad integradora sin conexión. |

### Archivos comunes

| Archivo | Qué es |
|---|---|
| `requirements.txt` | Dependencias exactas del entorno (`pip freeze`). |
| `.gitignore` | Ignora `.venv/`, `__pycache__/`, `.ipynb_checkpoints/`, `*.pyc` y respaldos `*.bak.ipynb`. |

## Dataset de la Semana 1

- **Fuente:** UCI Machine Learning Repository – Wine Quality
- **URL:** https://archive.ics.uci.edu/dataset/186/wine+quality
- **CSV directo:** https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-red.csv
- **Registros:** 1599 · **Variables:** 12 (11 `float64` + 1 `int64`) · **Nulos:** 0

---

## Cómo reproducirlo

Requisitos: Python 3.11 o superior y Git.

### 1. Clonar el repositorio

```bash
git clone https://github.com/SanFr3ddy/Ciencia_de_Datos.git
cd Ciencia_de_Datos
```

### 2. Crear el entorno virtual

**Windows (PowerShell):**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> Si PowerShell bloquea el script de activación, ejecuta una sola vez:
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

**Windows (CMD):**

```cmd
py -3.14 -m venv .venv
.venv\Scripts\activate.bat
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 4. Abrir los cuadernos

**Opción A — VS Code (recomendado):**

1. Abre la carpeta del proyecto en VS Code.
2. Abre el notebook de la semana que quieras revisar.
3. Arriba a la derecha haz clic en **Select Kernel** → **Python Environments** → elige `.venv`.
4. Pulsa **Run All**.

**Opción B — Jupyter en el navegador:**

```bash
jupyter notebook
```

---

## Entorno usado

Python 3.14.3 · numpy 2.5.2 · pandas 3.0.5 · matplotlib 3.11.1 · scipy 1.18.1 · jupyter 1.1.1
