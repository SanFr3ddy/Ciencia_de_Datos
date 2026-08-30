# Caso práctico — Semana 2

## La prueba rápida y el paciente que entró en pánico

**Alumno:** Alfredo Santos Gutiérrez
**Optativa III: Ciencia de Datos · Universidad de Especialidades UNE**

---

## Datos del problema

| Dato | Símbolo | Valor |
|---|---|---|
| Sensibilidad: detecta al enfermo | P(+ \| E) | 0.99 |
| Especificidad: da negativo al sano | P(− \| S) | 0.95 |
| Falso positivo (complemento de la especificidad) | P(+ \| S) | 0.05 |
| Prevalencia: proporción de enfermos | P(E) | 0.01 |
| Proporción de sanos | P(S) | 0.99 |

---

## a) Probabilidad de estar enfermo dado que la prueba salió positiva

Lo que el paciente cree que le dieron es P(+ | E) = 99 %. Lo que en realidad necesita saber es **P(E | +)**, que es otra cosa. Para pasar de una a la otra se usa el teorema de Bayes.

**Paso 1 — Probabilidad total de dar positivo.**

Un positivo puede venir de dos caminos: un enfermo detectado correctamente, o un sano mal clasificado.

```
P(+) = P(+|E) · P(E)  +  P(+|S) · P(S)
P(+) = (0.99)(0.01)   +  (0.05)(0.99)
P(+) = 0.0099         +  0.0495
P(+) = 0.0594
```

**Paso 2 — Teorema de Bayes.**

```
            P(+|E) · P(E)      (0.99)(0.01)     0.0099
P(E|+) =  ----------------- = -------------- = -------- = 0.1667
                 P(+)             0.0594         0.0594
```

### **P(E | +) = 0.1667 → 16.67 %**

El paciente que entró en pánico tiene en realidad **una probabilidad de 1 entre 6** de estar enfermo. Lo más probable, con diferencia, es que esté sano.

**Comprobación con frecuencias naturales (por cada 10,000 personas):**

| Grupo | Personas | Dan positivo |
|---|---|---|
| Enfermos (1 %) | 100 | 99 (verdaderos positivos) |
| Sanos (99 %) | 9,900 | 495 (falsos positivos) |
| **Total** | **10,000** | **594 positivos** |

De los 594 positivos, solo 99 son enfermos de verdad: 99 / 594 = **16.67 %**. Coincide exactamente con Bayes.

---

## b) Por qué una prueba "99 % precisa" produce tantos falsos positivos

Porque la prueba se aplica sobre dos grupos de **tamaños muy desiguales**, y el error chico del grupo grande pesa más que el acierto grande del grupo chico.

De 10,000 personas, solo 100 están enfermas. Aunque la prueba las detecte casi todas, lo máximo que puede aportar son **99 positivos correctos**. En cambio hay 9,900 sanos, y aunque se equivoque solo con el 5 % de ellos, ese 5 % son **495 personas**. Es decir, la prueba genera **cinco veces más falsos positivos que verdaderos positivos**, y no porque sea mala, sino porque hay 99 veces más sanos que enfermos.

El otro punto es que "99 % precisa" es una frase engañosa que mezcla dos cosas distintas:

- **P(+ | E) = 99 %** → "de los enfermos, ¿a cuántos detecto?". Se mide en el laboratorio, con pacientes que ya se sabe que están enfermos.
- **P(E | +) = 16.67 %** → "de los que salen positivos, ¿cuántos están enfermos?". Es lo que le importa al paciente.

Confundir una con la otra es la **falacia de la condicional transpuesta**. Son la misma intersección (los enfermos que dan positivo) dividida entre denominadores distintos: en un caso entre los 100 enfermos y en el otro entre los 594 positivos.

---

## c) El papel de la probabilidad previa

La prevalencia del 1 % es la **probabilidad previa**, y es la que domina el resultado. La prueba no arranca de cero: arranca desde lo que ya se sabe de la población y solo actualiza esa creencia.

Lo que hace la prueba es mover la creencia de **1 % a 16.67 %**, o sea la multiplica por 16.7. Es una actualización enorme; el problema es que partía de un número tan bajo que aun así el resultado se queda lejos del 50 %.

