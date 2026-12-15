# Takumi (735) — Gramática, Matriz $3 \times 3$, Jerarquía Silábica y Sistema Numérico

**Autor:** Armotus  
**Versión:** Borrador de arquitectura lingüística y matemática  
**Repositorio:** https://github.com/armotus/takumi-735

---

## 1. Fonología y Matriz Base ($3 \times 3$)

Takumi (735) utiliza exactamente **6 fonemas** (3 consonantes: `k, m, t`; 3 vocales: `a, i, u`) combinados en una estructura estricta **CV** (Consonante-Vocal), generando **9 monosílabos fundamentales** indexados del `1` al `9`.

Dispuestos en una matriz de $3 \times 3$, la posición geométrica define la función gramatical:

| | **`-a`** | **`-i`** | **`-u`** |
| :--- | :--- | :--- | :--- |
| **`k-`** | **`ka` (1)** — Operador numérico | **`ki` (2)** — Presente | **`ku` (3)** — Tú |
| **`m-`** | **`ma` (4)** — Pasado | **`mi` (5)** — Yo *(centro)* | **`mu` (6)** — No *(negación)* |
| **`t-`** | **`ta` (7)** — Él / Ella / Ello | **`ti` (8)** — Sí *(afirmación)* | **`tu` (9)** — Futuro |

*   **El centro (`mi` = 5):** Representa al hablante (*Yo*), el centro de referencia desde donde se observa y ordena el universo.
*   **La diagonal principal (`ku - mi - ta` = `3 - 5 - 7`):** Agrupa los tres pronombres personales. Leída de abajo hacia arriba (`7 - 5 - 3`) forma el nombre del idioma: **ta-ku-mi (735)**.
*   **Puntuación y formato:** El dígito **`0`** (y sus repeticiones continuas) codifica espacios, pausas y signos de puntuación estructurales.

---

## 2. Jerarquía Morfológica por Longitud de Sílabas

Para evitar toda ambigüedad entre operadores del sistema y vocabulario general, las palabras se organizan estrictamente según su cantidad de sílabas:

1.  **Palabras de 1 sílaba ($9^1 = 9$) — Núcleo Gramatical:**  
    Las 9 raíces base (`ka..tu`): pronombres, polaridad, tiempos y prefijo numérico natural.
2.  **Palabras de 2 sílabas ($9^2 = 81$) — Operadores y Funciones Especiales:**  
    *   **9 duplicadas (sílabas repetidas):** Modos maestros / escapes de alto nivel (ej. `kaka` para números complejos, `kiki` para símbolos especiales).
    *   **72 combinaciones distintas:** Conectores lógicos, preposiciones, cuantificadores e interrogativos.
3.  **Palabras de 3 o más sílabas ($9^3 = 729$, $9^4 = 6.561$) — Léxico General:**  
    Sustantivos, verbos y cualidades (ej. `ta-ku-mi`).

---

## 3. Sintaxis Estricta: `S - [Modo] - V - [Tiempo] - O - [Cierre opcional]`

El orden oracional obligatorio es **SVO** (Sujeto – Verbo – Objeto). Las partículas de **polaridad** y **tiempo** funcionan como **separadores sintácticos obligatorios** entre los bloques de la oración, mientras que el cierre final es **opcional**:

$$\text{[Sujeto]} \longrightarrow \mathbf{\text{[Modo: ti / mu]}} \longrightarrow \text{[Verbo]} \longrightarrow \mathbf{\text{[Tiempo: ma / ki / tu]}} \longrightarrow \text{[Objeto]} \longrightarrow \mathbf{\text{[Cierre opcional: ti / mu]}} \longrightarrow \text{0}$$

### A. Tríada de Pronombres (`ku`, `mi`, `ta`)
*   `mi` (5): **Yo**
*   `ku` (3): **Tú**
*   `ta` (7): **Él / Ella / Ello**

### B. Partículas de Modo / Polaridad (Separador obligatorio Sujeto $\leftrightarrow$ Verbo)
*   `ti` (8): **Sí** (afirma la acción y marca el inicio del verbo).
*   `mu` (6): **No** (niega la acción y marca el inicio del verbo).

### C. Partículas de Tiempo (Separador obligatorio Verbo $\leftrightarrow$ Objeto)
*   `ma` (4): **Pasado**
*   `ki` (2): **Presente**
*   `tu` (9): **Futuro**

### D. Marcadores de Cierre Oracional (Opcionales, antes del `0`)
Ubicados inmediatamente después del Objeto y antes del delimitador de fin de oración (`0`), permiten distinguir entonación tanto en texto como en voz alta sin ambigüedad:
*   *(Sin partícula)* $\rightarrow$ Oración enunciativa normal (**`.`**).
*   **`ti` (8)** $\rightarrow$ Exclamación (**`!`**).
*   **`mu` (6)** $\rightarrow$ Interrogación (**`?`**).

---

## 4. Sistema Numérico y Operadores Maestros (`ka`, `kaka`, `kiki`)

### A. Números Naturales en Base 9 (`ka`)
*   **Prefijo:** **`ka`** (`1`)
*   **Funcionamiento:** Indica que la secuencia siguiente representa un **número natural en Base 9**, utilizando directamente los índices de las 9 sílabas (`1` a `9`) como dígitos posicionales.

### B. Números Complejos en Base 5 (`kaka`)
*   **Prefijo:** **`kaka`** (`11`)
*   **Funcionamiento:** Indica que la secuencia siguiente representa un **número complejo en Base 5** (con signo, coma decimal, exponente e imaginario), repartiendo los 9 dígitos disponibles en una estructura de **`5 valores + 4 operadores = 9`**:

| Dígito (`1–9`) | Rol en modo `kaka` (Base 5 Compleja) | Significado / Función |
| :---: | :--- | :--- |
| **`1`** | Dígito Base 5 | Valor **`0`** |
| **`2`** | Dígito Base 5 | Valor **`1`** |
| **`3`** | Dígito Base 5 | Valor **`2`** |
| **`4`** | Dígito Base 5 | Valor **`3`** |
| **`5`** | Dígito Base 5 | Valor **`4`** |
| **`6`** | Operador 1 | **Negativo (`-`)** *(positivo por defecto)* |
| **`7`** | Operador 2 | **Coma decimal (`,`)** |
| **`8`** | Operador 3 | **Exponente** ($\times 5^n$) |
| **`9`** | Operador 4 | **Unidad imaginaria (`i`)** |

### C. Símbolos y Caracteres Especiales (`kiki`)
*   **Prefijo:** **`kiki`** (`22`)
*   **Funcionamiento:** Activa el modo de escape para caracteres técnicos, matemáticos o de programación (`<`, `>`, `{`, `}`, `[`, `]`, `\`, `|`, `@`, `#`, `$`, `%`, `^`, `&`, etc.), codificados mediante secuencias numéricas siguientes sin alterar el alfabeto fonético base.

*   **Cierre de modo:** En todos los operadores maestros, el dígito **`0`** delimita el fin del bloque especial y devuelve el flujo al lenguaje normal.
