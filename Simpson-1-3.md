# Explicacion Resumida de Simpson 1/3.

![image](https://github.com/Aleajandro23/investigacionPF/assets/115765047/0ca09288-a0a1-4853-aa1e-e344222a3321)

El Método de Simpson 1/3 es una aproximación para calcular el área bajo una curva, es decir que:
* f(x) dx ≅ (b - a) * [f(a) + 4f(x¯) + f(b)] / 6
* a y b son los límites inferior y superior del intervalo de integración.
* f(x) es la función que se está integrando.
* x¯ representa el punto medio del intervalo, que se calcula como:

![image](https://github.com/Aleajandro23/investigacionPF/assets/115765047/6d505f0d-82aa-43d2-8d6a-744295812f76)


La fórmula indica que la integral de f(x) en el intervalo de a y b es aproximadamente igual a (b - a) multiplicado por la suma de los valores de la función en los extremos (f(a) y f(b)) y 4 veces el valor de la función en el punto medio (f(x¯)), dividido por 6.

Este método de aproximación se basa en dividir el intervalo en subintervalos y representar cada subintervalo con una curva parabólica. Simpson 1/3 nos proporciona una aproximación más precisa en comparación a otras reglas.

La regla de Simpson es un método de integración numérica. En otras palabras, es la aproximación numérica de integrales definidas.

![image](https://github.com/Aleajandro23/investigacionPF/assets/115765047/e886533f-0e6a-49e4-8907-c42f277c3650)

Como se muestra en el diagrama anterior, el integrando f(x) es aproximado por un polinomio de segundo orden, el interpolante cuadrático es P(x).

### Bibliografia: 
- Carrillo, J. (2021). La regla de Simpson: la fórmula y cómo funciona. freeCodeCamp.org. 
  (https://www.freecodecamp.org/espanol/news/la-regla-de-simpson-la-formula-y-como-funciona/)

- freeCodeCamp.org. (s.f.). Aprende a programar, ¡GRATIS! 
  (https://www.freecodecamp.org/espanol/)

