## TP 3: Máquina de Turing para LR y LIC

### 1. Lenguaje Regular: $L = a^+b^+$

El lenguaje regular $L = a^+b^+$ acepta cadenas compuestas por **al menos una letra 'a' seguida de al menos una letra 'b'** (por ejemplo: `ab`, `aabb`, `abbb`).

### Tabla de Transiciones

| $\delta$ | $a$ | $b$ | $\square$ |
| --- | --- | --- | --- |
| **$>q0$** | $(q1, a, R)$ | - | - |
| **$q1$** | $(q1, a, R)$ | $(q2, b, R)$ | - |
| **$q2$** | - | $(q2, b, R)$ | $(q3, \square, S)$ |
| **$*q3$** | - | - | - |

### Representación Gráfica (Grafos)


![Diagrama de Transiciones del Lenguaje Regular](/TP3-Turing_para_Regular_e_Indep/Maq_lenguaje_regular.png)

![Resultados](/TP3-Turing_para_Regular_e_Indep/Maq_lenguaje_regular-Resultados.png)

---

### 2. Lenguaje Independiente del Contexto: $L = \{a^n b^{2n} \mid n \ge 1\}$

El lenguaje $L = \{a^n b^{2n} \mid n \ge 1\}$ exige que por cada letra 'a', existan **exactamente dos** letras 'b' (por ejemplo: `abb`, `aabbbb`, `aaabbbbbb`).

### Tabla de Transiciones

| $\delta$ | $a$ | $b$ | $X$ | $Y$ | $\square$ |
| --- | --- | --- | --- | --- | --- |
| **$>q0$** | $(q1, X, R)$ | - | - | $(q4, Y, R)$ | - |
| **$q1$** | $(q1, a, R)$ | $(q2, Y, R)$ | - | $(q1, Y, R)$ | - |
| **$q2$** | - | $(q3, Y, L)$ | - | $(q2, Y, R)$ | - |
| **$q3$** | $(q3, a, L)$ | - | $(q0, X, R)$ | $(q3, Y, L)$ | - |
| **$q4$** | - | - | - | $(q4, Y, R)$ | $(q5, \square, S)$ |
| **$*q5$** | - | - | - | - | - |

### Representación Gráfica (Espacios para Imágenes)

<!-- REEMPLAZAR ESTAS RUTAS CON LAS RUTAS REALES DE TUS IMÁGENES -->

> ![Diagrama de Transiciones del Lenguaje Indep. del Contexto](/TP3-Turing_para_Regular_e_Indep/Maq_lenguaje_indep.png)

> ![Resultados](/TP3-Turing_para_Regular_e_Indep/Maq_lenguaje_indep-Resultados.png)

### Diferencias entre máquinas de aceptación y de cálculo

La diferencia fundamental entre una Máquina de Turing de aceptación y una de cálculo radica en el objetivo de su ejecución. Por un lado, la primera funciona como un **validador** que **indica si una cadena pertenece a un lenguaje determinado**, llegando a un estado de aceptación o rechazo sin importar demasiado lo que quede escrito en la cinta. Por otro lado, la segunda actúa como una **calculadora** o procesador de datos, y su finalidad es **transformar una entrada** inicial para dejar guardado en la cinta el resultado final de una función.