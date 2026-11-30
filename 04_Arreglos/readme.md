# Arreglos (Arrays) en C++

* Un arreglo es una colección de elementos **del mismo tipo de dato** (int, float, char, string, etc.) guardados uno junto a otro en memoria bajo un **mismo nombre**.
* Cada elemento se identifica por un **índice** (su posición), que siempre **inicia en cero**.
* Su tamaño es **fijo**: se define al declararlo y no puede cambiar mientras se ejecuta el programa.
* Se usan cuando necesitamos guardar muchos valores relacionados, por ejemplo, las calificaciones de un grupo, las temperaturas de una semana o los asientos de un cine.

---

# Parte 1. Arreglos de una dimensión (vectores)

## Definición

* Un arreglo de una dimensión es como una **fila de casilleros** numerados, donde cada casillero guarda un valor.
* Para llegar a un casillero solo necesitamos **un índice**.

```
Índice:     [0]   [1]   [2]   [3]   [4]
Valor:     | 8  |  10 |  7  |  9  |  6  |
```

## Declaración

Sintaxis:

```cpp
tipo_de_dato nombre[tamaño];
```

Ejemplos:

```cpp
int calificaciones[5];      // 5 enteros, índices del 0 al 4
float temperaturas[7];      // 7 decimales, uno por día de la semana
char letras[10];            // 10 caracteres
string nombres[30];         // 30 nombres (requiere #include <string>)
```

NOTA: Si el arreglo tiene tamaño **N**, sus índices van de **0 a N-1**. Un arreglo de 5 elementos **no** tiene posición [5].

## Inicialización

Se pueden asignar valores al momento de declarar el arreglo:

```cpp
int calificaciones[5] = {8, 10, 7, 9, 6};   // Todos los valores
int edades[] = {18, 19, 20};                // El tamaño (3) lo calcula C++
int contadores[10] = {0};                   // Todos los elementos en cero
int datos[5] = {1, 2};                      // {1, 2, 0, 0, 0} el resto queda en cero
```

## Acceso a los elementos

Se usa el nombre del arreglo y el índice entre corchetes `[ ]`.

```cpp
cout << calificaciones[0];   // Imprime 8 (el primer elemento)
calificaciones[2] = 10;      // Cambia el 7 por un 10
cin >> calificaciones[4];    // Lee un valor del teclado y lo guarda en la posición 4
```

## Recorrer un arreglo con un ciclo "for"

El ciclo `for` es el mejor aliado de los arreglos: el **contador** del ciclo se usa como **índice**.

```cpp
for (int i = 0; i < 5; i++) {
    cout << calificaciones[i] << " ";
}
```

---

## Ejemplo:

Promedio de calificaciones:

Ejercicio uno. Se le pide crear un programa que solicite las 5 calificaciones de un alumno, las guarde en un arreglo, las imprima y calcule su promedio.

Requerimientos:
* Un arreglo de 5 elementos para guardar las calificaciones.
* Un ciclo `for` para leer cada calificación con la instrucción `cin`.
* Un ciclo `for` para imprimir las calificaciones y sumarlas.
* Calcular el promedio dividiendo la suma entre el número de calificaciones.

¿Qué necesito?
* Una constante que indique el tamaño del arreglo; la llamaremos `TAM`.
* Un arreglo de tipo `float` llamado `calificaciones`.
* Una variable `suma` que inicie en cero para ir acumulando.
* Una variable `promedio` para guardar el resultado.

```cpp
#include <iostream>
using namespace std;

int main() {
    const int TAM = 5;
    float calificaciones[TAM];
    float suma = 0;
    float promedio;

    // Lectura de datos
    for (int i = 0; i < TAM; i++) {
        cout << "Ingresa la calificacion " << i + 1 << ": ";
        cin >> calificaciones[i];
    }

    // Impresión y suma
    cout << "\nCalificaciones: ";
    for (int i = 0; i < TAM; i++) {
        cout << calificaciones[i] << ", ";
        suma = suma + calificaciones[i];
    }

    promedio = suma / TAM;
    cout << "\nPromedio: " << promedio << endl;

    return 0;
}
```