**Si la enfermedad afectara al 30 % de la población:**

```
P(+) = (0.99)(0.30) + (0.05)(0.70) = 0.297 + 0.035 = 0.332

P(E|+) = 0.297 / 0.332 = 0.8946
```

### **P(E | +) = 89.46 %**

Con **exactamente la misma prueba**, sin cambiarle un solo parámetro, el positivo pasa de significar 16.67 % a significar 89.46 %. Ahí sí tendría sentido preocuparse.

**Cómo cambia el resultado según la prevalencia:**

| Prevalencia | P(E \| +) |
|---|---|
| 0.1 % | 1.94 % |
| 1 % | 16.67 % |
| 5 % | 51.03 % |
| 10 % | 68.75 % |
| 30 % | 89.46 % |
| 50 % | 95.19 % |

La conclusión es que **un resultado positivo no significa lo mismo en todos los contextos**. Por eso el tamizado masivo de enfermedades raras en población general da tantos sustos, mientras que la misma prueba aplicada a pacientes que ya llegaron con síntomas (donde la prevalencia es mucho más alta) sí es informativa. No cambia la prueba: cambia el prior.

Dos observaciones que redondean el caso:

1. **El negativo sí es muy confiable.** P(S | −) = 99.99 %. La prueba sirve muy bien para descartar la enfermedad, aunque sirva mal para confirmarla. Por eso se usa como tamizaje y no como diagnóstico.
2. **Repetir la prueba ayuda.** Si el paciente se hace una segunda prueba independiente y vuelve a salir positivo, la posterior de la primera (16.67 %) se convierte en el prior de la segunda, y el resultado sube a **79.8 %**. Es exactamente lo que hace un clasificador Naive Bayes al acumular evidencia.

---

## d) Relación con el diseño de un sistema automático de detección

En un antivirus o en un detector de fraude pasa exactamente lo mismo, con los nombres cambiados: la prevalencia es la **tasa base** de archivos maliciosos o transacciones fraudulentas, y la especificidad es la tasa de falsas alarmas.

El paralelo es directo. En un banco, menos del 0.1 % de las transacciones son fraude. Si un modelo con 99 % de sensibilidad y 95 % de especificidad se aplica a un millón de transacciones diarias, detecta unos 990 fraudes reales pero levanta **casi 50,000 falsas alarmas**. Ningún equipo humano revisa 50,000 casos al día.

Minimizar falsos positivos es un problema de ingeniería y no solo de matemáticas por varias razones concretas:

- **Tiene un costo operativo real.** Cada falso positivo consume tiempo de un analista, una llamada al cliente o una tarjeta bloqueada. Ese costo se multiplica por el volumen y aparece en el presupuesto, no en la fórmula.
- **Los errores no cuestan lo mismo.** Bloquear la compra de un cliente honesto y dejar pasar un fraude tienen consecuencias completamente distintas. La matemática trata ambos errores igual; el ingeniero tiene que decidir cuál duele más y mover el umbral en consecuencia. Eso es una decisión de negocio, no un teorema.
- **Destruye la confianza en el sistema.** Un antivirus que marca archivos legítimos como virus termina siendo desactivado por el usuario, y entonces su sensibilidad real cae a cero. La métrica de laboratorio deja de valer en cuanto la gente deja de hacerle caso.
- **Elegir bien la métrica.** Con clases tan desbalanceadas, la *accuracy* es inútil: un modelo que diga "nada es fraude" acierta el 99.9 % de las veces y no sirve para nada. Hay que medir con **precisión y recall**, y la precisión es literalmente el P(E | +) de este caso.
- **El umbral es la perilla de diseño.** Bajarlo sube la detección y las falsas alarmas; subirlo hace lo contrario. Dónde ponerlo depende de cuánta capacidad de revisión hay y de cuánto cuesta cada tipo de error, no de qué valor se ve mejor en la gráfica.

En resumen, la matemática dice cuál es la probabilidad correcta; la ingeniería decide qué hacer con ella cuando cada error tiene un precio distinto y los recursos son finitos. El caso de la prueba médica es el mismo problema con bata blanca.
