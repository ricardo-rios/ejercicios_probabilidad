# Problema de Probabilidad Condicionada

## Escenario: Pruebas de Diagnóstico Médico
Supongamos que una enfermedad rara afecta al **1%** de la población. Se desarrolla una prueba diagnóstica con las siguientes características:

* **Sensibilidad:** Si una persona tiene la enfermedad, la prueba da positivo el **99%** de las veces.
* **Especificidad:** Si una persona no tiene la enfermedad, la prueba da negativo el **95%** de las veces.

### El Desafío
Si una persona seleccionada al azar se hace la prueba y da **positivo**, ¿cuál es la probabilidad real de que tenga la enfermedad?

---

## Resolución Matemática

Para resolver esto, definimos los siguientes eventos:
* $E$: Tener la enfermedad.
* $P$: Dar positivo en la prueba.

Basándonos en los datos:
* $P(E) = 0.01$ (Prevalencia)
* $P(P|E) = 0.99$ (Sensibilidad)
* $P(\neg E) = 0.99$ (Sanos)
* $P(P|\neg E) = 0.05$ (Falsos positivos, calculado como $1 - 0.95$)

### Aplicando el Teorema de Bayes



[Image of Bayes theorem formula]


La fórmula para calcular $P(E|P)$ es:

$$P(E|P) = \frac{P(P|E) \cdot P(E)}{P(P|E) \cdot P(E) + P(P|\neg E) \cdot P(\neg E)}$$

Sustituyendo los valores:

$$P(E|P) = \frac{0.99 \cdot 0.01}{(0.99 \cdot 0.01) + (0.05 \cdot 0.99)}$$

$$P(E|P) = \frac{0.0099}{0.0099 + 0.0495} = \frac{0.0099}{0.0594} \approx 0.1667$$

### Resultado
La probabilidad de tener la enfermedad dado un resultado positivo es de aproximadamente **16.67%**. 

> **Nota:** Aunque la prueba parece muy precisa, la baja prevalencia de la enfermedad hace que los falsos positivos superen a los verdaderos positivos.
