Este repositorio contiene implementaciones en Python de diferentes métodos para aproximar raíces de ecuaciones. Cada ejercicio corresponde a un método distinto y se enfoca en comparar su desempeño.

Ejercicio 1 – Método de Bisección

Se implementa el método de bisección, que consiste en dividir un intervalo en mitades sucesivas hasta localizar una raíz con la precisión deseada. Es un método muy estable, aunque no el más rápido.

Ejercicio 2 – Bisección vs Falsa Posición

Aquí se comparan la bisección y la regla falsi aplicadas a 
f(x)=cos(x)−x.
La bisección reduce siempre el intervalo a la mitad, mientras que falsi usa una recta secante para acercarse más rápido a la raíz. El ejercicio muestra que ambos métodos llegan al mismo resultado, pero falsi suele necesitar menos iteraciones.

Ejercicio 3 – Newton–Raphson

Se utiliza el método de Newton–Raphson, que aprovecha la derivada para obtener convergencia muy rápida. La desventaja es que depende fuertemente de la elección inicial: con diferentes semillas el método puede ir a distintas raíces o incluso divergir.

Ejercicio 4 – Iteración de Punto Fijo

En este ejercicio se aplica la iteración de punto fijo, reescribiendo la ecuación en la forma 
x=g(x). Es un método sencillo de implementar, pero su convergencia suele ser lenta y depende de que la función 
g(x) esté bien definida.

Ejercicio 5 – Secante vs Punto Fijo

Finalmente se comparan los métodos de secante y punto fijo.
La secante, al no usar derivadas y apoyarse en dos puntos iniciales, logra una convergencia superlineal y más rápida que el punto fijo. El contraste muestra claramente la diferencia de velocidad entre ambos.

Conclusión

Métodos como bisección y falsi son más seguros pero más lentos.

Newton–Raphson y secante son rápidos, aunque dependen de los valores iniciales.

Punto fijo es útil para aprender, pero poco competitivo en la práctica.
