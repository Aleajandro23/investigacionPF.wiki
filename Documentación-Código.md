En este apartado explicare mi código realizado en parte a la investigación: 

## Funcion Integración: 
      def integracion(f: Double => Double, a: Double, b: Double): Double = {

           val xmid = (a + b) / 2

           val resultado = (b - a) * (f(a) + 4 * f(xmid) + f(b)) / 6

           resultado 
      }

Definí una función llamada **integracion**, la cual utiliza la regla de Simpson 1/3 para realizar la integración numérica. Lo hice de la siguiente manera:
* Primero, la función integracion toma tres parámetros: **f**, que es una función que toma un valor de tipo _Double_ y devuelve un resultado de tipo _**Double**_.

  Esta función va a representa la función que quiero integrar. También toma los parámetros a y b, estos son valores de tipo **Double** que 
  representan los _límites inferior_ [a] y _superior del intervalo_ [b] de integración.

* Dentro de la función, calculo el punto medio del intervalo [x¯] utilizando la expresión `(a + b) / 2` y lo guardo en la variable _**xmid**_.
* Luego, calculo el resultado de la integración utilizando la fórmula de la regla de Simpson 1/3:

       (b - a) * (f(a) + 4 * f(xmid) + f(b)) / 6

* Finalmente devuelvo el valor de _**resultado**_ como resultado de la función.

![image](https://github.com/Aleajandro23/investigacionPF/assets/115765047/862ab393-e5ad-4438-a4d6-1162a9746849)


      def i1(x: Double) = - Math.pow(x,2) + 8*x - 12

      integracion (i1,3,5)

Definí una función llamada **i1 **que toma un valor **x **de tipo **Double** y devuelve un resultado basado en la expresión `- Math.pow(x,2) + 8*x - 12.` Esto lo hice para representar la función que quiero integrar.

Utilice mi funcion integracion y le envie como argumentos i1, 3 y 5.
* i1 = mi funcion de la integral
* 3 = limite inferior [a]
* 5 = limite superior [b]

## Error de Aproximación 

Definí una `función llamada calcularError `que toma dos parámetros: **valorEsperado** y **valorObtenido**, ambos de tipo `Double`. Esta función calcula el error absoluto entre el valor esperado y el valor obtenido utilizando la función `Math.abs(valorEsperado - valorObtenido)`.

El error de aproximación lo calcule restando el valor obtenido del valor esperado y tomando el valor absoluto de esa diferencia. Esto nos da una medida de cuánto fue el erro de el valor obtenido y del valor esperado.

Por ejemplo, si esperaba obtener un valor de 10 y obtuve un valor de 12, el error de aproximación sería 2, ya que la diferencia absoluta entre el valor esperado y el valor obtenido es 2.

    def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
        Math.abs(valorEsperado - valorObtenido)
    }

**Calculando el valor de error de nuestro ejemplo: **

           val obtenido = integracion(i1,3,5)

           calcularError(7.33, obtenido)

     en pantalla nos mostrara: 
     val res1: Double = 0.0033333333333329662

Declaro una variable llamada `obtenido `y le asigno el resultado de llamar a la función `integracion` con los argumentos `i1`, `3` y `5`.

Luego, llamo a la función `calcularError` con los argumentos `7.33` y `obtenido.` 

El resultado del cálculo del error se lo almacena en una variable llamada res1 de tipo Double. El valor del error se muestra en la consola, cual 
es aproximadamente 0.0033333333333329662.
