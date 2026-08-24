# Optativa III – Ciencia de Datos

**Alumno:** Bryan Salazar
**Semestre:** [PENDIENTE: lo escribo yo]

Repositorio de las prácticas de la materia. Actualmente contiene la **Semana 1: entorno y exploración inicial**.

---

## Contenido del repositorio

| Archivo / carpeta | Qué es |
|---|---|
| `semana01_exploracion.ipynb` | Notebook de la Semana 1: carga y exploración inicial del dataset (ejecutado, con salidas visibles). |
| `data/winequality-red.csv` | Dataset *Wine Quality – Red Wine* (UCI). 1599 registros, 12 variables numéricas. Separador `;`. |
| `distribucion.png` | Histograma de la primera columna numérica (`fixed acidity`), generado por el notebook. |
| `requirements.txt` | Dependencias exactas del entorno (`pip freeze`). |
| `.gitignore` | Ignora `.venv/`, `__pycache__/`, `.ipynb_checkpoints/`, `*.pyc`. |

## Dataset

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

### 4. Abrir el notebook

**Opción A — VS Code (recomendado):**

1. Abre la carpeta del proyecto en VS Code.
2. Abre `semana01_exploracion.ipynb`.
3. Arriba a la derecha haz clic en **Select Kernel** → **Python Environments** → elige `.venv`.
4. Pulsa **Run All**.

**Opción B — Jupyter en el navegador:**

```bash
jupyter notebook semana01_exploracion.ipynb
```

---

## Entorno usado

Python 3.14.3 · pandas 3.0.5 · numpy 2.5.2 · matplotlib 3.11.1 · jupyter 1.1.1