¿Qué está pasando? paso a paso.
* Se declara la constante `TAM` con valor 5. Usar una constante permite cambiar el tamaño del arreglo en un solo lugar.
* Se declara el arreglo `calificaciones[TAM]`, que reserva 5 casilleros, con índices del 0 al 4.
* El primer `for` inicia `i` en cero y valida si `i < TAM`. La primera vez es verdadero (true), ya que 0 es menor que 5.
* Se ejecutan las instrucciones entre llaves: se pide la calificación y se guarda en `calificaciones[0]`. Se imprime `i + 1` para que el usuario vea "calificación 1" y no "calificación 0".
* Se incrementa `i++` y el proceso se repite para las posiciones 1, 2, 3 y 4. Cuando `i` vale 5, la condición es falsa (false) y el ciclo termina.
* El segundo `for` recorre de nuevo el arreglo, imprime cada valor y lo acumula en `suma`:
	suma = suma + calificaciones[i].
* Todas las instrucciones fuera de los ciclos se ejecutan una sola vez, en este caso el cálculo e impresión del promedio.

---

# Parte 2. Arreglos de dos dimensiones (matrices)

## Definición

* Un arreglo de dos dimensiones es como una **tabla** o una **hoja de cálculo**: tiene **filas** y **columnas**.
* Para llegar a un elemento necesitamos **dos índices**: primero la **fila** y después la **columna**.

```
              Col [0]  Col [1]  Col [2]
Fila [0]    |   1    |   2    |   3    |
Fila [1]    |   4    |   5    |   6    |
```

El elemento `matriz[1][2]` es el **6** (fila 1, columna 2).

## Declaración

Sintaxis:

```cpp
tipo_de_dato nombre[filas][columnas];
```

Ejemplos:

```cpp
int matriz[2][3];             // 2 filas y 3 columnas = 6 elementos
float ventas[4][12];          // 4 sucursales x 12 meses
char tablero[3][3];           // Tablero del juego del gato
```

NOTA: El número total de elementos es **filas × columnas**.

## Inicialización

```cpp
int matriz[2][3] = {
    {1, 2, 3},     // Fila 0
    {4, 5, 6}      // Fila 1
};

int ceros[3][3] = {0};        // Todos los elementos en cero
```

## Acceso a los elementos

```cpp
cout << matriz[0][0];   // Imprime 1 (fila 0, columna 0)
matriz[1][1] = 50;      // Cambia el 5 por un 50
cin >> matriz[0][2];    // Lee un valor y lo guarda en fila 0, columna 2
```

## Recorrer una matriz con ciclos "for" anidados

Se usa un `for` **dentro de otro**: el de afuera recorre las **filas** y el de adentro recorre las **columnas**.

```cpp
for (int i = 0; i < 2; i++) {          // Filas
    for (int j = 0; j < 3; j++) {      // Columnas
        cout << matriz[i][j] << "\t";
    }
    cout << endl;                      // Salto de línea al terminar cada fila
}
```

---

## Ejemplo:

Tabla de multiplicar:

Ejercicio dos. Se le pide crear una matriz de 10 x 10 que guarde las tablas de multiplicar del 1 al 10 y después imprimirla en forma de tabla.

Requerimientos:
* Una matriz de 10 filas por 10 columnas.
* Dos ciclos `for` anidados para llenar la matriz.
* Dos ciclos `for` anidados para imprimir la matriz.
* Cada elemento debe guardar el resultado de (fila + 1) × (columna + 1).

¿Qué necesito?
* Una constante `N` con valor 10 para indicar filas y columnas.
* Una matriz de enteros llamada `tabla`.
* Dos contadores: `i` para las filas y `j` para las columnas.

```cpp
#include <iostream>
using namespace std;

int main() {
    const int N = 10;
    int tabla[N][N];

    // Llenado de la matriz
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            tabla[i][j] = (i + 1) * (j + 1);
        }
    }

    // Impresión de la matriz
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            cout << tabla[i][j] << "\t";
        }
        cout << endl;
    }

    return 0;
}
```

