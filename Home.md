# Programación Funcional y Reactiva
## Trabajo de consulta
## Higher Order Functions
### Objetivos:
* Aplicar los conocimientos sobre funciones de orden superior.
* Enviar una función como parámetro.
## MÉTODO SIMPSON 1/3
El método de Simpson 1/3 es una técnica numérica utilizada para realizar la aproximación numérica de integrales definidas. Este método se basa en la idea de aproximar el área bajo una curva mediante el uso de polinomios de segundo grado (o cuadráticos) para aproximar la función integrada, ese método tiene la siguiente formula:

![image](https://github.com/JoseUrdiales/ConsultaPF/assets/49536509/a7adae9f-c0af-40b4-9a5c-3e1aa3ed4136)
### En donde:
![image](https://github.com/JoseUrdiales/ConsultaPF/assets/49536509/204eec66-676e-4b4c-84d4-2741863c22e6)
### Un ejemplo de aproximación es el siguiente:
![image](https://github.com/JoseUrdiales/ConsultaPF/assets/49536509/818a5726-078a-40eb-87d8-dac27cc66c84)

## Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:

```Scala
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val x1 = (a + b) /2

  val resultado = (b-a) * ((f(a) + 4 * f(x1) + f(b))/6)
  resultado
}
```
    * El tipo de dato que devolverá la función integracion
    * ¿Cuáles son los parámetros que recibe la función?



