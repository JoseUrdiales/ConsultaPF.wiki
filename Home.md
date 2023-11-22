# Programación Funcional y Reactiva
##  Trabajo realizado por: José Luis Urdiales Cuenca
### Trabajo de consulta
###  Higher Order Functions
### Objetivos:
* Aplicar los conocimientos sobre funciones de orden superior.
* Enviar una función como parámetro.

## MÉTODO SIMPSON 1/3
El método de Simpson 1/3 es una técnica numérica utilizada para realizar la aproximación numérica de integrales definidas. Este método se basa en la idea de aproximar el área bajo una curva mediante el uso de polinomios de segundo grado (o cuadráticos) para aproximar la función integrada, ese método tiene la siguiente formula:

$$\int_{a}^{b} f(x) dx ≅ (b − a) \frac{f(a) + 4f(x̄) + f(b)}{6}$$
### En donde:
$$x̄ = \frac{a + b}{2}$$
### Un ejemplo de aproximación es el siguiente:
$$\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33$$

## Utilizando los conceptos expuestos anteriormente debe:

***

## 1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función. 
```Scala
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val x1 = (a + b) /2

  val valor = (b-a) * ((f(a) + 4 * f(x1) + f(b))/6)
  valor
}
```
**Se recomienda analizar lo siguiente:**
* **El tipo de dato que devolverá la función integracion.**

  _Devuelve un dato de tipo double_
* **¿Cuáles son los parámetros que recibe la función?**

  _Recibe 3 parámetros: "a" que es un double, "b" que es un double y "f" que es una función que devuelve un double_

***
## 2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.
###  Ejercicio 1 $$\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33$$
```Scala
val a = 3.0
val b = 5.0
def funcion1(x: Double): Double = -x * x + 8 * x - 12
val resultado = integracion(a, b, funcion1)
```
###  Ejercicio 2 $$\\int_{0}^{2} 3x^2 dx ≅ 8$$
```Scala
val a = 0.0
val b = 2.0
def funcion2(x: Double): Double = 3 * x * x
val resultado = integracion(a, b, funcion2)
```
###  Ejercicio 3 $$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala
val a = -1.0
val b = 1.0
def funcion3(x: Double): Double = x + (2 * x * x) + (5 * x * x * x * x) - (x * x * x)
val resultado = integracion(a, b, funcion3)
```
###  Ejercicio 4 $$\int_{1}^{2} \frac{2x + 1}{x^2 + x}dx ≅ 1.09861$$
```Scala
val a = 1.0
val b = 2.0
def funcion4(x: Double): Double = (2 * x + 1) / (x * x + x)
val resultado = integracion(a, b, funcion4)
```
###  Ejercicio 5 $$\int_{0}^{1} e^xdx ≅ 1.71828$$
```Scala
val a = 0.0
val b = 1.0
def funcion5(x: Double): Double = math.exp(x)
val resultado = integracion(a, b, funcion5)
```
###  Ejercicio 6 $$\int_{2}^{3} \frac{1}{\sqrt{x - 1}}dx ≅ 0.828427$$
```Scala
val a = 2.0
val b = 3.0
def funcion6(x: Double): Double = 1/ (math.sqrt(x-1))
val resultado = integracion(a, b, funcion6)
```
###  Ejercicio 7 $$\int_{0}^{1} \frac{1}{1 + x^2}dx ≅ 0.785398$$
```Scala
val a = 0.0
val b = 1.0
def funcion7(x: Double): Double = 1 / (1 + x * x)
val resultado = integracion(a, b, funcion7)
```

***

## 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:
$$|valorEsperado - valorOptenido|$$
### Para calcular el error, debes elaborar una función que haga el cálculo respectivo:

En el caso de la función 1 y 2 no se necesita hacer calculo de error, ya que la aproximación está bien.

## Calcular error de la función 3
```Scala
val valorEsperado3 = 3.333
def calcularError(valorEsperado3: Double, resultado: Double): Double = {
  math.abs(valorEsperado3 - resultado)
}

val error = calcularError(valorEsperado3, resultado)
val valorReal = resultado - error
```
## Calcular error de la función 4
```Scala
val valorEsperado4 = 1.09861
def calcularError(valorEsperado4: Double, resultado: Double): Double = {
  math.abs(valorEsperado4 - resultado)
}

val error = calcularError(valorEsperado4, resultado)
val valorReal = resultado - error
```
## Calcular error de la función 5
```Scala
val valorEsperado5 = 1.71828
def calcularError(valorEsperado5 : Double, resultado: Double): Double = {
  math.abs(valorEsperado5 - resultado)
}

val error = calcularError(valorEsperado5 , resultado)
val valorReal = resultado - error
```
## Calcular error de la función 6
```Scala
val valorEsperado6 = 0.828427
def calcularError(valorEsperado6 : Double, resultado: Double): Double = {
  math.abs(valorEsperado6 - resultado)
}

val error = calcularError(valorEsperado6 , resultado)
val valorReal = resultado - error
```
## Calcular error de la función 7
En este caso se debe sumar el error, no restar.
```Scala
val valorEsperado7 = 0.785398
def calcularError(valorEsperado7 : Double, resultado: Double): Double = {
  math.abs(valorEsperado7 - resultado)
}

val error = calcularError(valorEsperado7, resultado)
val valorRealF7 = resultado + error
```