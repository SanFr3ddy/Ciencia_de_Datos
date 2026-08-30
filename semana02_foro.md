# Foro de mediación — Semana 2

**Alumno:** Alfredo Santos Gutiérrez
**Optativa III: Ciencia de Datos · Universidad de Especialidades UNE**

**Pregunta detonadora:** *"Un titular afirma: 'El 90 % de los usuarios prefiere nuestra aplicación'. Como futuro ingeniero que entiende de muestreo, intervalos de confianza y sesgos, ¿qué preguntas críticas le harías a esa afirmación antes de creerla? ¿Cómo se puede usar la estadística tanto para revelar la verdad como para manipularla?"*

---

## Aportación inicial

Lo primero que preguntaría es **a cuántos usuarios se encuestó y cómo se seleccionaron**, porque un 90 % sobre una muestra de 20 personas autoseleccionadas no es comparable con uno sobre 5,000 usuarios elegidos al azar. Con n = 20 el **intervalo de confianza** del 95 % para esa proporción va aproximadamente de 68 % a 99 %: el titular podría estar tapando un 70 % real. Con n = 5,000 el intervalo se cierra a ±0.8 % y ahí sí el número significa algo. Por eso exigiría que reportaran el margen de error, no solo el porcentaje.

La segunda pregunta es sobre el **sesgo de selección**: ¿a quién se le preguntó? Si la encuesta salió dentro de la propia aplicación, solo respondieron los que ya la usan y no se desinstalaron, así que los insatisfechos quedaron fuera por construcción. También preguntaría contra qué se comparó y quién pagó el estudio.

El caso clásico es el sondeo del *Literary Digest* de 1936, que predijo que Landon le ganaría a Roosevelt. Recolectaron **2.4 millones de respuestas**, una muestra enorme, pero sacada de directorios telefónicos y registros de automóviles en plena Depresión: solo gente con dinero. Roosevelt ganó con el 61 % y la revista quebró. Eso demuestra que **un tamaño de muestra grande no corrige un sesgo de selección**, solo lo mide con más precisión.

La estadística revela cuando se publican la muestra, el método y la incertidumbre; manipula cuando se publica únicamente el número redondo que conviene.

*(247 palabras)*

---

## Respuesta a compañero 1

> *Plantilla para cuando alguien centre su análisis en el tamaño de muestra.*

Coincido en que el tamaño de muestra es la primera bandera roja, pero le agregaría un matiz técnico: **aumentar n no arregla un mal muestreo**. El error estándar de una proporción es √(p(1−p)/n), así que subir la muestra encoge el intervalo de confianza alrededor del valor que estás midiendo, pero si ese valor ya viene desviado por la forma de reclutar, lo único que logras es equivocarte con más precisión. El *Literary Digest* tenía 2.4 millones de respuestas y falló por 19 puntos.

Por eso yo pondría el **sesgo de selección** por encima del tamaño de muestra en la lista de preguntas. Un muestreo aleatorio con n = 400 es mucho más confiable que uno autoseleccionado con n = 100,000. ¿Cómo verificarías tú que el reclutamiento fue realmente aleatorio si la empresa no publica su metodología?

---

## Respuesta a compañero 2

> *Plantilla para cuando alguien diga que el 90 % es creíble o que "algo de verdad debe haber".*

Entiendo el punto, pero le pondría un pero técnico: aunque el 90 % fuera exacto, **la pregunta que se hizo puede estar decidiendo la respuesta**. No es lo mismo "¿prefieres nuestra app?" que "¿qué app prefieres?" con una lista de opciones. La primera induce la respuesta y la segunda no; se llama sesgo de formulación y no aparece en ningún intervalo de confianza, porque el problema no es la variabilidad del muestreo sino el instrumento.

También preguntaría por la **tasa de respuesta**. Si mandaron la encuesta a 10,000 usuarios y contestaron 300, ese 3 % no es una muestra aleatoria de los 10,000: son justo los más motivados, que suelen ser los más entusiastas o los más molestos. Y falta lo mínimo para que el dato sea verificable: la fecha, el universo y quién financió el estudio. Sin eso, el 90 % es publicidad, no estadística.
