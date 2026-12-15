# Takumi (735) — Grammar, $3 \times 3$ Matrix, Syllabic Hierarchy, and Numeral System

**Author:** Armotus  
**Version:** Draft of linguistic and mathematical architecture  
**Repository:** https://github.com/armotus/takumi-735

---

## 1. Phonology and Base Matrix ($3 \times 3$)

Takumi (735) uses exactly **6 phonemes** (3 consonants: `k, m, t`; 3 vowels: `a, i, u`) combined in a strict **CV** (Consonant-Vowel) structure, generating **9 fundamental monosyllables** indexed from `1` to `9`.

Arranged in a $3 \times 3$ matrix, geometric position defines grammatical function:

| | **`-a`** | **`-i`** | **`-u`** |
| :--- | :--- | :--- | :--- |
| **`k-`** | **`ka` (1)** — Numerical operator | **`ki` (2)** — Present | **`ku` (3)** — You |
| **`m-`** | **`ma` (4)** — Past | **`mi` (5)** — I *(center)* | **`mu` (6)** — No *(negation)* |
| **`t-`** | **`ta` (7)** — He / She / It | **`ti` (8)** — Yes *(affirmation)* | **`tu` (9)** — Future |

*   **The center (`mi` = 5):** Represents the speaker (*I*), the center of reference from which the universe is observed and ordered.
*   **The main diagonal (`ku - mi - ta` = `3 - 5 - 7`):** Groups the three personal pronouns. Read from bottom to top (`7 - 5 - 3`) it forms the name of the language: **ta-ku-mi (735)**.
*   **Punctuation and formatting:** The digit **`0`** (and its continuous repetitions) encodes spaces, pauses, and structural punctuation marks.

---

## 2. Morphological Hierarchy by Syllable Length

To avoid any ambiguity between system operators and general vocabulary, words are strictly organized according to their syllable count:

1.  **1-syllable words ($9^1 = 9$) — Grammatical Core:**  
    The 9 base roots (`ka..tu`): pronouns, polarity, tenses, and natural number prefix.
2.  **2-syllable words ($9^2 = 81$) — Operators and Special Functions:**  
    *   **9 duplicated words (repeated syllables):** Master modes / high-level escapes (e.g., `kaka` for complex numbers, `kiki` for special symbols).
    *   **72 distinct combinations:** Logical connectives, prepositions, quantifiers, and interrogatives.
3.  **Words of 3 or more syllables ($9^3 = 729$, $9^4 = 6,561$) — General Lexicon:**  
    Nouns, verbs, and qualities (e.g., `ta-ku-mi`).

---

## 3. Strict Syntax: `S - [Mode] - V - [Tense] - O - [Optional closure]`

The mandatory sentence order is **SVO** (Subject – Verb – Object). **Polarity** and **tense** particles function as **mandatory syntactic separators** between clause blocks, while final closure is **optional**:

$$\text{[Subject]} \longrightarrow \mathbf{\text{[Mode: ti / mu]}} \longrightarrow \text{[Verb]} \longrightarrow \mathbf{\text{[Tense: ma / ki / tu]}} \longrightarrow \text{[Object]} \longrightarrow \mathbf{\text{[Optional closure: ti / mu]}} \longrightarrow \text{0}$$

### A. Pronoun Triad (`ku`, `mi`, `ta`)
*   `mi` (5): **I**
*   `ku` (3): **You**
*   `ta` (7): **He / She / It**

### B. Mode / Polarity Particles (Mandatory Subject $\leftrightarrow$ Verb separator)
*   `ti` (8): **Yes** (affirms the action and marks the start of the verb).
*   `mu` (6): **No** (negates the action and marks the start of the verb).

### C. Tense Particles (Mandatory Verb $\leftrightarrow$ Object separator)
*   `ma` (4): **Past**
*   `ki` (2): **Present**
*   `tu` (9): **Future**

### D. Sentence Closure Markers (Optional, before `0`)
Placed immediately after the Object and before the end-of-sentence delimiter (`0`), they distinguish intonation both in text and out loud without ambiguity:
*   *(No particle)* $\rightarrow$ Standard declarative sentence (**`.`**).
*   **`ti` (8)** $\rightarrow$ Exclamation (**`!`**).
*   **`mu` (6)** $\rightarrow$ Question (**`?`**).

---

## 4. Numeral System and Master Operators (`ka`, `kaka`, `kiki`)

### A. Natural Numbers in Base 9 (`ka`)
*   **Prefix:** **`ka`** (`1`)
*   **Operation:** Indicates that the following sequence represents a **natural number in Base 9**, directly using the indices of the 9 syllables (`1` to `9`) as positional digits.

### B. Complex Numbers in Base 5 (`kaka`)
*   **Prefix:** **`kaka`** (`11`)
*   **Operation:** Indicates that the following sequence represents a **complex number in Base 5** (with sign, decimal comma, exponent, and imaginary unit), distributing the 9 available digits into a structure of **`5 values + 4 operators = 9`**:

| Digit (`1–9`) | Role in `kaka` mode (Complex Base 5) | Meaning / Function |
| :---: | :--- | :--- |
| **`1`** | Base 5 Digit | Value **`0`** |
| **`2`** | Base 5 Digit | Value **`1`** |
| **`3`** | Base 5 Digit | Value **`2`** |
| **`4`** | Base 5 Digit | Value **`3`** |
| **`5`** | Base 5 Digit | Value **`4`** |
| **`6`** | Operator 1 | **Negative (`-`)** *(positive by default)* |
| **`7`** | Operator 2 | **Decimal comma (`,`)** |
| **`8`** | Operator 3 | **Exponent** ($\times 5^n$) |
| **`9`** | Operator 4 | **Imaginary unit (`i`)** |

### C. Symbols and Special Characters (`kiki`)
*   **Prefix:** **`kiki`** (`22`)
*   **Operation:** Activates escape mode for technical, mathematical, or programming characters (`<`, `>`, `{`, `}`, `[`, `]`, `\`, `|`, `@`, `#`, `$`, `%`, `^`, `&`, etc.), encoded via following numeric sequences without altering the base phonetic alphabet.

*   **Mode closure:** In all master operators, the digit **`0`** delimits the end of the special block and returns flow to normal language.
