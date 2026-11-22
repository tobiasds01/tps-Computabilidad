## TP 6: Complejidad espacial y temporal

En este trabajo práctico haremos un análisis de la complejidad espacial (CE) y la complejidad temporal (CT) de dos MT.

### $L = \{wcw^{-1} / w \in \Sigma^*\}$

Primero, diseñaremos la máquina de turing para saber correctamente cómo resuelve el problema

![Grafo del ejercicio 1 resuelto](/TP6-Complejidad/p1.png)

Podemos ver, entonces, que para el caso mínimo (la palabra vacía) las celdas para resolver el problema son 3: la celda de la _c_ y los dos blancos a sus lados. Luego, cada símbolo que agreguemos a la palabra se debe poner de un lado y del otro, por lo que el tamaño de la palabra se debe sumar dos veces.

Por lo tanto, la complejidad espacial quedaría así:

$CE = { 2n + 3 / n = |w| }$

Ahora si analizamos la complejidad temporal, primero tenemos que tener en consideración los movimientos que debe hacer para posicionarse en el medio de la palabra (el símbolo _c_). Ese movimiento es igual a la **longitud de la palabra**.

Luego, para el caso mínimo, la cantidad de movimientos necesarios son 3. 1 para moverse a la izquierda, uno para volver al centro y uno para moverse a la derecha.
En cambio, si la palabra tuviera una longitud de 1, debería repetir esos 3 movimientos para reconocer el primer símbolo. Además, va a tener que llegar al final de lo ya procesado (3 movimientos), recorrer de nuevo lo procesado (3 movimientos) y moverse uno más a la derecha. O sea,

(|w| = 0) => 3

(|w| = 1) => 3 + 3 + 3 + 1 = 10

En una palabra de longitud 2, vemos que tiene que volver a repetir este proceso de nuevo pero con lo ya procesado que ahora es más grande. Hay que recordar que siempre crece de a 2 el tamaño (ya que se debe agregar de ambos lados) Quedaría así:

(|w| = 2) => 3 + 3 + 3 + 1 + 5 + 5 + 1 = 21

Y así sucesivamente. Entonces, podríamos generalizar la secuencia de la siguiente manera:
2 * (2*|w| + 1) + 1

Juntándolo con la suma inicial de la longitud de la palabra, quedaría la ecuación así:

$CT = \{n + \Sigma [2 * (2n + 1) + 1] / n = |w|\}$


---

### $f((ab)^n) = (ab)^{n+1}$

Este caso es algo más sencillo de analizar. Primero, de igual manera que el anterior, realizaremos la MT.

![Grafo del ejercicio 2 resuelto](/TP6-Complejidad/p2.png)

En este caso, en el caso mínimo (n = 0, o sea, la palabra vacía como entrada) la cantidad de celdas necesarias para completar el procesamiento son 2. La primera celda donde se colocará la `a` y la segunda donde se colocará la `b`. Luego, cada vez que se agregue 1 al valor de n, se necesitarán 2 celdas más que ocuparán esos símbolos, y que se deben recorrer por el algoritmo. Por lo tanto, la complejidad espacial queda de la siguiente manera:

$CE = { 2n + 2 / n = |w| }$

Por otra parte, la complejidad temporal es bastante similar. Sin embargo, al final del algoritmo el cabezal no se mueve (el movimiento es `S`, _Stay_), por lo que para agregar la cadena solo se necesitará un movimiento. Sin embargo, debe seguir recorriendo la palabra hasta el final. Por lo tanto, quedaría de la siguiente manera:

$CT = { 2n + 1 / n = |w| }$