# Quiz de autoevaluación — Semana 2

**Alumno:** Alfredo Santos Gutiérrez
**Optativa III: Ciencia de Datos · Universidad de Especialidades UNE**

---

## 1. Ante una distribución de ingresos muy sesgada por unos pocos valores altos, la medida de tendencia central más representativa es:

### ✅ **b) La mediana.**

La mediana solo depende de cuál dato queda a la mitad, no de qué tan extremos sean los de las orillas, así que es robusta ante valores atípicos. La media (a) se jala hacia arriba con los ingresos altos y termina describiendo a casi nadie. El rango (c) y la varianza (d) ni siquiera son medidas de tendencia central: son de dispersión.

---

## 2. El teorema del límite central afirma que:

### ✅ **c) La distribución de las medias muestrales tiende a una normal al crecer el tamaño de muestra.**

Y lo importante es que eso pasa **sin importar la distribución original de los datos**. Es justo lo que se comprobó en el notebook: la variable `alcohol` tiene sesgo 0.86 y no es normal, pero las medias de muestras de tamaño 30 o más ya forman una campana simétrica. La opción (a) es el error clásico de confundir el teorema con "todo es normal", que no es lo que dice.

---

## 3. La distribución de Poisson modela típicamente:

### ✅ **a) El número de eventos en un intervalo fijo de tiempo o espacio.**

Por ejemplo, solicitudes por segundo a un servidor, llamadas por hora a un call center o defectos por metro de tela. La altura de las personas (b) es continua y se modela con una normal; una sola moneda (c) es una Bernoulli; y la correlación (d) no es una distribución.

---

## 4. El teorema de Bayes permite:

### ✅ **d) Actualizar una probabilidad previa con nueva evidencia.**

Parte de un prior, incorpora la evidencia a través de la verosimilitud y produce una probabilidad posterior. Es lo que hace el filtro de spam al pasar de P(spam) = 0.40 a P(spam | "gratis") = 0.842, y lo que hace la prueba médica al pasar del 1 % de prevalencia al 16.67 % después de un positivo.

---

## 5. Un intervalo de confianza del 95 % sirve para:

### ✅ **b) Expresar un rango plausible para el parámetro poblacional con un nivel de confianza dado.**

La opción (a) es falsa y es el malentendido más común: un intervalo no garantiza que no haya error, precisamente **cuantifica** la incertidumbre. La lectura correcta es sobre el procedimiento: si repitiera el muestreo muchas veces, el 95 % de los intervalos construidos así contendría el parámetro real.

---

## Respuestas en una línea

| Pregunta | Respuesta |
|---|---|
| 1 | **b)** La mediana |
| 2 | **c)** La distribución de las medias muestrales tiende a una normal |
| 3 | **a)** Eventos en un intervalo fijo de tiempo o espacio |
| 4 | **d)** Actualizar una probabilidad previa con nueva evidencia |
| 5 | **b)** Rango plausible para el parámetro poblacional |

**Puntaje esperado: 5 / 5**
