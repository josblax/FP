# Guía de estudio para el Examen Final de C++
### Fundamentos de Programación

> **Guía opcional.** No se entrega ni tiene calificación. Está pensada para que llegues al examen sabiendo qué te van a pedir y cómo resolverlo.

---

## Índice

0. [Antes de empezar: cómo es el examen y cómo responderlo](#0-antes-de-empezar-cómo-es-el-examen-y-cómo-responderlo)
1. [Declaración de variables y operaciones aritméticas](#1-declaración-de-variables-y-operaciones-aritméticas)
2. [Decisiones con if..else](#2-decisiones-con-ifelse)
3. [Ciclo while](#3-ciclo-while)
4. [Ciclo do..while](#4-ciclo-dowhile)
5. [Ciclo for](#5-ciclo-for)
6. [Arreglos de una dimensión](#6-arreglos-de-una-dimensión)
7. [Arreglos de dos dimensiones (matrices)](#7-arreglos-de-dos-dimensiones-matrices)
8. [Lista final de verificación](#8-lista-final-de-verificación)
9. [Recursos para practicar más](#9-recursos-para-practicar-más)

---

## 0. Antes de empezar: cómo es el examen y cómo responderlo

### 0.1 Cómo son las preguntas

Todas las preguntas del examen son **abiertas (de ensayo)**. Cada una describe un problema y tú **escribes el programa completo en C++** en el cuadro de respuesta. Hay preguntas de los 7 temas de esta guía, en dos niveles:

- **Básico:** un solo concepto (por ejemplo, un ciclo que suma).
- **Intermedio:** combina conceptos (por ejemplo, un ciclo con un `if` adentro, o un arreglo con dos recorridos).

Se revisa que el programa **resuelva lo que pide el enunciado**, que **use la estructura que se indica** (si dice "usa un ciclo do..while", un `for` no cuenta) y que esté **bien escrito**: que compile, con llaves completas, punto y coma y variables declaradas.

### 0.2 El esqueleto que SIEMPRE debes escribir

Memoriza esta estructura. Casi todas las respuestas empiezan así:

```cpp
#include <iostream>      // para cin y cout
using namespace std;     // para no escribir std::cout

int main() {
    // 1. Declarar variables
    // 2. Leer datos (cin)
    // 3. Procesar (operaciones, decisiones, ciclos)
    // 4. Mostrar resultados (cout)
    return 0;
}
```

Si el problema usa `sqrt` (raíz cuadrada) o `pow` (potencia), agrega también `#include <cmath>`.

### 0.3 Método de 4 pasos para cualquier enunciado

Antes de escribir código, contesta en tu mente (o en una hoja):

| Paso | Pregunta | Ejemplo: "Lee el radio y muestra el área del círculo" |
|---|---|---|
| **1. Entradas** | ¿Qué datos da el usuario? | El radio |
| **2. Salidas** | ¿Qué debo mostrar? | El área |
| **3. Proceso** | ¿Qué fórmula, decisión o repetición conecta entradas con salidas? | área = PI × radio × radio |
| **4. Prueba de escritorio** | Si meto un dato fácil, ¿sale lo correcto? | radio = 2 → 12.5664 ✔ |

La **prueba de escritorio** consiste en "ejecutar" el programa a mano, anotando en una tabla el valor de cada variable paso a paso. Es la mejor forma de encontrar errores sin computadora. En esta guía verás varias.

### 0.4 Diccionario del enunciado: qué significa cada palabra

Esta tabla te ahorra la mayoría de las dudas del examen:

| Si el enunciado dice… | En C++ significa… |
|---|---|
| "lee", "pide", "captura", "solicita" | `cin >> variable;` (normalmente con un `cout` antes que diga qué capturar) |
| "muestra", "imprime", "despliega" | `cout << ... << endl;` |
| "declara" | escribir el tipo y el nombre: `int edad;` `double precio;` |
| "constante" | `const double PI = 3.1416;` (su valor no cambia) |
| "que conserve los decimales", "promedio", "precio", "temperatura" | usa `double`, no `int` |
| "entero", "cantidad de…", "número de veces", "año", "edad" | usa `int` |
| "división entera", "cuántos caben", "cociente" | operador `/` entre dos `int` |
| "residuo", "lo que sobra", "es divisible", "es múltiplo", "par/impar" | operador `%` |
| "si…, si no…" / "indica si es X o Y" | `if (...) { } else { }` |
| "mientras…" | la condición del ciclo se escribe **while(condicion){}** |
| "**hasta que**…" | la condición del ciclo se escribe **do{..}while(condicion);** (ver tema 3) |
| "valor centinela", "termina al capturar 0" | un ciclo que se detiene con un valor especial |
| "vuelve a pedir", "valida", "repite el menú" | casi siempre un `do..while` |
| "del 1 al n", "n veces", "cada uno de los elementos" | casi siempre un `for` |
| "posición", "índice" | el número de casilla de un arreglo, **empieza en 0** |
| "fila", "columna", "matriz", "tabla" | arreglo de dos dimensiones `m[fila][columna]` |
| "usa if..else" | no uses `switch` (en este examen las decisiones son solo con if..else) |

### 0.5 Errores que más puntos cuestan

1. **Dividir dos enteros esperando decimales:** `5 / 2` da `2`, no `2.5`. Solución: que al menos uno sea `double`: `5.0 / 2` o declarar la variable como `double`.
2. **Confundir `=` con `==`:** `=` **asigna** un valor; `==` **compara**. `if (x = 5)` es un error; lo correcto es `if (x == 5)`.
3. **Olvidar el punto y coma** al final de cada instrucción, sobre todo después de `while (...)` en un do..while: `} while (n != 0);`
4. **Variables sin valor inicial:** un acumulador (`suma`) o un contador debe empezar en `0`; si vas a multiplicar (`factorial`), en `1`.
5. **Ciclos infinitos:** si la variable de la condición nunca cambia dentro del ciclo, nunca termina.
6. **Salirte del arreglo:** un arreglo de 5 elementos tiene índices **0 a 4**. Usa `i < 5`, nunca `i <= 5`.
7. **No usar lo que pide el enunciado:** si dice "usa un ciclo while", un `for` no cuenta aunque el resultado sea correcto.

> 💡 **Acentos en la consola:** en los mensajes de `cout` evita acentos y la ñ (escribe `"Anio"`, `"Numero"`), porque muchas consolas de Windows los muestran como símbolos raros. En los comentarios sí puedes usarlos.

---

## 1. Declaración de variables y operaciones aritméticas

### 1.1 Teoría

**Variable:** un espacio en memoria con **nombre** y **tipo** donde guardas un dato. Antes de usarla hay que **declararla**:

```cpp
int edad;                  // declaración
double precio = 99.50;     // declaración con valor inicial
int a = 3, b = 7;          // varias en una línea
const double IVA = 0.16;   // constante: no puede cambiar
```

**Tipos de datos más usados:**

| Tipo | Guarda | Ejemplos |
|---|---|---|
| `int` | enteros | `-3`, `0`, `250` |
| `double` | números con decimales | `3.1416`, `-0.5`, `1500.75` |
| `char` | un solo carácter (entre comillas simples) | `'s'`, `'A'`, `'+'` |
| `bool` | verdadero o falso | `true`, `false` |
| `long long` | enteros muy grandes | factoriales, potencias |

**Reglas para nombres:** pueden llevar letras, números y `_`, pero no pueden empezar con número, no llevan espacios ni acentos, y C++ distingue mayúsculas de minúsculas (`Total` y `total` son variables distintas). Usa nombres que digan qué guardan: `promedio` es mejor que `x`.

**Operadores aritméticos:**

| Operador | Significado | Ejemplo | Resultado |
|---|---|---|---|
| `+` | suma | `7 + 2` | `9` |
| `-` | resta | `7 - 2` | `5` |
| `*` | multiplicación | `7 * 2` | `14` |
| `/` | división | `7 / 2` → **entera** | `3` |
| `/` | división | `7.0 / 2` → **decimal** | `3.5` |
| `%` | residuo (**solo con enteros**) | `7 % 2` | `1` |

**Jerarquía (precedencia):** primero se evalúan los paréntesis, luego `*`, `/` y `%` (de izquierda a derecha) y al final `+` y `-`.

- `2 + 3 * 4` → `14` (primero `3 * 4`)
- `(2 + 3) * 4` → `20`
- El promedio de tres números se escribe `(a + b + c) / 3`, **no** `a + b + c / 3`.

**Operadores de asignación abreviados:** `x += 5` equivale a `x = x + 5`. También existen `-=`, `*=` y `/=`. `x++` suma 1 y `x--` resta 1.

**Biblioteca `<cmath>`:** `sqrt(x)` calcula la raíz cuadrada, `pow(base, exponente)` la potencia y `fabs(x)` el valor absoluto.

**Truco clave de `/` y `%` para separar cantidades:**

- `n % 10` → el **último dígito** de `n` (`583 % 10 = 3`).
- `n / 10` → `n` **sin su último dígito** (`583 / 10 = 58`).
- `total / tamaño` → **cuántos caben**; `total % tamaño` → **cuánto sobra**.

### 1.2 Ejemplo resuelto paso a paso

> **Enunciado:** Escribe un programa en C++ que lea una cantidad total de minutos (entero) y la convierta a días, horas y minutos, usando los operadores `/` y `%`.

**Paso 1. Entradas:** `totalMinutos` (int).
**Paso 2. Salidas:** `dias`, `horas` y `minutos` (int).
**Paso 3. Proceso:**

- Un día tiene 24 × 60 = **1440** minutos, así que `dias = totalMinutos / 1440` (cuántos días completos caben).
- Lo que sobra después de quitar los días es `resto = totalMinutos % 1440`.
- De ese resto, las horas completas son `resto / 60` y los minutos que sobran son `resto % 60`.

**Paso 4. Código:**

```cpp
#include <iostream>
using namespace std;

int main() {
    // 1. Declaración de variables
    int totalMinutos, dias, horas, minutos, resto;

    // 2. Entrada
    cout << "Total de minutos: ";
    cin >> totalMinutos;

    // 3. Proceso
    dias = totalMinutos / 1440;      // 1 dia = 24 * 60 = 1440 minutos
    resto = totalMinutos % 1440;     // minutos que sobran despues de quitar los dias
    horas = resto / 60;              // 1 hora = 60 minutos
    minutos = resto % 60;            // minutos que sobran despues de quitar las horas

    // 4. Salida
    cout << "Dias: " << dias << endl;
    cout << "Horas: " << horas << endl;
    cout << "Minutos: " << minutos << endl;
    return 0;
}
```

**Paso 5. Prueba de escritorio** con `totalMinutos = 4000`:

| Instrucción | Cálculo | Resultado |
|---|---|---|
| `dias = 4000 / 1440` | 1440 cabe 2 veces en 4000 | `dias = 2` |
| `resto = 4000 % 1440` | 4000 − 2 × 1440 = 4000 − 2880 | `resto = 1120` |
| `horas = 1120 / 60` | 60 cabe 18 veces en 1120 | `horas = 18` |
| `minutos = 1120 % 60` | 1120 − 18 × 60 = 1120 − 1080 | `minutos = 40` |

**Salida:**
```
Total de minutos: 4000
Dias: 2
Horas: 18
Minutos: 40
```

**Por qué funciona:** como todas las variables son `int`, la `/` descarta los decimales (eso es justo lo que queremos: días **completos**) y el `%` recupera lo que se descartó.

### 1.3 Ejercicios por realizar

#### Ejercicio 1-A (sencillo): Fahrenheit a Celsius
Escribe un programa que lea una temperatura en grados **Fahrenheit** y la convierta a **Celsius** con la fórmula `C = (F − 32) × 5 / 9`.

| Entrada | Salida esperada |
|---|---|
| `212` | `Celsius: 100` |
| `98.6` | `Celsius: 37` |

> 💡 **Hints:**
> - Usa `double` para las temperaturas.
> - ¡Cuidado! `5 / 9` entre enteros vale **0**. Escribe `5.0 / 9.0`.
> - Los paréntesis en `(F - 32)` son obligatorios: primero se resta y después se multiplica.

#### Ejercicio 1-B (intermedio): Invertir un número de tres cifras
Lee un número entero de **tres cifras** y, usando solo `/` y `%` (**sin ciclos**), construye y muestra el número con las cifras al revés.

| Entrada | Salida esperada |
|---|---|
| `583` | `Invertido: 385` |
| `120` | `Invertido: 21` |

> 💡 **Hints:**
> - Primero separa las cifras: centenas `n / 100`, decenas `(n / 10) % 10` y unidades `n % 10`.
> - Luego "ármalo" al revés: `unidades * 100 + decenas * 10 + centenas`.
> - Con `120` el resultado es `021`, que como número es `21`. Es correcto.

#### Ejercicio 1-C (combinado con if..else): Área de un triángulo con la fórmula de Herón
Lee los tres lados de un triángulo. Si **no** forman un triángulo (algún lado es mayor o igual que la suma de los otros dos), muestra `Los lados no forman un triangulo`. Si lo forman, calcula el semiperímetro `s = (a + b + c) / 2` y el área con la fórmula de Herón: `Área = √( s × (s − a) × (s − b) × (s − c) )`.

| Entrada | Salida esperada |
|---|---|
| `3 4 5` | `Semiperimetro: 6` y `Area: 6` |
| `1 2 10` | `Los lados no forman un triangulo` |

> 💡 **Hints:**
> - Necesitas `#include <cmath>` para `sqrt`.
> - La validación es: `if (a + b <= c || a + c <= b || b + c <= a)`.
> - El cálculo del área va **dentro del else**, porque solo tiene sentido si el triángulo existe.

---

## 2. Decisiones con if..else

### 2.1 Teoría

Un `if` ejecuta un bloque **solo si** la condición es verdadera; el `else` se ejecuta cuando es falsa.

```cpp
if (condicion) {
    // se ejecuta si la condicion es verdadera
} else {
    // se ejecuta si la condicion es falsa
}
```

**Operadores relacionales** (comparan y dan verdadero o falso):

| Operador | Significa | Ejemplo verdadero |
|---|---|---|
| `==` | igual a | `5 == 5` |
| `!=` | diferente de | `5 != 3` |
| `>` / `<` | mayor que / menor que | `7 > 2` |
| `>=` / `<=` | mayor o igual / menor o igual | `6 >= 6` |

**Operadores lógicos** (unen condiciones):

| Operador | Nombre | Es verdadero cuando… | Ejemplo |
|---|---|---|---|
| `&&` | Y (AND) | **las dos** condiciones son verdaderas | `edad >= 18 && edad <= 60` |
| `\|\|` | O (OR) | **al menos una** es verdadera | `cal < 0 \|\| cal > 10` |
| `!` | NO (NOT) | la condición es falsa | `!(n == 0)` |

**Tres formas de usar if..else:**

```cpp
// 1. Simple: una o dos opciones
if (n % 2 == 0) {
    cout << "Par";
} else {
    cout << "Impar";
}

// 2. En cascada (else if): varias opciones excluyentes. Se revisan EN ORDEN
//    y solo se ejecuta la PRIMERA que sea verdadera.
if (cal >= 9) {
    cout << "Excelente";
} else if (cal >= 7) {
    cout << "Bien";
} else {
    cout << "Insuficiente";
}

// 3. Anidado: un if dentro de otro
if (b != 0) {
    if (a / b > 1) {
        cout << "Cociente mayor que 1";
    }
} else {
    cout << "No se puede dividir entre cero";
}
```

**Reglas de oro:**

- **El orden importa en la cascada.** Pon primero el caso **más específico** o **más restrictivo**. Si revisas `cal >= 7` antes que `cal >= 9`, un 10 caería en "Bien".
- **Valida primero lo inválido.** Si un dato puede estar fuera de rango, ese es tu primer `if`.
- **Un rango se escribe con `&&`:** "entre 1 y 10" se escribe `n >= 1 && n <= 10`, **nunca** `1 <= n <= 10`.
- **Fuera de rango se escribe con `||`:** `n < 1 || n > 10`.
- Usa **siempre llaves `{ }`**, aunque el bloque tenga una sola línea; así evitas errores.

### 2.2 Ejemplo resuelto paso a paso

> **Enunciado:** Escribe un programa que lea un número entero e indique si es `Multiplo de 3 y de 5`, solo `Multiplo de 3`, solo `Multiplo de 5`, o `No es multiplo de 3 ni de 5`. Usa if..else.

**Entradas:** `n` (int). **Salida:** uno de cuatro mensajes.

**Proceso:** "n es múltiplo de 3" se traduce como `n % 3 == 0` (dividir entre 3 no deja residuo). Hay cuatro casos excluyentes, así que usamos un if..else en cascada.

**La trampa del orden:** si revisas primero `n % 3 == 0` y n vale 15, el programa diría solo "Multiplo de 3" y nunca llegaría al caso "de 3 y de 5". Por eso **el caso que combina ambas condiciones (`&&`) va primero**.

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;

    cout << "Numero: ";
    cin >> n;

    if (n % 3 == 0 && n % 5 == 0) {          // el caso mas especifico va primero
        cout << "Multiplo de 3 y de 5" << endl;
    } else if (n % 3 == 0) {
        cout << "Multiplo de 3" << endl;
    } else if (n % 5 == 0) {
        cout << "Multiplo de 5" << endl;
    } else {
        cout << "No es multiplo de 3 ni de 5" << endl;
    }
    return 0;
}
```

**Prueba de escritorio:**

| n | `n%3==0 && n%5==0` | `n%3==0` | `n%5==0` | Mensaje |
|---|---|---|---|---|
| 15 | V && V = **V** | (no se revisa) | (no se revisa) | Multiplo de 3 y de 5 |
| 9 | V && F = F | **V** | (no se revisa) | Multiplo de 3 |
| 10 | F && V = F | F | **V** | Multiplo de 5 |
| 7 | F | F | F | No es multiplo de 3 ni de 5 (else) |

### 2.3 Ejercicios por realizar

#### Ejercicio 2-A (sencillo): El menor de dos números
Lee dos números y muestra cuál es el **menor**. Si son iguales, muestra `Son iguales`.

| Entrada | Salida esperada |
|---|---|
| `8 3` | `El menor es 3` |
| `4 4` | `Son iguales` |

> 💡 **Hint:** son tres casos (a menor, b menor, iguales), así que usa `if`, `else if` y `else`.

#### Ejercicio 2-B (intermedio): Precio de un boleto según la edad
Un museo cobra según la edad: menores de 5 años **entran gratis**; de 5 a 17 pagan el **50 %**; de 18 a 59 pagan el **precio completo**; de 60 en adelante tienen **30 % de descuento**. Lee el precio base y la edad, y muestra cuánto se paga. Si es gratis, muestra `Gratis`. Si la edad es negativa, muestra `Edad invalida`.

| Entrada (precio, edad) | Salida esperada |
|---|---|
| `200 70` | `Precio a pagar: 140` |
| `200 12` | `Precio a pagar: 100` |
| `200 30` | `Precio a pagar: 200` |
| `200 3` | `Gratis` |

> 💡 **Hints:**
> - Primero el caso inválido (`edad < 0`); luego los rangos de **menor a mayor** edad.
> - Gracias al orden de la cascada, `else if (edad < 18)` ya implica que la edad es mayor o igual a 5; no necesitas `&&`.
> - "30 % de descuento" significa pagar el 70 %: `precio * 0.70`.

#### Ejercicio 2-C (combinado con aritmética y tipo char): Calculadora de una operación
Lee una operación escrita como `numero operador numero` (por ejemplo `8 / 2`) y muestra el resultado. Los operadores válidos son `+`, `-`, `*` y `/`. Si se intenta dividir entre 0, muestra `No se puede dividir entre cero`; si el operador no es válido, muestra `Operador invalido`.

| Entrada | Salida esperada |
|---|---|
| `8 / 2` | `Resultado: 4` |
| `7 * 6` | `Resultado: 42` |
| `5 / 0` | `No se puede dividir entre cero` |
| `3 % 2` | `Operador invalido` |

> 💡 **Hints:**
> - Declara `char op;` y léelo así: `cin >> a >> op >> b;`.
> - Los caracteres se comparan con comillas **simples**: `if (op == '+')`.
> - La revisión de "entre cero" es un `if` **anidado** dentro del caso `'/'`.
> - Recuerda: aquí no se usa `switch`, todo es con if..else.

---

## 3. Ciclo while

### 3.1 Teoría

Un **ciclo** repite un bloque de instrucciones. El `while` **revisa la condición antes** de cada vuelta: si es verdadera entra al ciclo; si es falsa, se lo salta y sigue con el resto del programa.

```cpp
while (condicion) {
    // cuerpo: se repite mientras la condicion sea verdadera
    // ¡algo aquí adentro debe cambiar la condicion!
}
```

Si la condición es falsa desde el principio, **el cuerpo no se ejecuta ni una vez**. Por eso el `while` se usa cuando **no sabes cuántas veces** se va a repetir algo.

**Las 3 partes de todo ciclo controlado por una variable:**

```cpp
int i = 1;            // 1. INICIALIZACIÓN: valor de arranque
while (i <= 5) {      // 2. CONDICIÓN: ¿sigo?
    cout << i << " ";
    i++;              // 3. ACTUALIZACIÓN: acerca el ciclo a su fin
}
// Muestra: 1 2 3 4 5
```

Si olvidas la actualización, la condición nunca cambia y el ciclo es **infinito**.

**Patrones que debes dominar** (aparecen en todos los ciclos):

| Patrón | Para qué sirve | Inicia en | Dentro del ciclo |
|---|---|---|---|
| **Contador** | contar cuántas veces pasa algo | `0` | `contador++;` |
| **Acumulador (suma)** | sumar valores | `0` | `suma += valor;` |
| **Acumulador (producto)** | multiplicar valores | `1` | `producto *= valor;` |
| **Máximo / mínimo** | guardar el mayor o el menor | el primer dato (o un valor seguro) | `if (x > mayor) mayor = x;` |
| **Bandera (bool)** | recordar si algo ocurrió | `false` | `encontrado = true;` |

**Ciclo con centinela:** el usuario captura datos hasta escribir un valor especial (el **centinela**, por ejemplo 0 o −1) que **no se procesa**. El esquema es:

```cpp
cin >> dato;              // 1. Leer ANTES del ciclo
while (dato != CENTINELA) {
    // 2. Procesar el dato
    cin >> dato;          // 3. Leer de nuevo AL FINAL del ciclo
}
```

**"Mientras" vs. "hasta que" (¡muy preguntado!):**

- "Repite **mientras** n sea mayor que 0" → `while (n > 0)`.
- "Repite **hasta que** el usuario capture 0" → el ciclo sigue mientras el dato **no** sea 0 → `while (dato != 0)`.
- **Regla:** con "hasta que", la condición del `while` es la **contraria** de lo que dice el enunciado.

| "hasta que…" | condición del while |
|---|---|
| …sea 0 | `!= 0` |
| …sea negativo | `>= 0` |
| …acierte la clave | `clave != correcta` |
| …el saldo llegue al doble | `saldo < objetivo` |

**Cuenta regresiva:** solo invierte las tres partes: empieza alto, la condición mira hacia abajo y la actualización resta.

```cpp
int n = 5;
while (n >= 1) {
    cout << n << " ";
    n--;
}
// Muestra: 5 4 3 2 1
```

### 3.2 Ejemplo resuelto paso a paso

> **Enunciado:** Una tienda registra sus ventas del día. Escribe un programa que lea el importe de cada venta hasta que se capture 0. Usando un ciclo while, muestra el total vendido, el número de ventas y la venta mayor. Si no hubo ventas, muestra `No hubo ventas`.

**Entradas:** varias ventas (double) que terminan con 0, el **centinela**.
**Salidas:** total (acumulador), número de ventas (contador) y venta mayor (máximo).
**Proceso:** usamos el esquema de centinela (leer antes del ciclo y al final de cada vuelta) y en cada vuelta actualizamos los tres patrones.

```cpp
#include <iostream>
using namespace std;

int main() {
    double venta, total = 0, mayor = 0;   // acumulador y "record" empiezan en 0
    int numVentas = 0;                     // contador empieza en 0

    cout << "Venta (0 para terminar): ";
    cin >> venta;                          // lectura ANTES del ciclo

    while (venta != 0) {                   // centinela: el 0 detiene el ciclo
        total += venta;                    // acumulador
        numVentas++;                       // contador
        if (venta > mayor) {               // ¿rompe el record?
            mayor = venta;
        }
        cout << "Venta (0 para terminar): ";
        cin >> venta;                      // lectura AL FINAL del ciclo
    }

    if (numVentas > 0) {
        cout << "Total vendido: " << total << endl;
        cout << "Numero de ventas: " << numVentas << endl;
        cout << "Venta mayor: " << mayor << endl;
    } else {
        cout << "No hubo ventas" << endl;
    }
    return 0;
}
```

**Prueba de escritorio** con las ventas `250, 120, 400, 80, 0`:

| Vuelta | `venta` leída | ¿`venta != 0`? | `total` | `numVentas` | `mayor` |
|---|---|---|---|---|---|
| inicio | 250 | V | 0 → **250** | 0 → **1** | 0 → **250** |
| 2 | 120 | V | **370** | **2** | 250 (120 no es mayor) |
| 3 | 400 | V | **770** | **3** | **400** |
| 4 | 80 | V | **850** | **4** | 400 |
| 5 | 0 | **F** → sale del ciclo | 850 | 4 | 400 |

**Salida:** `Total vendido: 850`, `Numero de ventas: 4`, `Venta mayor: 400`.

**Detalles importantes:**

- El 0 **no** se suma, porque se lee al final de la vuelta y la condición se revisa antes de procesarlo.
- Si lo primero que se captura es 0, el ciclo no se ejecuta ni una vez, `numVentas` queda en 0 y el `if` final muestra "No hubo ventas". Así también evitas dividir entre cero si te piden un promedio.
- Iniciar `mayor` en 0 funciona porque las ventas son positivas. Si pudiera haber números negativos, inicia `mayor` con el **primer dato** leído.

### 3.3 Ejercicios por realizar

#### Ejercicio 3-A (sencillo): Cuenta regresiva de 2 en 2
Lee un número entero `n` y, con un ciclo while, muestra la cuenta regresiva desde `n` **bajando de 2 en 2** mientras el número no sea negativo.

| Entrada | Salida esperada |
|---|---|
| `10` | `10 8 6 4 2 0` |
| `7` | `7 5 3 1` |

> 💡 **Hints:** la condición es `n >= 0` y la actualización es `n -= 2`. Haz la prueba de escritorio con 7: ¿por qué no aparece el −1?

#### Ejercicio 3-B (intermedio): ¿Es palíndromo?
Un número es **palíndromo** si se lee igual al derecho y al revés (121, 12321). Lee un entero positivo y, con un ciclo while, indica `Es palindromo` o `No es palindromo`.

| Entrada | Salida esperada |
|---|---|
| `12321` | `Es palindromo` |
| `1234` | `No es palindromo` |

> 💡 **Hints:**
> - Para invertir un número de **cualquier** tamaño, repite mientras `n > 0`: `invertido = invertido * 10 + n % 10;` y luego `n = n / 10;`.
> - ¡Cuidado! El ciclo **destruye** `n` (termina en 0). Guarda una copia **antes**: `int original = n;`.
> - Al final, compara `invertido == original`.

#### Ejercicio 3-C (combinado con if..else): Adivina el número
El número secreto es la constante `const int SECRETO = 37;`. El usuario captura intentos hasta adivinarlo. En cada intento fallido muestra `Es mayor` (si el secreto es mayor que el intento) o `Es menor`. Al acertar, muestra `Adivinaste en X intentos`.

| Entrada (intentos) | Salida esperada |
|---|---|
| `50 20 37` | `Es menor`, `Es mayor`, `Adivinaste en 3 intentos` |

> 💡 **Hints:**
> - "Hasta que adivine" se traduce como `while (intento != SECRETO)`.
> - Lee el primer intento **antes** del ciclo (contador en 1) y los siguientes **al final** de cada vuelta (contador + 1).
> - El `if..else` de las pistas va **dentro** del ciclo.

---

## 4. Ciclo do..while

### 4.1 Teoría

El `do..while` es como el `while`, pero **revisa la condición al final**. Por eso **el cuerpo se ejecuta al menos una vez**, aunque la condición sea falsa desde el principio.

```cpp
do {
    // cuerpo: se ejecuta al menos una vez
} while (condicion);   // ← ¡lleva punto y coma!
```

**while vs. do..while:**

| | `while` | `do..while` |
|---|---|---|
| ¿Cuándo revisa la condición? | **antes** de cada vuelta | **después** de cada vuelta |
| Mínimo de ejecuciones | 0 | **1** |
| Punto y coma al final | no | **sí**, después de `while (...)` |
| Uso típico | centinelas, condiciones que pueden ser falsas desde el inicio | **validar datos, menús, "¿desea continuar?"** |

```cpp
int x = 10;
while (x < 5) { cout << "A"; }        // no imprime nada
do { cout << "B"; } while (x < 5);    // imprime B una vez
```

**Los tres usos clásicos del do..while:**

**1. Validación:** pedir un dato **hasta que** sea válido. La condición describe el dato **inválido**.
```cpp
do {
    cout << "Edad (0 a 120): ";
    cin >> edad;
} while (edad < 0 || edad > 120);   // repite MIENTRAS sea invalida
```

**2. Menú:** mostrar opciones hasta que el usuario elija "Salir".
```cpp
do {
    // mostrar opciones
    // leer opcion
    // if..else para cada opcion
} while (opcion != OPCION_SALIR);
```

**3. "¿Desea continuar? (s/n)":**
```cpp
char resp;
do {
    // hacer el trabajo
    cout << "Desea continuar? (s/n): ";
    cin >> resp;
} while (resp == 's' || resp == 'S');   // acepta minuscula y mayuscula
```

> 💡 Un `do..while` no necesita leer el dato antes del ciclo: la primera lectura ocurre dentro, porque el cuerpo siempre se ejecuta al menos una vez.

### 4.2 Ejemplo resuelto paso a paso

> **Enunciado:** Escribe un programa con un menú que se repita usando un ciclo do..while, con las opciones: 1) Kilómetros a millas (× 0.621371), 2) Kilogramos a libras (× 2.20462) y 3) Salir. En las opciones 1 y 2 pide la cantidad y muestra la conversión. Con cualquier otra opción muestra `Opcion invalida`. El programa termina al elegir 3.

**Por qué do..while:** el menú debe mostrarse **al menos una vez** antes de saber qué elige el usuario.
**Estructura:** `do { mostrar menú → leer opción → if..else por opción } while (opcion != 3);`

```cpp
#include <iostream>
using namespace std;

int main() {
    int opcion;
    double cantidad;

    do {
        cout << endl << "--- CONVERTIDOR ---" << endl;
        cout << "1) Kilometros a millas" << endl;
        cout << "2) Kilogramos a libras" << endl;
        cout << "3) Salir" << endl;
        cout << "Opcion: ";
        cin >> opcion;

        if (opcion == 1) {
            cout << "Kilometros: ";
            cin >> cantidad;
            cout << cantidad << " km = " << cantidad * 0.621371 << " millas" << endl;
        } else if (opcion == 2) {
            cout << "Kilogramos: ";
            cin >> cantidad;
            cout << cantidad << " kg = " << cantidad * 2.20462 << " libras" << endl;
        } else if (opcion == 3) {
            cout << "Hasta luego" << endl;
        } else {
            cout << "Opcion invalida" << endl;
        }
    } while (opcion != 3);

    return 0;
}
```

**Prueba de escritorio** con las entradas `1, 10, 2, 5, 4, 3`:

| Vuelta | `opcion` | Rama que se ejecuta | Salida | ¿`opcion != 3`? |
|---|---|---|---|---|
| 1 | 1 | km → millas con 10 | `10 km = 6.21371 millas` | V, repite |
| 2 | 2 | kg → libras con 5 | `5 kg = 11.0231 libras` | V, repite |
| 3 | 4 | `else` | `Opcion invalida` | V, repite |
| 4 | 3 | despedida | `Hasta luego` | **F**, termina |

**Detalles importantes:**

- La opción 3 tiene su propio `else if` para que **no** caiga en "Opcion invalida".
- Las variables `opcion` y `cantidad` se declaran **fuera** del `do`, porque la condición `while (opcion != 3)` necesita ver `opcion`.

### 4.3 Ejercicios por realizar

#### Ejercicio 4-A (sencillo): Del 10 al 1
Con un ciclo do..while, muestra los números del **10 al 1** (en orden descendente).

| Entrada | Salida esperada |
|---|---|
| (ninguna) | `10 9 8 7 6 5 4 3 2 1` |

> 💡 **Hint:** inicia en 10, resta 1 en cada vuelta y repite mientras `i >= 1`.

#### Ejercicio 4-B (intermedio): Promedio con validación y "¿otra?"
Pide calificaciones una por una. Cada calificación debe **validarse** (0 a 10) con un do..while: si está fuera de rango, muestra `Fuera de rango` y vuelve a pedirla. Después de cada calificación válida, pregunta `Otra calificacion? (s/n)`. Al terminar, muestra cuántas calificaciones se capturaron y su promedio.

| Entrada | Salida esperada |
|---|---|
| `8 s 11 6 s 10 n` | `Fuera de rango` (por el 11), `Calificaciones capturadas: 3`, `Promedio: 8` |

> 💡 **Hints:**
> - Son **dos do..while anidados**: el de adentro valida la calificación y el de afuera repite mientras la respuesta sea `'s'` o `'S'`.
> - Dentro del ciclo de validación, usa un `if` para mostrar "Fuera de rango" solo cuando el dato sea inválido.
> - El contador y el acumulador se actualizan **después** del ciclo de validación, cuando el dato ya es válido.

#### Ejercicio 4-C (combinado con for): Menú matemático
Con un do..while, muestra un menú: 1) Tabla de multiplicar, 2) Factorial, 3) Salir. La opción 1 pide `n` y muestra su tabla del 1 al 10 **usando un for**. La opción 2 pide `n` y calcula su factorial **usando un for**. Cualquier otra opción muestra `Opcion invalida`.

| Entrada | Salida esperada |
|---|---|
| `1 3 2 5 3` | la tabla del 3 (de `3 x 1 = 3` a `3 x 10 = 30`) y luego `Factorial: 120` |

> 💡 **Hints:**
> - El `for` va **dentro** de la rama `if (opcion == 1)`: un ciclo dentro de otro.
> - El factorial es un acumulador de producto: empieza en **1** y usa `long long`.
> - La estructura es la misma que la del ejemplo resuelto 4.2; solo cambia lo que hace cada opción.

---

## 5. Ciclo for

### 5.1 Teoría

El `for` junta en **una sola línea** las tres partes de un ciclo. Úsalo cuando **sabes cuántas veces** se repite (del 1 al n, n veces, cada elemento de un arreglo).

```cpp
for (inicializacion; condicion; actualizacion) {
    // cuerpo
}
```

Orden de ejecución: **1)** la inicialización se ejecuta una sola vez; **2)** se revisa la condición (si es falsa, el ciclo termina); **3)** se ejecuta el cuerpo; **4)** se ejecuta la actualización y se regresa al paso 2.

**Equivalencia con while:**
```cpp
for (int i = 1; i <= 5; i++) {        int i = 1;
    cout << i;                         while (i <= 5) {
}                                          cout << i;
                                           i++;
                                       }
```

**Variaciones que debes saber hacer:**

| Quiero… | for |
|---|---|
| del 1 al n | `for (int i = 1; i <= n; i++)` |
| n veces (empezando en 0) | `for (int i = 0; i < n; i++)` |
| de n a 1 (**regresivo**) | `for (int i = n; i >= 1; i--)` |
| de 2 en 2 (pares) | `for (int i = 2; i <= n; i += 2)` |
| de 10 en 10 hacia abajo | `for (int i = 100; i >= 0; i -= 10)` |

**Ciclos anidados:** un `for` dentro de otro. Por **cada** vuelta del ciclo de afuera, el de adentro da **todas** sus vueltas. Con 3 vueltas afuera y 4 adentro, el cuerpo interno se ejecuta 3 × 4 = 12 veces.

```cpp
for (int i = 1; i <= 3; i++) {         // filas
    for (int j = 1; j <= 4; j++) {     // columnas
        cout << "* ";
    }
    cout << endl;                      // salto de línea al terminar cada fila
}
// * * * *
// * * * *
// * * * *
```

**Truco para figuras:** si el límite del ciclo interno depende de `i` (`j <= i`), cada fila tiene un tamaño distinto y se forma un triángulo.

**Errores comunes:**

- `for (int i = 1; i <= n; i++);` ← ese `;` antes de la llave hace que el cuerpo quede **fuera** del ciclo.
- Usar la misma variable (`i`) en dos for anidados: el de adentro debe usar otra (`j`).

### 5.2 Ejemplo resuelto paso a paso

> **Enunciado:** Escribe un programa que lea un número entero positivo y, usando un ciclo for, muestre todos sus divisores y cuántos tiene.

**Entradas:** `n`. **Salidas:** la lista de divisores y el total.
**Proceso:** un número `i` es divisor de `n` si `n % i == 0`. Los candidatos van del 1 al n, así que sabemos cuántas vueltas dar: es un caso para `for`. Adentro, un `if` filtra los divisores y un **contador** los cuenta.

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, contador = 0;

    cout << "Numero: ";
    cin >> n;

    cout << "Divisores de " << n << ": ";
    for (int i = 1; i <= n; i++) {     // i toma los valores 1, 2, 3, ..., n
        if (n % i == 0) {              // i divide exacto a n
            cout << i << " ";
            contador++;
        }
    }
    cout << endl;
    cout << "Total de divisores: " << contador << endl;
    return 0;
}
```

**Prueba de escritorio** con `n = 12`:

| `i` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `12 % i` | 0 | 0 | 0 | 0 | 2 | 0 | 5 | 4 | 3 | 2 | 1 | 0 |
| ¿divisor? | ✔ | ✔ | ✔ | ✔ | | ✔ | | | | | | ✔ |
| `contador` | 1 | 2 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 6 |

**Salida:** `Divisores de 12: 1 2 3 4 6 12` y `Total de divisores: 6`.

**Para pensar:** un número es **primo** si tiene exactamente 2 divisores (1 y él mismo). Con este mismo programa, ¿qué `if` agregarías al final para decir si `n` es primo?

### 5.3 Ejercicios por realizar

#### Ejercicio 5-A (sencillo): Cuenta regresiva de 10 en 10
Con un ciclo for, muestra los números del **100 al 0, bajando de 10 en 10**.

| Entrada | Salida esperada |
|---|---|
| (ninguna) | `100 90 80 70 60 50 40 30 20 10 0` |

> 💡 **Hint:** las tres partes van invertidas respecto a un for normal: empieza en 100, la condición es `i >= 0` y la actualización es `i -= 10`.

#### Ejercicio 5-B (intermedio): Suma de la serie armónica
Lee un entero `n` y, con un for, calcula `1 + 1/2 + 1/3 + ... + 1/n`.

| Entrada | Salida esperada |
|---|---|
| `4` | `Suma: 2.08333` |
| `1` | `Suma: 1` |

> 💡 **Hints:**
> - El acumulador debe ser `double` y empezar en 0.
> - Escribe `1.0 / i`, **no** `1 / i`: con enteros, `1 / 2` vale 0 y la suma saldría mal.

#### Ejercicio 5-C (combinado con while): Triángulo invertido de números
Lee un número `n` y **valídalo con un ciclo while**: mientras no esté entre 1 y 9, muestra `Fuera de rango` y vuelve a pedirlo. Después, con **for anidados**, dibuja un triángulo invertido.

| Entrada | Salida esperada |
|---|---|
| `12 0 4` | `Fuera de rango` (dos veces) y luego el triángulo: |

```
1 2 3 4
1 2 3
1 2
1
```

> 💡 **Hints:**
> - Validación con while: lee antes del ciclo y repite `while (n < 1 || n > 9)`.
> - El ciclo de afuera es **regresivo**: `for (int i = n; i >= 1; i--)` (cada fila tiene un número menos).
> - El de adentro imprime del 1 hasta `i`: `for (int j = 1; j <= i; j++)`.

---

## 6. Arreglos de una dimensión

### 6.1 Teoría

Un **arreglo** es un conjunto de variables **del mismo tipo** con un solo nombre. A cada casilla se accede por su **índice** (posición), que **empieza en 0**.

```cpp
int edades[5];                            // 5 casillas: edades[0] ... edades[4]
double precios[3] = {10.5, 20.0, 7.25};   // declaración con valores iniciales
int contadores[10] = {0};                 // las 10 casillas inician en 0
const int N = 6;
double datos[N];                          // el tamaño puede ser una constante
```

Así se ve en memoria `int a[5] = {12, 45, 7, 23, 56};`:

| Índice | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Valor | 12 | 45 | 7 | 23 | 56 |

`a[0]` vale 12, `a[4]` vale 56 y **`a[5]` no existe**: usarlo es un error grave, porque lees memoria que no es tuya.

**El recorrido: arreglo + for son inseparables:**

```cpp
// Leer (llenar)
for (int i = 0; i < 5; i++) {
    cout << "Elemento " << i << ": ";
    cin >> a[i];
}

// Mostrar
for (int i = 0; i < 5; i++) {
    cout << a[i] << " ";
}

// Mostrar al revés
for (int i = 4; i >= 0; i--) {
    cout << a[i] << " ";
}
```

**Operaciones típicas (todas son un recorrido con un patrón de ciclo):**

| Operación | Idea |
|---|---|
| Suma o promedio | acumulador: `suma += a[i];` y luego `suma / N` |
| Mayor o menor | inicia con `a[0]` y recorre desde `i = 1` comparando |
| **Posición** del mayor | guarda el **índice**: `if (a[i] > a[pos]) pos = i;` |
| Contar los que cumplen algo | contador dentro de un `if` |
| Buscar un valor | recorre y compara `a[i] == buscado` (usa una bandera o guarda la posición) |
| Contar frecuencias | arreglo de contadores: `cont[valor]++;` |
| Ordenar (burbuja) | for anidados; si `a[j] > a[j+1]`, intercámbialos con una variable auxiliar |

**Intercambio (swap) de dos casillas**, necesario para ordenar:
```cpp
aux = a[j];
a[j] = a[j + 1];
a[j + 1] = aux;
```

**¿Por qué a veces hay que recorrer dos veces?** Si necesitas comparar contra el **promedio**, primero tienes que conocerlo: un recorrido calcula el promedio y un segundo recorrido compara cada elemento contra él. Para eso existen los arreglos: **guardan los datos para volver a usarlos**.

### 6.2 Ejemplo resuelto paso a paso

> **Enunciado:** Escribe un programa que declare un arreglo para las temperaturas de los 7 días de la semana, las lea, y muestre el promedio semanal, qué día fue el más caluroso (con su temperatura) y cuántos días estuvieron arriba del promedio.

**Entradas:** 7 temperaturas (double), guardadas en `temp[7]`.
**Salidas:** el promedio, el día más caluroso y cuántos días quedaron arriba del promedio.
**Proceso:**

1. **Primer recorrido:** llenar el arreglo y acumular la suma. Después, `promedio = suma / 7`.
2. **Segundo recorrido:** buscar el **índice** del mayor y contar los días con temperatura mayor al promedio. Hace falta un segundo recorrido porque el promedio no se conoce hasta terminar el primero.
3. **El índice empieza en 0, pero los días empiezan en 1:** por eso se muestra `diaMax + 1`.

```cpp
#include <iostream>
using namespace std;

int main() {
    const int DIAS = 7;
    double temp[DIAS];                 // 7 casillas: temp[0] ... temp[6]
    double suma = 0, promedio;
    int diaMax = 0, arriba = 0;        // diaMax guarda el INDICE del mayor

    // Recorrido 1: llenar el arreglo y sumar
    for (int i = 0; i < DIAS; i++) {
        cout << "Temperatura del dia " << i + 1 << ": ";
        cin >> temp[i];
        suma += temp[i];
    }
    promedio = suma / DIAS;

    // Recorrido 2: buscar el mayor y contar los que superan el promedio
    for (int i = 0; i < DIAS; i++) {
        if (temp[i] > temp[diaMax]) {
            diaMax = i;
        }
        if (temp[i] > promedio) {
            arriba++;
        }
    }

    cout << "Promedio semanal: " << promedio << endl;
    cout << "Dia mas caluroso: " << diaMax + 1 << " con " << temp[diaMax] << " grados" << endl;
    cout << "Dias arriba del promedio: " << arriba << endl;
    return 0;
}
```

**Prueba de escritorio** con `22 25 19 28 24 21 26`:

| `i` (índice) | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| `temp[i]` | 22 | 25 | 19 | 28 | 24 | 21 | 26 |
| `suma` | 22 | 47 | 66 | 94 | 118 | 139 | **165** |

`promedio = 165 / 7 = 23.5714`

| `i` | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| `diaMax` | 0 | 1 | 1 | **3** | 3 | 3 | 3 |
| ¿`temp[i] > 23.57`? | | ✔ | | ✔ | ✔ | | ✔ |
| `arriba` | 0 | 1 | 1 | 2 | 3 | 3 | **4** |

**Salida:**
```
Promedio semanal: 23.5714
Dia mas caluroso: 4 con 28 grados
Dias arriba del promedio: 4
```

**Detalle:** se guarda el **índice** del mayor (`diaMax`), no su valor, porque con el índice obtienes las dos cosas: el día (`diaMax + 1`) y la temperatura (`temp[diaMax]`).

### 6.3 Ejercicios por realizar

#### Ejercicio 6-A (sencillo): Elementos en posiciones pares
Declara un arreglo de 6 enteros y léelo. Muestra solo los elementos que están en los **índices pares** (0, 2 y 4) y su suma.

| Entrada | Salida esperada |
|---|---|
| `5 8 2 7 9 4` | `5 2 9` y `Suma: 16` |

> 💡 **Hint:** no necesitas un `if`: el for puede avanzar de 2 en 2 (`i += 2`). Ojo: se piden las **posiciones** pares, no los **valores** pares.

#### Ejercicio 6-B (intermedio): Ordenar de mayor a menor
Declara un arreglo de 6 enteros, léelo y ordénalo **de mayor a menor** con el método de la burbuja. Muestra el arreglo ordenado.

| Entrada | Salida esperada |
|---|---|
| `5 1 4 2 8 3` | `8 5 4 3 2 1` |

> 💡 **Hints:**
> - Es la burbuja normal con la **lógica invertida**: intercambia cuando `a[j] < a[j + 1]`.
> - Ciclo externo: `for (int i = 0; i < 5; i++)`. Ciclo interno: `for (int j = 0; j < 5 - i; j++)`. Con `j < 5 - i`, `j + 1` nunca se sale del arreglo.
> - Haz la prueba de escritorio de la primera pasada: el **menor** debe quedar al final.

#### Ejercicio 6-C (combinado con do..while): Buscador de apariciones
Declara e inicializa el arreglo `{4, 7, 2, 7, 9, 7, 1, 2}`. Pide un valor y muestra **cuántas veces aparece y en qué posiciones**, o `No aparece`. Después pregunta `Buscar otro? (s/n)` y repite con un do..while.

| Entrada | Salida esperada |
|---|---|
| `7 s 5 n` | `Aparece 3 veces en las posiciones: 1 3 5` y luego `No aparece` |

> 💡 **Hints:**
> - Primero cuenta las apariciones con un recorrido. Si el contador es 0, muestra "No aparece"; si no, haz un **segundo recorrido** para imprimir las posiciones.
> - El contador debe **reiniciarse en 0** en cada búsqueda, así que declara `int veces = 0;` **dentro** del do.

---

## 7. Arreglos de dos dimensiones (matrices)

### 7.1 Teoría

Una **matriz** es un arreglo con **filas y columnas**, como una tabla de Excel. Cada casilla se identifica con dos índices: `m[fila][columna]`, y **ambos empiezan en 0**.

```cpp
int m[3][4];                   // 3 filas x 4 columnas = 12 casillas
int t[2][3] = {{1, 2, 3},      // fila 0
               {4, 5, 6}};     // fila 1
```

Así se ven los índices de `t`:

| | columna 0 | columna 1 | columna 2 |
|---|---|---|---|
| **fila 0** | `t[0][0]` = 1 | `t[0][1]` = 2 | `t[0][2]` = 3 |
| **fila 1** | `t[1][0]` = 4 | `t[1][1]` = 5 | `t[1][2]` = 6 |

**Recorrido con dos for anidados**: el de afuera recorre las **filas** (`i`) y el de adentro las **columnas** (`j`).

```cpp
// Leer
for (int i = 0; i < FILAS; i++) {
    for (int j = 0; j < COLS; j++) {
        cin >> m[i][j];
    }
}

// Mostrar como tabla
for (int i = 0; i < FILAS; i++) {
    for (int j = 0; j < COLS; j++) {
        cout << m[i][j] << "\t";   // \t es un tabulador: alinea las columnas
    }
    cout << endl;                  // salto de línea al terminar CADA fila
}
```

**Recetas para matrices** (los índices te dicen qué parte estás recorriendo):

| Quiero… | Cómo |
|---|---|
| Suma de **toda** la matriz | acumulador dentro de los dos for |
| Suma de **cada fila** | for de filas afuera; reinicia `suma = 0` **antes** del for de columnas y muéstrala **después** |
| Suma de **cada columna** | **invierte** los ciclos: for de columnas (`j`) afuera y de filas (`i`) adentro |
| Diagonal principal (matriz cuadrada) | casillas donde `i == j` → un solo for: `m[i][i]` |
| Diagonal secundaria (n × n) | casillas donde `j == n - 1 - i` → `m[i][n - 1 - i]` |
| Transpuesta | `t[j][i] = m[i][j]` (las filas se vuelven columnas) |
| Suma de matrices | `C[i][j] = A[i][j] + B[i][j]` |
| Multiplicación (2×2) | `C[i][j]` = suma de `A[i][k] * B[k][j]`, con un tercer for en `k` |
| Mayor y su posición | guarda **fila y columna**: `if (m[i][j] > m[f][c]) { f = i; c = j; }` |

**Para recordar:** cuando el enunciado dice "por cada fila" o "por cada alumno" (si cada fila es un alumno), el resultado se calcula y se muestra **dentro** del for de filas, pero **fuera** del for de columnas.

### 7.2 Ejemplo resuelto paso a paso

> **Enunciado:** Un estacionamiento tiene 3 filas con 4 lugares cada una. Escribe un programa que use una matriz de 3 × 4 donde cada casilla vale 1 si el lugar está ocupado o 0 si está libre. Lee el estado de los 12 lugares y muestra cuántos lugares ocupados hay en cada fila, el total de ocupados y el total de libres.

**Entradas:** 12 valores (0 o 1) en `lugar[3][4]`.
**Salidas:** ocupados por fila, total de ocupados y total de libres.
**Proceso:**

1. Leer con dos for anidados.
2. Para "**por cada fila**", el contador `ocupadosFila` se **reinicia en 0 al empezar cada fila** y se **muestra al terminarla**.
3. El total general se acumula sumando el resultado de cada fila.
4. Libres = total de lugares (3 × 4) − ocupados.

```cpp
#include <iostream>
using namespace std;

int main() {
    const int FILAS = 3, COLS = 4;
    int lugar[FILAS][COLS];            // 1 = ocupado, 0 = libre
    int totalOcupados = 0;

    // Lectura: un ciclo para filas y otro para columnas
    for (int i = 0; i < FILAS; i++) {
        for (int j = 0; j < COLS; j++) {
            cout << "Fila " << i + 1 << ", lugar " << j + 1 << " (1 ocupado, 0 libre): ";
            cin >> lugar[i][j];
        }
    }

    // Proceso: contar por fila y acumular el total
    for (int i = 0; i < FILAS; i++) {
        int ocupadosFila = 0;          // se reinicia en cada fila
        for (int j = 0; j < COLS; j++) {
            if (lugar[i][j] == 1) {
                ocupadosFila++;
            }
        }
        cout << "Fila " << i + 1 << ": " << ocupadosFila << " ocupados" << endl;
        totalOcupados += ocupadosFila;
    }

    cout << "Total ocupados: " << totalOcupados << endl;
    cout << "Total libres: " << FILAS * COLS - totalOcupados << endl;
    return 0;
}
```

**Prueba de escritorio:** con la matriz

| | lugar 1 | lugar 2 | lugar 3 | lugar 4 | `ocupadosFila` | `totalOcupados` |
|---|---|---|---|---|---|---|
| **fila 1** | 1 | 0 | 1 | 1 | 3 | 3 |
| **fila 2** | 0 | 0 | 1 | 0 | 1 | 4 |
| **fila 3** | 1 | 1 | 1 | 1 | 4 | **8** |

**Salida:**
```
Fila 1: 3 ocupados
Fila 2: 1 ocupados
Fila 3: 4 ocupados
Total ocupados: 8
Total libres: 4
```

**Error típico:** si declaras `ocupadosFila = 0` **antes** de ambos ciclos, no se reinicia y la fila 2 mostraría 4 (los 3 de la fila 1 más 1). La posición de la inicialización lo es todo.

### 7.3 Ejercicios por realizar

#### Ejercicio 7-A (sencillo): Diagonal secundaria
Declara una matriz de enteros de 3 × 3, léela y muestra la suma de su **diagonal secundaria** (la que va de la esquina superior derecha a la inferior izquierda).

| Entrada | Salida esperada |
|---|---|
| `2 4 6 1 3 5 7 9 8` | `Suma de la diagonal secundaria: 16` (6 + 3 + 7) |

> 💡 **Hints:**
> - Dibuja la matriz y marca las casillas `[0][2]`, `[1][1]` y `[2][0]`. ¿Qué relación hay entre la fila y la columna?
> - Se resuelve con **un solo** for: `m[i][2 - i]`.

#### Ejercicio 7-B (intermedio): ¿La matriz es simétrica?
Una matriz cuadrada es **simétrica** si es igual a su transpuesta, es decir, si `m[i][j] == m[j][i]` para todas las casillas. Lee una matriz de 3 × 3 e indica `Es simetrica` o `No es simetrica`.

| Entrada | Salida esperada |
|---|---|
| `1 2 3 2 5 6 3 6 9` | `Es simetrica` |
| `1 2 3 4 5 6 7 8 9` | `No es simetrica` |

> 💡 **Hints:**
> - Usa una **bandera**: `bool simetrica = true;`. Si encuentras **una sola** casilla donde `m[i][j] != m[j][i]`, cámbiala a `false`.
> - El mensaje se decide **después** de terminar los ciclos, no dentro de ellos.

#### Ejercicio 7-C (combinado con do..while e if..else): Menú de matriz
Lee una matriz de 3 × 3 y después muestra un menú con do..while: 1) Mostrar la matriz como tabla, 2) Multiplicar todos los elementos por un número k (modifica la matriz), 3) Mostrar el mayor de cada fila, 4) Salir.

| Entrada | Salida esperada |
|---|---|
| `1 2 3 4 5 6 7 8 9` (matriz) y luego `2 2` (multiplicar por 2), `3`, `1`, `4` | `Mayor de la fila 1: 6`, `Mayor de la fila 2: 12`, `Mayor de la fila 3: 18` y después la matriz duplicada en forma de tabla |

> 💡 **Hints:**
> - La matriz se lee **una sola vez**, antes del menú.
> - Opción 2: `m[i][j] *= k;` dentro de los dos for. Como cambia la matriz, las opciones que elijas después ya ven los valores nuevos.
> - Opción 3: dentro del for de filas, inicia `mayor = m[i][0]` y recorre las columnas desde `j = 1`.

---

## 8. Lista final de verificación

Antes de dar por terminada cada respuesta del examen, revisa:

- [ ] ¿Escribí `#include <iostream>`, `using namespace std;`, `int main() {` y `return 0; }`?
- [ ] Si usé `sqrt` o `pow`, ¿incluí `<cmath>`?
- [ ] ¿Declaré **todas** las variables con el tipo correcto (`double` si hay decimales)?
- [ ] ¿Los contadores y acumuladores de suma inician en 0, y los de producto en 1?
- [ ] ¿Usé **la estructura que pide el enunciado** (while, do..while, for, if..else)?
- [ ] ¿Cada `if`, `while` y `for` tiene sus llaves `{ }` bien cerradas?
- [ ] ¿El `do..while` termina con `} while (condicion);`?
- [ ] ¿Comparé con `==` y no con `=`?
- [ ] ¿Las condiciones "hasta que" quedaron invertidas correctamente?
- [ ] ¿Los índices de los arreglos van de 0 a tamaño − 1 (`i < N`)?
- [ ] ¿Muestro **todo** lo que pide el enunciado, con mensajes claros?
- [ ] ¿Hice una prueba de escritorio rápida con un dato sencillo?

**Estrategia de tiempo:** lee el enunciado completo, subraya mentalmente las entradas, las salidas y la estructura que se pide, y escribe primero el esqueleto. Si te atoras, deja el programa con la estructura correcta y la lógica que sí tengas clara: un programa incompleto pero bien planteado vale más que uno en blanco.

---

## 9. Recursos para practicar más

**Compilador en línea (no necesitas instalar nada):**

- **OnlineGDB:** compila, ejecuta y depura C++ desde el navegador. https://www.onlinegdb.com/
- **Compilador en línea de Code360:** escribe, compila y ejecuta C++ directamente en el navegador. https://www.naukri.com/code360/online-compiler/online-cpp-compiler

**Lecturas y ejemplos en español:**

- **Google for Education, "Cómo comenzar" con C++:** introducción a la lógica de programación y a la descomposición de problemas. https://developers.google.com/edu/c++/getting-started?hl=es-419
- **IONOS, "Ciclos for en C++":** explica las tres partes del for con ejemplos. https://www.ionos.com/es-us/digitalguide/paginas-web/desarrollo-web/c-for-loop/
- **Guru99, "Bucle do...while en C++":** sintaxis, explicación línea por línea y do..while anidados. https://www.guru99.com/es/cpp-do-while-loop.html
- **Platzi, "Ciclos while y do while en C++":** lección con ejemplos prácticos. https://platzi.com/cursos/c-plus-plus/ciclos-while-y-do-while/
- **LabEx, "Control de flujo en C++":** laboratorio práctico de if-else, while, do-while y for (también incluye switch, que no viene en el examen). https://labex.io/es/tutorials/cpp-c-flow-control-178536

**En inglés (muy buenos y con ejercicios interactivos):**

- **W3Schools, ciclo while:** https://www.w3schools.com/cpp/cpp_while_loop.asp
- **W3Schools, ciclo do/while:** https://www.w3schools.com/cpp/cpp_do_while_loop.asp
- **W3Schools, arreglos y ciclos:** https://www.w3schools.com/cpp/cpp_arrays_loop.asp
- **W3Schools, ejercicios de while para resolver en línea:** https://www.w3schools.com/cpp/exercise.asp?x=xrcise_while_loop1
- **Programiz, while y do...while:** con diagramas de flujo de cada ciclo. https://programiz.com/cpp-programming/do-while-loop
- **LearnCpp, "Arrays and loops":** explica el error de "salirse por uno" (off-by-one) al recorrer arreglos. https://www.learncpp.com/cpp-tutorial/arrays-and-loops/

**Libro de consulta:** Gary J. Bronson, *C++ para ingeniería y ciencias*, 2.ª edición. Consulta el capítulo 5 (instrucciones de repetición: while, for, do..while, ciclos anidados y errores comunes) y el capítulo 11 (arreglos unidimensionales y bidimensionales).

---

*¡Mucho éxito en tu examen! Recuerda: entiende el problema, planea con los 4 pasos y verifica con una prueba de escritorio.*