¿Qué está pasando? paso a paso.
* Se declara la matriz `tabla[N][N]`, que reserva 10 × 10 = 100 casilleros.
* El `for` externo inicia `i` en cero (fila 0) y valida que `i < N`. Es verdadero (true).
* Entra al `for` interno, que inicia `j` en cero (columna 0). Guarda en `tabla[0][0]` el valor (0 + 1) × (0 + 1) = 1.
* El `for` interno incrementa `j++` y llena `tabla[0][1]` = 2, `tabla[0][2]` = 3 ... hasta `tabla[0][9]` = 10. Cuando `j` vale 10 el ciclo interno termina.
* Regresa al `for` externo, incrementa `i++` (fila 1) y el ciclo interno **vuelve a iniciar desde cero**, llenando la tabla del 2: 2, 4, 6 ... 20.
* Esto se repite hasta la fila 9. En total, la instrucción de adentro se ejecuta 10 × 10 = 100 veces.
* Al imprimir, `"\t"` agrega un tabulador entre columnas y `endl` hace el salto de línea al terminar cada fila, para que se vea como tabla.

---

# Errores comunes

* **Salirse del arreglo:** usar `arreglo[5]` en un arreglo de tamaño 5. C++ no avisa y el programa puede dar resultados extraños o cerrarse.
* **Usar `<=` en lugar de `<`:** `for (int i = 0; i <= 5; i++)` recorre 6 posiciones, una de más.
* **Olvidar inicializar acumuladores:** `suma` debe iniciar en cero antes del ciclo.
* **Confundir filas y columnas:** en `matriz[i][j]`, la `i` siempre es la fila y la `j` la columna.
* **Tamaño con variable no constante:** declarar `int arreglo[n];` con `n` leída del teclado no es C++ estándar. Usa una constante con un tamaño máximo.

---

# Ejercicios:

## Arreglos de una dimensión

1. Generar el código necesario en C++ para declarar un arreglo de 10 enteros, llenarlo con los números del 1 al 10 usando un `for` e imprimirlo. Tip: el valor de cada posición es `i + 1`.
2. Generar el código necesario en C++ que solicite 10 números al usuario, los guarde en un arreglo y los imprima en orden inverso (del último al primero). Tip: en el `for` de impresión inicia el contador en 9 y usa `--`.
3. Generar el código necesario en C++ que solicite 8 números enteros, los guarde en un arreglo y muestre cuál es el **mayor** y cuál es el **menor**. Tip: guarda el primer elemento en las variables `mayor` y `menor`, y compara con un `if` contra cada elemento del arreglo.
4. Generar el código necesario en C++ que guarde las temperaturas de los 7 días de la semana y muestre el promedio y cuántos días estuvieron **por encima** del promedio. Tip: necesitas dos ciclos; en el primero calculas el promedio y en el segundo cuentas con un `if`.
5. Generar el código necesario en C++ que solicite 10 números, los guarde en un arreglo y cuente cuántos son pares y cuántos son impares. Tip: usa la operación residuo `%`, como en los ejercicios de ciclos.

## Arreglos de dos dimensiones

6. Generar el código necesario en C++ para declarar una matriz de 3 × 3, pedir sus valores al usuario e imprimirla en forma de tabla. Tip: usa dos `for` anidados, uno para leer y otro para imprimir; recuerda el `endl` al terminar cada fila.
7. Generar el código necesario en C++ que llene una matriz de 4 × 4 con valores del usuario y calcule la **suma de cada fila**. Tip: declara una variable `sumaFila` que se reinicie en cero **antes** del `for` interno.
8. Generar el código necesario en C++ que imprima la **diagonal principal** de una matriz de 4 × 4. Tip: los elementos de la diagonal son aquellos donde la fila y la columna son iguales (`i == j`).
9. Generar el código necesario en C++ que guarde las calificaciones de 5 alumnos en 3 materias (matriz de 5 × 3) y muestre el promedio de cada alumno. Tip: las filas son los alumnos y las columnas las materias; el promedio de cada fila es su suma entre 3.
10. Generar el código necesario en C++ que sume dos matrices de 3 × 3 y guarde el resultado en una tercera matriz. Tip: `resultado[i][j] = a[i][j] + b[i][j];` dentro de dos `for` anidados.

## Reto

11. Generar el código necesario en C++ para el juego del **gato** en un tablero `char tablero[3][3]`: inicializa todas las casillas con `'-'`, pide al jugador fila y columna, coloca una `'X'` y vuelve a imprimir el tablero. Tip: valida con un `if` que la fila y la columna estén entre 0 y 2 y que la casilla esté libre antes de colocar la `'X'`.
