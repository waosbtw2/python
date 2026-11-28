# <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="32" height="32" align="absmiddle" alt="Python" /> PYTHON — COMPLETE PROGRAMMING GUIDE

### From Zero to Advanced | Manual de programación en español

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050014,50:306998,100:FFD43B&height=200&section=header&text=PYTHON%20GUIDE&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=THE%20COMPLETE%20PROGRAMMING%20MANUAL&descSize=15&descAlignY=60" width="100%">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=3000&pause=1000&color=FFD43B&center=true&vCenter=true&width=650&lines=Understand+Python+from+the+inside;Learn+how+memory+and+variables+work;Functions+%7C+Classes+%7C+Algorithms;From+Beginner+to+Advanced"/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=FFD43B)
![Level](https://img.shields.io/badge/LEVEL-BEGINNER_TO_ADVANCED-00e5ff?style=for-the-badge)
![Language](https://img.shields.io/badge/LANGUAGE-ESPAÑOL-ff00ff?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-EDUCATIONAL-00ff99?style=for-the-badge)

</div>

---

# <img src="https://api.iconify.design/lucide/book-open.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Índice" /> ÍNDICE GENERAL

 1. [Introducción a Python](#1--introducción-a-python)

 2. [Lenguajes de alto, medio y bajo nivel](#2--lenguajes-de-alto-medio-y-bajo-nivel)

 3. [Cómo funciona Python internamente](#3--cómo-funciona-python-internamente)

 4. [Instalación y ejecución](#4--instalación-y-ejecución)

 5. [Sintaxis e indentación](#5--sintaxis-e-indentación)

 6. [Variables y asignación](#6--variables-y-asignación)

 7. [Memoria, objetos y referencias](#7--memoria-objetos-y-referencias)

 8. [Tipos de datos](#8--tipos-de-datos)

 9. [Conversión y comprobación de tipos](#9--conversión-y-comprobación-de-tipos)

10. [Operadores](#10--operadores)

11. [Entrada y salida](#11--entrada-y-salida)

12. [Condicionales](#12--condicionales)

13. [Bucles](#13--bucles)

14. [Funciones y `def`](#14--funciones-y-def)

15. [Parámetros y argumentos](#15--parámetros-y-argumentos)

16. [Ámbitos y variables locales/globales](#16--ámbitos-y-variables-localesglobales)

17. [Recursividad](#17--recursividad)

18. [Estructuras de datos](#18--estructuras-de-datos)

19. [Cadenas de texto](#19--cadenas-de-texto)

20. [Manejo de errores y excepciones](#20--manejo-de-errores-y-excepciones)

21. [Archivos y directorios](#21--archivos-y-directorios)

22. [Módulos y paquetes](#22--módulos-y-paquetes)

23. [Programación orientada a objetos](#23--programación-orientada-a-objetos)

24. [Herencia y polimorfismo](#24--herencia-y-polimorfismo)

25. [Métodos especiales](#25--métodos-especiales)

26. [Iteradores y generadores](#26--iteradores-y-generadores)

27. [Decoradores](#27--decoradores)

28. [Comprensiones](#28--comprensiones)

29. [Programación funcional](#29--programación-funcional)

30. [Expresiones regulares](#30--expresiones-regulares)

31. [Memoria y gestión de recursos](#31--memoria-y-gestión-de-recursos)

32. [Concurrencia y paralelismo](#32--concurrencia-y-paralelismo)

33. [Programación asíncrona](#33--programación-asíncrona)

34. [Bases de datos](#34--bases-de-datos)

35. [Desarrollo web y APIs](#35--desarrollo-web-y-apis)

36. [Pruebas y depuración](#36--pruebas-y-depuración)

37. [Seguridad en Python](#37--seguridad-en-python)

38. [Rendimiento y optimización](#38--rendimiento-y-optimización)

39. [Buenas prácticas y PEP 8](#39--buenas-prácticas-y-pep-8)

40. [Ejercicios y proyectos](#40--ejercicios-y-proyectos)

---

# 1. <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="28" height="28" align="absmiddle" alt="Python" /> INTRODUCCIÓN A PYTHON

Python es un lenguaje de programación multipropósito creado por Guido van Rossum (primera versión pública en 1991). Su filosofía (resumida en el *Zen of Python*, accesible ejecutando `import this`) prioriza la legibilidad del código, la claridad explícita y la productividad del desarrollador frente a la escritura verbosa o la gestión manual de detalles de bajo nivel.

### Características clave en detalle

* **Alto nivel:** Oculta registros de CPU, direcciones de memoria crudas y llamadas directas al sistema operativo detrás de abstracciones expresivas como listas, diccionarios, cadenas Unicode y clases.

* **Tipado dinámico:** El tipo de dato se asocia al objeto en tiempo de ejecución, no a una declaración previa del nombre de la variable. Un mismo nombre puede referenciar objetos de distintos tipos a lo largo del programa.

* **Tipado fuerte:** Aunque los tipos son dinámicos, Python no realiza conversiones implícitas peligrosas entre tipos incompatibles. Sumar un `int` y un `str` lanza un `TypeError` en lugar de intentar adivinar si querías concatenar texto o hacer una operación aritmética.

* **Multiparadigma:** Permite programar de manera imperativa/estructurada, orientada a objetos (POO) y funcional (funciones de orden superior, expresiones lambda, generadores y comprensiones).

* **Interpretado mediante bytecode:** El código fuente se compila automáticamente a una representación intermedia (*bytecode*) y se ejecuta sobre una máquina virtual (como **CPython**), sin necesidad de compilar manualmente un binario nativo por plataforma.

* **Multiplataforma y de código abierto:** Funciona en Linux, macOS, Windows, BSD y sistemas embebidos, respaldado por una enorme biblioteca estándar (*"batteries included"*) y el repositorio **PyPI**.

```python
# Tipado dinámico vs. tipado fuerte
dato = 42          # 'dato' apunta a un objeto int
dato = "cuarenta"  # ahora apunta a un objeto str (válido por tipado dinámico)

# print(dato + 2)  # TypeError: tipado fuerte impide sumar str + int sin conversión explícita
print(int("42") + 2)  # 44 (conversión explícita)
```

### Áreas de aplicación

| Área | Uso habitual | Herramientas / ecosistema común |
| ----- | ----- | ----- |
| Automatización y scripting | Tareas repetitivas, gestión de archivos, automatización en Linux/Windows | `os`, `sys`, `pathlib`, `subprocess`, `shutil` |
| Ciencia de datos e IA | Análisis numérico, limpieza de datos, aprendizaje automático | `NumPy`, `Pandas`, `scikit-learn`, `PyTorch` |
| Desarrollo web y APIs | Backends, microservicios, REST/GraphQL | `FastAPI`, `Flask`, `Django` |
| Redes y sistemas | Sockets, escaneo, administración, scripts de infraestructura | `socket`, `asyncio`, `paramiko` |
| Ciberseguridad | Análisis de tráfico, pruebas de penetración, parsing de logs | `scapy`, `cryptography`, `requests` |
| Videojuegos y prototipos | Herramientas internas, lógica de juego, prototipado rápido | `Pygame`, scripts de automatización |

---

# 2. <img src="https://api.iconify.design/lucide/cpu.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="CPU" /> LENGUAJES DE ALTO, MEDIO Y BAJO NIVEL

El "nivel" de un lenguaje mide el grado de abstracción respecto al hardware físico (CPU, registros, direcciones de memoria y llamadas al kernel). No mide qué lenguaje es "mejor", sino cuánto control manual exige frente a cuánta comodidad ofrece.

* **Alto nivel (Python, Java, C#, JavaScript):** Expresan la lógica del problema con estructuras cercanas al razonamiento humano y automatizan gran parte del ciclo de vida de la memoria.

* **Nivel medio (C, C++):** Mantienen construcciones estructuradas y orientadas a objetos, pero exponen punteros, tamaños exactos de tipos, aritmética de memoria y control directo sobre cuándo se reserva y libera memoria.

* **Bajo nivel (Ensamblador / Assembly):** Corresponden casi uno a uno con las instrucciones máquina de una arquitectura específica (como `x86-64` o `ARM64`) y sus registros internos.

```c
// Ejemplo en C (Nivel medio): control explícito de tipos y memoria
#include <stdio.h>

int main(void) {
    int numero = 10;
    int *puntero = &numero; // Dirección de memoria explícita
    printf("Valor: %d | Dirección: %p\n", *puntero, (void*)puntero);
    return 0;
}
```

```asm
; Ejemplo conceptual en Assembly x86-64 (Bajo nivel)
mov rax, 10     ; Carga el valor 10 directamente en el registro RAX
add rax, 20     ; Suma 20 al contenido del registro RAX
```

| Criterio | Alto nivel (Python) | Nivel medio (C / C++) | Bajo nivel (Assembly) |
| ----- | ----- | ----- | ----- |
| Abstracción del hardware | Alta | Media | Muy baja (directa) |
| Gestión de memoria | Automática (conteo de referencias + GC) | Manual (`malloc`/`free`) o RAII | Explícita en registros y direcciones |
| Portabilidad | Alta entre sistemas con intérprete | Alta recompilando por arquitectura | Nula entre arquitecturas distintas |
| Velocidad de desarrollo | Muy rápida | Media | Lenta |
| Rendimiento bruto en CPU | Menor en bucles puros de Python | Muy alto | Máximo posible si está bien optimizado |

> **Nota técnica:** En sistemas reales de alto rendimiento (como bibliotecas de inteligencia artificial o cálculo científico), Python actúa como capa de orquestación de alto nivel mientras que el núcleo computacional está escrito en C, C++ o Rust.

---

# 3. <img src="https://api.iconify.design/lucide/settings.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Internals" /> CÓMO FUNCIONA PYTHON INTERNAMENTE

Cuando ejecutas `python3 script.py` en **CPython** (la implementación oficial de referencia), el código atraviesa varias fases internas antes de producir un resultado:

```text
       main.py (Código fuente)
                 |
                 v
     Análisis léxico (Tokenizer)
                 |
                 v
    Análisis sintáctico (Parser)
                 |
                 v
   Árbol de Sintaxis Abstracta (AST)
                 |
                 v
     Compilador interno a Bytecode
                 |
                 v
     Bytecode (.pyc en __pycache__)
                 |
                 v
  Python Virtual Machine (PVM - CPython)
                 |
                 v
       Ejecución e interacción OS
```

1. **Análisis léxico (*Lexer / Tokenizer*):** Divide el texto fuente en unidades mínimas llamadas *tokens* (palabras clave, identificadores, literales, operadores y tokens especiales `INDENT` / `DEDENT`).

2. **Análisis sintáctico (*Parser*):** Verifica que los tokens cumplan las reglas gramaticales del lenguaje y construye el **AST** (*Abstract Syntax Tree*), una representación jerárquica de la estructura lógica del programa.

3. **Compilación a bytecode:** Transforma el AST en instrucciones de **bytecode** (objetos de código independientes de la arquitectura de CPU), que suelen guardarse en `__pycache__/*.pyc` para acelerar importaciones futuras.

4. **Ejecución en la PVM (*Python Virtual Machine*):** Un bucle escrito en C dentro de CPython lee instrucción por instrucción el bytecode y ejecuta las operaciones correspondientes sobre objetos en memoria.

```python
import ast
import dis

def calcular(x):
    return (x * 2) + 1

# Inspeccionar el árbol AST
arbol = ast.parse("resultado = (x * 2) + 1")
print("--- AST ---")
print(ast.dump(arbol, indent=2))

# Inspeccionar el bytecode generado para la función
print("\n--- BYTECODE ---")
dis.dis(calcular)
```

### Principales implementaciones de Python

* **CPython:** Implementación oficial de referencia escrita en C. Es la más compatible con el ecosistema completo.

* **PyPy:** Implementación alternativa con compilador **JIT** (*Just-In-Time*), capaz de acelerar notablemente código Python puro con bucles intensivos.

* **MicroPython:** Versión optimizada para microcontroladores y sistemas embebidos con pocos kilobytes de RAM.

* **Jython / IronPython:** Implementaciones diseñadas para ejecutarse sobre la Máquina Virtual de Java (JVM) o .NET.

---

# 4. <img src="https://api.iconify.design/lucide/terminal.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Terminal" /> INSTALACIÓN Y EJECUCIÓN

En sistemas Linux, macOS y Windows conviene verificar qué ejecutable responde a `python3` y utilizar **entornos virtuales (`venv`)** para aislar las dependencias de cada proyecto y evitar conflictos con los paquetes del sistema operativo.

### Instalación según sistema

```bash
# Linux Gentoo
sudo emerge --ask dev-lang/python

# Debian / Ubuntu
sudo apt update && sudo apt install python3 python3-pip python3-venv

# Arch Linux
sudo pacman -S python python-pip
```

### Ejecución y entornos virtuales

```bash
# Verificar la versión instalada
python3 --version

# Abrir el intérprete interactivo (REPL)
python3

# Ejecutar un archivo de script
python3 main.py

# Ejecutar una instrucción rápida directamente desde terminal
python3 -c 'print("Hola desde la terminal")'

# Crear y activar un entorno virtual aislado en el proyecto
python3 -m venv .venv
source .venv/bin/activate   # En Linux / macOS
# .venv\Scripts\activate    # En Windows (CMD/PowerShell)
```

---

# 5. <img src="https://api.iconify.design/lucide/indent-increase.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Sintaxis" /> SINTAXIS E INDENTACIÓN

A diferencia de lenguajes como C, Java o JavaScript que utilizan llaves `{}` para delimitar bloques de código, Python utiliza **la indentación** (sangría) después de una sentencia terminada en dos puntos `:`. Esto obliga a que la estructura visual del código coincida exactamente con su estructura lógica.

```python
puntuacion = 85

if puntuacion >= 90:
    print("Calificación: A")
elif puntuacion >= 70:
    print("Calificación: B")
    print("Estado: Aprobado")
else:
    print("Calificación: C")

print("Esta línea está fuera del bloque condicional")
```

### Reglas fundamentales de indentación

* La guía oficial **PEP 8** establece **4 espacios** por cada nivel de indentación.

* **Nunca mezcles tabuladores (`\t`) y espacios** en el mismo archivo; en Python 3 esto lanza un `TabError` o `IndentationError`.

* Si necesitas dejar un bloque sintácticamente válido pero vacío temporalmente, utiliza la sentencia nula `pass` (o tres puntos `...`).

```python
def funcion_pendiente():
    pass  # Evita IndentationError mientras se implementa la lógica
```

---

# 6. <img src="https://api.iconify.design/lucide/tag.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Variables" /> VARIABLES Y ASIGNACIÓN

En Python, una variable **no es una caja de memoria** donde se copia un valor; es una **etiqueta (referencia)** que apunta a un objeto almacenado en memoria. El operador `=` enlaza un nombre con un objeto.

```python
# Asignación y reasignación de referencias
x = 10
y = x       # 'y' apunta al mismo objeto entero 10 que 'x'
x = 25      # 'x' ahora apunta a un nuevo objeto 25; 'y' sigue apuntando a 10
print(x, y)  # 25 10

# Asignación múltiple (desempaquetado de tuplas)
nombre, edad, activo = "Marco", 20, True

# Intercambio de valores sin variable auxiliar
a, b = 10, 20
a, b = b, a
print(a, b)  # 20 10

# Constantes por convención (el lenguaje no impide modificarlas)
PI = 3.141592653589793
MAX_INTENTOS = 5
```

### Reglas para nombrar identificadores

1. Pueden contener letras (Unicode), dígitos y guiones bajos (`_`), pero **nunca pueden comenzar con un dígito** (`1numero` es inválido).

2. No pueden contener espacios ni caracteres especiales (`@`, `$`, `-`, etc.).

3. Distinguen entre mayúsculas y minúsculas (`usuario` y `Usuario` son variables distintas).

4. No pueden coincidir con palabras reservadas del lenguaje (`if`, `else`, `for`, `while`, `def`, `class`, `return`, `import`, `True`, `False`, `None`, etc.).

---

# 7. <img src="https://api.iconify.design/lucide/memory-stick.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="Memoria" /> MEMORIA, OBJETOS Y REFERENCIAS

Todo dato en Python es un **objeto** que posee tres atributos esenciales:

1. **Identidad (`id(obj)`):** Identificador único del objeto durante toda su vida útil (en CPython corresponde a su dirección en memoria).

2. **Tipo (`type(obj)`):** Define qué operaciones admite y cómo se comporta.

3. **Valor:** Los datos que contiene el objeto.

### Mutabilidad e inmutabilidad

* **Objetos inmutables** (`int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`): Una vez creados, su contenido interno no puede alterarse. Operaciones como `texto += " mundo"` crean un objeto `str` nuevo.

* **Objetos mutables** (`list`, `dict`, `set`, `bytearray`, instancias de clases personalizadas): Pueden modificarse *in-place* sin cambiar su `id()`. Si dos variables referencian el mismo objeto mutable, los cambios realizados a través de una serán visibles desde la otra.

```text
Referencia compartida (b = a):
   a ──┐
       ├──> [1, 2, 3]
   b ──┘

Copia superficial (b = a.copy()):
   a ──> [1, 2, 3]
   b ──> [1, 2, 3]  (nuevo objeto lista)
```

### Copia superficial (`copy`) frente a copia profunda (`deepcopy`)

Cuando una lista contiene otras listas u objetos mutables anidados, `.copy()` solo duplica el contenedor exterior, pero los elementos internos siguen compartiendo referencia. Para independizar toda la jerarquía se utiliza `copy.deepcopy()`.

```python
import copy

original = [[1, 2], [3, 4]]
superficial = original.copy()
profunda = copy.deepcopy(original)

original[0].append(99)

print("Original:", original)        # [[1, 2, 99], [3, 4]]
print("Superficial:", superficial)  # [[1, 2, 99], [3, 4]] -> afectada
print("Profunda:", profunda)        # [[1, 2], [3, 4]]     -> intacta
```

---

# 8. <img src="https://api.iconify.design/lucide/shapes.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Tipos de datos" /> TIPOS DE DATOS

Python incluye tipos integrados ricos para representar números, texto, valores lógicos, ausencia de valor y datos binarios.

| Tipo | Categoría | Ejemplo | Características técnicas |
| ----- | ----- | ----- | ----- |
| `int` | Entero | `42`, `-15`, `1_000_000` | Precisión arbitraria (crece dinámicamente según la RAM disponible) |
| `float` | Flotante | `3.14`, `-0.001`, `1e-5` | Estándar binario IEEE 754 de 64 bits (doble precisión) |
| `complex` | Complejo | `3 + 4j` | Parte real (`.real`) e imaginaria (`.imag`) representadas como `float` |
| `bool` | Booleano | `True`, `False` | Subclase de `int` (`True == 1` y `False == 0`) |
| `NoneType` | Nulo / vacío | `None` | Singleton único que representa ausencia de valor |
| `str` | Texto | `"Python"`, `'Hola'` | Secuencia inmutable de puntos de código Unicode |
| `bytes` | Binario inmutable | `b"datos"` | Secuencia inmutable de enteros entre `0` y `255` |
| `bytearray` | Binario mutable | `bytearray(b"datos")` | Secuencia mutable de bytes ideal para buffers de E/S |

### Precisión decimal con `Decimal`

Los números `float` binarios no pueden representar exactamente ciertas fracciones decimales como `0.1` o `0.2`. Para cálculos financieros o contables exactos usa el módulo estándar `decimal`:

```python
from decimal import Decimal

print(0.1 + 0.2)                        # 0.30000000000000004
print(Decimal("0.1") + Decimal("0.2"))  # 0.3
```

---

# 9. <img src="https://api.iconify.design/lucide/refresh-cw.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Conversión" /> CONVERSIÓN Y COMPROBACIÓN DE TIPOS

Al recibir datos desde la entrada estándar, archivos o redes, es habitual validar y transformar sus tipos antes de operar con ellos.

### Comprobación: `type()` vs. `isinstance()`

* `type(obj)` devuelve la clase exacta del objeto.

* `isinstance(obj, Clase)` devuelve `True` si `obj` es instancia de `Clase` o de cualquiera de sus subclases. **Es la opción recomendada** en código orientado a objetos.

```python
numero = 42
print(type(numero))               # <class 'int'>
print(isinstance(numero, int))    # True
print(isinstance(True, int))      # True (bool hereda de int)
```

### Conversión explícita y valores *Truthiness*

En Python, cualquier objeto puede evaluarse en un contexto booleano (`if x:`). Se consideran **falsy** (evaluados como `False`): `False`, `None`, `0`, `0.0`, `0j`, `""`, `[]`, `()`, `{}` y `set()`. Todo lo demás suele ser **truthy**.

```python
# Conversión segura de entrada
entrada_usuario = "25"

try:
    edad = int(entrada_usuario)
except ValueError:
    print("Error: debes introducir un número entero válido.")
    edad = 0

# Uso idiomático de truthiness para comprobar colecciones o cadenas vacías
nombres = []
if not nombres:
    print("La lista de nombres está vacía.")
```

---

# 10. <img src="https://api.iconify.design/lucide/calculator.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Operadores" /> OPERADORES

Los operadores permiten construir expresiones matemáticas, lógicas, bit a bit y de inspección de objetos.

### 10.1 Operadores aritméticos y de asignación compuesta

| Operador | Descripción | Ejemplo | Resultado |
| ----- | ----- | ----- | ----- |
| `+` | Suma | `10 + 3` | `13` |
| `-` | Resta | `10 - 3` | `7` |
| `*` | Multiplicación | `10 * 3` | `30` |
| `/` | División real (siempre devuelve `float`) | `10 / 2` | `5.0` |
| `//` | División entera (redondeo al suelo / hacia $-\infty$) | `10 // 3` / `-10 // 3` | `3` / `-4` |
| `%` | Módulo (resto de la división entera) | `10 % 3` | `1` |
| `**` | Exponenciación / potencia | `2 ** 8` | `256` |

### 10.2 Operadores de comparación y lógicos

* **Comparación:** `==`, `!=`, `<`, `<=`, `>`, `>=`. Python permite encadenarlos matemáticamente: `18 <= edad <= 65`.

* **Lógicos:** `and`, `or`, `not`. Utilizan **evaluación en cortocircuito** (*short-circuit*): si el primer operando de `and` es falso, no evalúa el segundo; si el primer operando de `or` es verdadero, tampoco evalúa el segundo.

### 10.3 Identidad (`is`) vs. Igualdad (`==`) y Pertenencia (`in`)

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)      # True: tienen los mismos valores
print(a is b)      # False: son dos objetos distintos en memoria
print(a is c)      # True: apuntan exactamente al mismo objeto
print(2 in a)      # True: el elemento 2 pertenece a la lista

# Regla de oro: usa 'is' / 'is not' para comprobar None
resultado = None
if resultado is None:
    print("Sin resultado disponible")
```

### 10.4 Operadores bit a bit (*Bitwise*)

Operan directamente sobre la representación binaria de enteros: `&` (AND), `|` (OR), `^` (XOR), `~` (NOT bit a bit), `<<` (desplazamiento a la izquierda) y `>>` (desplazamiento a la derecha).

---

# 11. <img src="https://api.iconify.design/lucide/keyboard.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Entrada y salida" /> ENTRADA Y SALIDA

La interacción básica por consola se realiza mediante `print()` (salida estándar `sys.stdout`) e `input()` (entrada estándar `sys.stdin`, que siempre devuelve una cadena `str`).

### Formateo avanzado con *f-strings*

Introducidas en Python 3.6, las *f-strings* (`f"..."`) son la forma más rápida y legible de interpolar expresiones y aplicar formato numérico o alineación.

```python
producto = "Teclado mecánico"
precio = 89.956
stock = 7

# Especificadores de formato:
# :<20  -> alineado a la izquierda en 20 caracteres
# :>8.2f -> alineado a la derecha, 8 espacios, 2 decimales
# :03d  -> entero rellenado con ceros hasta 3 dígitos
print(f"{producto:<20} | ${precio:>8.2f} | Unidades: {stock:03d}")

# Depuración rápida con '=' (Python 3.8+)
x = 42
print(f"{x = }, {x * 2 = }")  # x = 42, x * 2 = 84

# Control de separador y final de línea en print()
print("2026", "11", "28", sep="-", end=" [OK]\n")
```

---

# 12. <img src="https://api.iconify.design/lucide/git-branch.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="Condicionales" /> CONDICIONALES

Las estructuras condicionales permiten bifurcar el flujo de ejecución del programa según el resultado booleano de una o varias condiciones.

### `if` / `elif` / `else` y operador ternario

```python
temperatura = 28

if temperatura > 35:
    estado = "Calor extremo"
elif temperatura >= 20:
    estado = "Clima templado"
elif temperatura >= 10:
    estado = "Fresco"
else:
    estado = "Frío"

# Expresión condicional (operador ternario)
mensaje = "Encender aire" if temperatura > 25 else "Mantener apagado"
print(estado, "-", mensaje)
```

### Coincidencia estructural de patrones (`match` / `case`, Python 3.10+)

Más potente que un `switch` tradicional, `match` permite desestructurar secuencias, diccionarios y objetos, además de aplicar guardas condicionales con `if`.

```python
evento = {"tipo": "pago", "monto": 250, "moneda": "MXN"}

match evento:
    case {"tipo": "login", "usuario": user}:
        print(f"Inicio de sesión de {user}")
    case {"tipo": "pago", "monto": m} if m > 1000:
        print(f"Pago de alto valor requiere revisión: {m}")
    case {"tipo": "pago", "monto": m, "moneda": divisa}:
        print(f"Pago procesado: {m} {divisa}")
    case _:
        print("Evento desconocido")
```

---

# 13. <img src="https://api.iconify.design/lucide/repeat.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Bucles" /> BUCLES

Los bucles automatizan tareas repetitivas. Python ofrece `while` (repetición controlada por condición) y `for` (iteración sobre cualquier objeto *iterable*).

### Control de flujo en bucles: `break`, `continue` y `else`

* `break`: interrumpe inmediatamente el bucle más interno.

* `continue`: omite el resto de la iteración actual y salta a la siguiente.

* `else` en bucles: bloque opcional que **solo se ejecuta si el bucle terminó de forma normal**, es decir, sin haber salido mediante un `break`.

```python
# Búsqueda con for...else
numeros = [4, 8, 15, 16, 23, 42]
buscado = 16

for indice, valor in enumerate(numeros):
    if valor == buscado:
        print(f"Encontrado {buscado} en el índice {indice}")
        break
else:
    print(f"{buscado} no se encuentra en la lista")

# Iteración paralela con zip()
nombres = ["Ana", "Carlos", "Elena"]
roles = ["Admin", "Editor", "Lector"]

for nombre, rol in zip(nombres, roles):
    print(f"{nombre}: {rol}")
```

---

# 14. <img src="https://api.iconify.design/lucide/function-square.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Funciones" /> FUNCIONES Y DEF

Las funciones son bloques de código con nombre que encapsulan una tarea específica, promoviendo la reutilización, la modularidad y la facilidad de prueba.

### `print()` frente a `return`

* `print()` muestra texto en la consola como un efecto secundario, pero **no entrega ningún dato** al código que llamó a la función.

* `return` finaliza la ejecución de la función y devuelve un objeto al llamador para que pueda almacenarse, combinarse o procesarse. Si no hay `return` explícito, Python devuelve `None`.

```python
def calcular_area_circulo(radio: float) -> float:
    """Calcula el área de un círculo dado su radio."""
    import math
    if radio < 0:
        raise ValueError("El radio no puede ser negativo")
    return math.pi * (radio ** 2)

area = calcular_area_circulo(5.0)
print(f"Área: {area:.2f}")
```

---

# 15. <img src="https://api.iconify.design/lucide/sliders-horizontal.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Parámetros" /> PARÁMETROS Y ARGUMENTOS

Python ofrece gran flexibilidad al definir y pasar datos a las funciones:

1. **Parámetros posicionales y nombrados (*keyword arguments*):** Puedes pasar argumentos por orden o indicando `nombre=valor`.

2. **Valores por defecto:** Se evalúan **una sola vez en el momento en que se define la función (`def`)**, no en cada llamada. Por ello, **nunca uses objetos mutables (`[]`, `{}`) como valor predeterminado**.

3. **`*args`:** Empaqueta cualquier cantidad extra de argumentos posicionales en una `tuple`.

4. **`**kwargs`:** Empaqueta cualquier cantidad extra de argumentos nombrados en un `dict`.

5. **Parámetros solo posicionales (`/`) y solo nombrados (`*`):** Permiten diseñar APIs estrictas.

```python
# Patrón correcto para evitar valores mutables por defecto
def agregar_registro(evento: str, historial: list[str] | None = None) -> list[str]:
    if historial is None:
        historial = []
    historial.append(evento)
    return historial

# Uso de *args y **kwargs
def construir_perfil(nombre: str, *habilidades: str, **detalles: object) -> dict:
    return {
        "nombre": nombre,
        "habilidades": habilidades,
        "detalles": detalles,
    }

perfil = construir_perfil("Marco", "Python", "Linux", "SQL", ciudad="Durango", activo=True)
print(perfil)
```

---

# 16. <img src="https://api.iconify.design/lucide/globe.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Ámbitos" /> ÁMBITOS Y VARIABLES LOCALES/GLOBALES

El ámbito (*scope*) define la región del programa donde un nombre es visible y accesible. Cuando referencias una variable, Python la busca siguiendo estrictamente la regla **LEGB**:

1. **L — Local:** Nombres definidos dentro de la función actual.

2. **E — Enclosing (Contenedor):** Nombres en el ámbito local de funciones externas que envuelven a una función anidada (*closures*).

3. **G — Global:** Nombres definidos en el nivel superior del módulo (archivo `.py`) actual.

4. **B — Built-in:** Nombres predefinidos del propio lenguaje (`len`, `range`, `print`, `ValueError`, etc.).

```python
impuesto_global = 0.16  # Ámbito Global

def crear_calculador_precio(descuento_base: float):
    # 'descuento_base' vive en el ámbito Enclosing para la función interna
    def precio_final(precio_bruto: float) -> float:
        # 'precio_bruto' y 'subtotal' viven en el ámbito Local
        subtotal = precio_bruto * (1 - descuento_base)
        return subtotal * (1 + impuesto_global)  # Lee 'impuesto_global' de Global

    return precio_final

calcular = crear_calculador_precio(0.10)
print(round(calcular(100.0), 2))  # 104.4
```

* **`global nombre`:** Permite reasignar una variable global desde dentro de una función.

* **`nonlocal nombre`:** Permite reasignar una variable del ámbito *Enclosing* desde una función anidada.

> **Buena práctica:** Evita depender de `global` para compartir estado mutable entre funciones; pasa argumentos y devuelve resultados explícitos para mantener el código predecible.

---

# 17. <img src="https://api.iconify.design/lucide/git-fork.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="Recursividad" /> RECURSIVIDAD

La recursividad es una técnica en la que una función se llama a sí misma para descomponer un problema complejo en subproblemas idénticos de menor tamaño. Toda función recursiva bien diseñada consta de:

* **Caso base:** Condición de parada que devuelve un resultado directo sin realizar más llamadas recursivas.

* **Caso recursivo:** Paso que reduce el tamaño del problema y vuelve a invocar la función acercándose al caso base.

```python
def factorial(n: int) -> int:
    if n < 0:
        raise ValueError("El factorial no está definido para negativos")
    if n <= 1:          # Caso base
        return 1
    return n * factorial(n - 1)  # Caso recursivo

print(factorial(5))  # 120
```

### Limitaciones en Python

Cada llamada recursiva apila un nuevo marco (*stack frame*) en la pila de llamadas. CPython impone un límite por defecto (generalmente `1000` niveles, consultable con `sys.getrecursionlimit()`) para evitar desbordamientos de pila (*stack overflow*) a nivel de C, lanzando `RecursionError`. Además, Python no aplica optimización de recursión de cola (*Tail Call Optimization*), por lo que para secuencias muy profundas suele preferirse un enfoque iterativo.

---

# 18. <img src="https://api.iconify.design/lucide/layers.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Estructuras" /> ESTRUCTURAS DE DATOS

Seleccionar la estructura de datos correcta determina la claridad y la eficiencia algorítmica de tu programa.

### 18.1 Listas (`list`)

Secuencias ordenadas, indexables y mutables. Internamente son arreglos dinámicos de punteros a objetos.

* Acceso por índice (`lista[i]`): $O(1)$.

* Añadir al final (`.append()`): $O(1)$ amortizado.

* Insertar o eliminar al inicio o en medio (`.insert(0, x)`, `.pop(0)`): $O(n)$ porque desplaza los elementos restantes.

```python
numeros = [10, 20, 30, 40, 50]
numeros.append(60)
sublista = numeros[1:4]     # [20, 30, 40] (slicing: inicio incluido, fin excluido)
invertida = numeros[::-1]   # [60, 50, 40, 30, 20, 10]
```

### 18.2 Tuplas (`tuple`)

Secuencias ordenadas e **inmutables**. Ocupan menos memoria que una lista y pueden usarse como claves de diccionario o elementos de un `set` siempre que todos sus elementos internos sean *hashables*.

```python
coordenada = (24.0277, -104.6532)
latitud, longitud = coordenada  # Desempaquetado directo
```

### 18.3 Diccionarios (`dict`)

Tablas hash que almacenan pares `clave: valor` y conservan el orden de inserción (garantizado desde Python 3.7+).

* Búsqueda, inserción y borrado por clave: $O(1)$ promedio.

* Las claves deben ser objetos **hashables** (inmutables como `str`, `int`, `tuple`).

```python
inventario = {"manzanas": 12, "peras": 5}

# Acceso seguro con .get() para evitar KeyError
naranjas = inventario.get("naranjas", 0)

# Conteo idiomático de frecuencias
texto = "abracadabra"
frecuencias: dict[str, int] = {}
for letra in texto:
    frecuencias[letra] = frecuencias.get(letra, 0) + 1
print(frecuencias)
```

### 18.4 Conjuntos (`set`)

Colecciones no ordenadas de elementos únicos y *hashables*, implementadas sobre tablas hash. Son ideales para eliminar duplicados y comprobar pertenencia (`x in conjunto`) en tiempo $O(1)$ promedio.

```python
backend = {"Python", "Go", "SQL", "Docker"}
devops = {"Linux", "Docker", "Kubernetes", "Python"}

print("Ambos equipos:", backend & devops)       # Intersección: {'Python', 'Docker'}
print("Todos:", backend | devops)               # Unión
print("Solo backend:", backend - devops)        # Diferencia: {'Go', 'SQL'}
print("Exclusivos:", backend ^ devops)          # Diferencia simétrica
```

---

# 19. <img src="https://api.iconify.design/lucide/type.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Cadenas" /> CADENAS DE TEXTO

En Python 3, todas las cadenas (`str`) son secuencias inmutables de caracteres **Unicode** (UTF-8 por defecto en archivos fuente).

```python
mensaje = "  Python 3.12 es rápido y expresivo  "

limpio = mensaje.strip()                     # Elimina espacios al inicio y final
palabras = limpio.split()                    # Divide por espacios en una lista
reconstruido = "-".join(palabras)            # Une la lista con '-' (eficiente en O(n))
reemplazado = limpio.replace("rápido", "potente")

print(reconstruido)
print(reemplazado.startswith("Python"))      # True
```

> **Consejo de rendimiento:** Nunca concatenes miles de cadenas dentro de un bucle usando `resultado += fragmento`, ya que crea una cadena nueva en cada iteración ($O(n^2)$). Acumula las piezas en una lista y únelas al final con `"".join(lista)` ($O(n)$).

---

# 20. <img src="https://api.iconify.design/lucide/alert-triangle.svg?color=%23ff5555" width="28" height="28" align="absmiddle" alt="Excepciones" /> MANEJO DE ERRORES Y EXCEPCIONES

Cuando ocurre una condición anómala en tiempo de ejecución, Python interrumpe el flujo normal y lanza una **excepción** (un objeto que hereda de `BaseException`). Manejarlas correctamente evita cierres abruptos y permite recuperarse de fallos externos.

```python
class SaldoInsuficienteError(Exception):
    """Excepción de dominio para operaciones bancarias sin fondos suficientes."""

def retirar_fondos(saldo: float, monto: float) -> float:
    if monto <= 0:
        raise ValueError("El monto a retirar debe ser mayor que cero")
    if monto > saldo:
        raise SaldoInsuficienteError(f"Saldo disponible ({saldo}) insuficiente para retirar {monto}")
    return saldo - monto

try:
    nuevo_saldo = retirar_fondos(500.0, 750.0)
except ValueError as err:
    print(f"Entrada inválida: {err}")
except SaldoInsuficienteError as err:
    print(f"Operación denegada: {err}")
else:
    print(f"Retiro exitoso. Nuevo saldo: {nuevo_saldo}")
finally:
    print("Registro de auditoría cerrado.")
```

> **Advertencia:** Evita capturar excepciones genéricas con `except:` o `except Exception:` sin registrar o manejar el error, ya que oculta errores de programación reales (`NameError`, `TypeError`) y dificulta la depuración.

---

# 21. <img src="https://api.iconify.design/lucide/folder-open.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Archivos" /> ARCHIVOS Y DIRECTORIOS

Para manipular archivos y rutas de forma moderna, segura y multiplataforma, utiliza siempre el bloque `with` (que garantiza el cierre automático del archivo incluso si ocurre un error) y el módulo estándar `pathlib`.

### Modos de apertura habituales

* `"r"`: Lectura (por defecto; falla si no existe).

* `"w"`: Escritura (crea el archivo o **sobrescribe** su contenido previo).

* `"a"`: Añadir al final (*append*; crea el archivo si no existe).

* `"x"`: Creación exclusiva (falla con `FileExistsError` si ya existe).

* `"b"` / `"t"`: Modo binario (`"rb"`, `"wb"`) frente a modo texto (`"rt"`, `"wt"`, por defecto).

```python
from pathlib import Path

directorio = Path("datos_proyecto")
directorio.mkdir(parents=True, exist_ok=True)

ruta_archivo = directorio / "registro.txt"

# Escritura segura especificando UTF-8 explícitamente
with ruta_archivo.open("w", encoding="utf-8") as archivo:
    archivo.write("Primera línea del registro\n")
    archivo.write("Segunda línea del registro\n")

# Lectura eficiente línea por línea (ideal para archivos grandes)
with ruta_archivo.open("r", encoding="utf-8") as archivo:
    for numero_linea, linea in enumerate(archivo, start=1):
        print(f"[{numero_linea}] {linea.rstrip()}")
```

---

# 22. <img src="https://api.iconify.design/lucide/package.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Paquetes" /> MÓDULOS Y PAQUETES

* **Módulo:** Cualquier archivo `.py` que contiene definiciones (funciones, clases, constantes) reutilizables.

* **Paquete:** Un directorio que agrupa varios módulos relacionados (tradicionalmente con un archivo `__init__.py` que controla qué se expone al importar el paquete).

### El patrón `if __name__ == "__main__":`

Cuando Python ejecuta un archivo directamente (`python3 app.py`), asigna a su variable especial `__name__` el valor `"__main__"`. Si ese mismo archivo es importado desde otro módulo (`import app`), `__name__` toma el nombre del módulo (`"app"`).

```python
# archivo: matematicas_util.py
def es_primo(n: int) -> bool:
    if n < 2:
        return False
    for divisor in range(2, int(n ** 0.5) + 1):
        if n % divisor == 0:
            return False
    return True

# Este bloque solo se ejecuta si se corre directamente este archivo,
# no cuando otro archivo lo importa.
if __name__ == "__main__":
    print("Probando es_primo(17):", es_primo(17))
```

---

# 23. <img src="https://api.iconify.design/lucide/boxes.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="POO" /> PROGRAMACIÓN ORIENTADA A OBJETOS

La Programación Orientada a Objetos (POO) organiza el software modelando entidades que combinan **estado** (atributos) y **comportamiento** (métodos).

* **Clase (`class`):** Plantilla o plano que define la estructura y las operaciones de un tipo de objeto.

* **Instancia / Objeto:** Ejemplar concreto creado a partir de una clase.

* **`__init__` y `self`:** `__init__` inicializa los atributos de cada nueva instancia; `self` es la referencia explícita a la instancia sobre la que se invoca el método.

* **Atributos de clase vs. instancia:** Los atributos de clase se definen en el cuerpo de la clase y son compartidos por todas las instancias; los de instancia se definen sobre `self` y son propios de cada objeto.

* **Decoradores de método:**

  * `@classmethod`: Recibe la propia clase (`cls`) como primer argumento; muy útil para crear constructores alternativos.

  * `@staticmethod`: No recibe ni `self` ni `cls`; funciona como una función auxiliar agrupada dentro del espacio de nombres de la clase.

  * `@property`: Permite acceder a un método como si fuera un atributo normal, facilitando validaciones al leer o modificar datos.

```python
class CuentaBancaria:
    tasa_interes_anual = 0.03  # Atributo de clase

    def __init__(self, titular: str, saldo_inicial: float = 0.0) -> None:
        self.titular = titular          # Atributo de instancia
        self._saldo = 0.0               # Convención de atributo protegido
        self.saldo = saldo_inicial      # Usa el setter para validar

    @property
    def saldo(self) -> float:
        return self._saldo

    @saldo.setter
    def saldo(self, valor: float) -> None:
        if valor < 0:
            raise ValueError("El saldo no puede ser negativo")
        self._saldo = valor

    def depositar(self, monto: float) -> None:
        if monto <= 0:
            raise ValueError("El depósito debe ser positivo")
        self._saldo += monto

    @classmethod
    def desde_dict(cls, datos: dict) -> "CuentaBancaria":
        return cls(titular=datos["titular"], saldo_inicial=datos.get("saldo", 0.0))

    @staticmethod
    def validar_iban(codigo: str) -> bool:
        return len(codigo) >= 15 and codigo[:2].isalpha()

cuenta = CuentaBancaria.desde_dict({"titular": "Marco", "saldo": 1000.0})
cuenta.depositar(250.0)
print(f"Titular: {cuenta.titular} | Saldo: ${cuenta.saldo:.2f}")
```

---

# 24. <img src="https://api.iconify.design/lucide/network.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="Herencia" /> HERENCIA Y POLIMORFISMO

* **Herencia:** Permite crear una clase hija (subclase) que hereda atributos y métodos de una clase padre (superclase), pudiendo extenderlos o sobrescribirlos. `super()` delega llamadas al siguiente ancestro siguiendo el **MRO** (*Method Resolution Order*, calculado mediante linealización C3).

* **Polimorfismo y *Duck Typing*:** En Python no es obligatorio que dos objetos compartan una clase padre común para ser intercambiables; basta con que implementen los mismos métodos esperados (*"si camina como un pato y grazna como un pato, es un pato"*).

```python
class Notificador:
    def enviar(self, mensaje: str) -> None:
        raise NotImplementedError("Las subclases deben implementar enviar()")

class NotificadorEmail(Notificador):
    def __init__(self, destinatario: str) -> None:
        self.destinatario = destinatario

    def enviar(self, mensaje: str) -> None:
        print(f"[EMAIL -> {self.destinatario}]: {mensaje}")

class NotificadorSMS(Notificador):
    def __init__(self, telefono: str) -> None:
        self.telefono = telefono

    def enviar(self, mensaje: str) -> None:
        print(f"[SMS -> {self.telefono}]: {mensaje}")

def difundir_alerta(canales: list[Notificador], texto: str) -> None:
    for canal in canales:
        canal.enviar(texto)  # Polimorfismo en acción

difundir_alerta(
    [NotificadorEmail("admin@dominio.com"), NotificadorSMS("+526180000000")],
    "Respaldo nocturno finalizado con éxito."
)
```

---

# 25. <img src="https://api.iconify.design/lucide/wrench.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Métodos especiales" /> MÉTODOS ESPECIALES

Los métodos especiales o *dunder* (*double underscore*, como `__init__`, `__str__`, `__len__`) permiten que tus clases personalizadas se integren de forma natural con los operadores y funciones integradas de Python (*Data Model*).

| Método especial | Operación / Función que habilita |
| ----- | ----- |
| `__init__(self, ...)` | Inicialización tras crear la instancia |
| `__str__(self)` | Representación legible para usuarios (`print(obj)`, `str(obj)`) |
| `__repr__(self)` | Representación técnica inequívoca para depuración (`repr(obj)`) |
| `__len__(self)` | Longitud del objeto (`len(obj)`) |
| `__eq__(self, other)` | Comparación de igualdad (`obj1 == obj2`) |
| `__lt__(self, other)` | Ordenamiento y comparación menor que (`obj1 < obj2`) |
| `__add__(self, other)` | Sobrecarga del operador suma (`obj1 + obj2`) |
| `__getitem__(self, key)` | Indexación y slicing (`obj[key]`) |
| `__contains__(self, item)` | Operador de pertenencia (`item in obj`) |
| `__enter__` / `__exit__` | Soporte como gestor de contexto (`with obj:`) |

```python
class Vector2D:
    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y

    def __repr__(self) -> str:
        return f"Vector2D(x={self.x!r}, y={self.y!r})"

    def __str__(self) -> str:
        return f"({self.x}, {self.y})"

    def __add__(self, otro: "Vector2D") -> "Vector2D":
        if not isinstance(otro, Vector2D):
            return NotImplemented
        return Vector2D(self.x + otro.x, self.y + otro.y)

    def __eq__(self, otro: object) -> bool:
        if not isinstance(otro, Vector2D):
            return NotImplemented
        return self.x == otro.x and self.y == otro.y

v1 = Vector2D(3, 4)
v2 = Vector2D(1, 2)
print(v1 + v2)        # (4, 6)  -> usa __str__
print(repr(v1 + v2))  # Vector2D(x=4, y=6) -> usa __repr__
```

---

# 26. <img src="https://api.iconify.design/lucide/infinity.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Generadores" /> ITERADORES Y GENERADORES

* **Protocolo de iteración:** Un **iterable** implementa `__iter__()` devolviendo un **iterador**; un **iterador** implementa `__next__()` para entregar un elemento cada vez hasta que se agota y lanza `StopIteration`.

* **Generadores (`yield`):** Son funciones especiales que permiten escribir iteradores de manera limpia. Cada vez que se ejecuta `yield`, la función **congela su estado local y su punto de ejecución**, devolviendo un valor al llamador, y lo reanuda exactamente ahí cuando se solicita el siguiente elemento.

* **Ventaja clave:** Evaluación perezosa (*lazy evaluation*). Permiten procesar millones de registros o flujos infinitos consumiendo una cantidad mínima y constante de memoria RAM ($O(1)$).

```python
def secuencia_fibonacci(limite_elementos: int):
    """Genera los primeros N números de Fibonacci sin almacenarlos todos en memoria."""
    a, b = 0, 1
    contador = 0
    while contador < limite_elementos:
        yield a
        a, b = b, a + b
        contador += 1

for numero in secuencia_fibonacci(8):
    print(numero, end=" ")  # 0 1 1 2 3 5 8 13
print()
```

---

# 27. <img src="https://api.iconify.design/lucide/sparkles.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Decoradores" /> DECORADORES

Un decorador es una función de orden superior que recibe una función (o clase) y devuelve una versión envuelta o modificada de ella, permitiendo añadir funcionalidades transversales (registro de logs, medición de tiempos, control de acceso, caché) sin alterar el código interno de la función original.

Siempre debes decorar la función envolvente interna con `@functools.wraps(func)` para preservar el nombre original (`__name__`), la documentación (`__doc__`) y las anotaciones de tipo.

```python
from functools import wraps
import time

def medir_rendimiento(func):
    @wraps(func)
    def envoltura(*args, **kwargs):
        inicio = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            transcurrido = (time.perf_counter() - inicio) * 1000
            print(f"[MÉTRICA] {func.__name__} ejecutada en {transcurrido:.3f} ms")
    return envoltura

@medir_rendimiento
def procesar_lote(n: int) -> int:
    return sum(i * i for i in range(n))

resultado = procesar_lote(100_000)
```

---

# 28. <img src="https://api.iconify.design/lucide/zap.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Comprensiones" /> COMPRENSIONES

Las comprensiones ofrecen una sintaxis declarativa, concisa y generalmente más rápida (al ejecutarse a nivel de bytecode optimizado) para transformar y filtrar colecciones en comparación con bucles `for` tradicionales con `.append()`.

```python
numeros = range(1, 11)

# List comprehension: cuadrados de los números pares
cuadrados_pares = [n ** 2 for n in numeros if n % 2 == 0]

# Dict comprehension: mapeo de número a su cubo
mapa_cubos = {n: n ** 3 for n in range(1, 6)}

# Set comprehension: iniciales únicas en mayúscula
palabras = ["python", "programación", "paradigma", "código"]
iniciales = {p[0].upper() for p in palabras}

# Generator expression: usa paréntesis y evalúa bajo demanda sin crear lista en RAM
suma_cuadrados = sum(n ** 2 for n in range(1, 1_000_001))

print(cuadrados_pares)
print(mapa_cubos)
print(iniciales)
```

> **Regla de legibilidad:** Si una comprensión requiere más de dos cláusulas `for` o condiciones complejas difíciles de leer de un vistazo, divídela en un bucle `for` convencional.

---

# 29. <img src="https://api.iconify.design/lucide/sigma.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="Funcional" /> PROGRAMACIÓN FUNCIONAL

En Python, las funciones son **ciudadanos de primera clase**: pueden asignarse a variables, guardarse en estructuras de datos, pasarse como argumentos y devolverse como resultado.

* **Funciones puras:** Aquellas cuyo resultado depende únicamente de sus argumentos y no producen efectos secundarios (no modifican variables globales ni escriben archivos).

* **`map(func, iterable)`:** Aplica `func` a cada elemento y devuelve un iterador perezoso.

* **`filter(func, iterable)`:** Filtra los elementos para los que `func` devuelve un valor verdadero.

* **`functools.reduce(func, iterable, inicial)`:** Reduce una secuencia a un único valor acumulado aplicando `func` de izquierda a derecha.

```python
from functools import reduce

precios = [100.0, 250.0, 45.0, 320.0]

# Filtrar precios mayores a 100, aplicar 10% de descuento y sumar el total
mayores = filter(lambda p: p > 100.0, precios)
con_descuento = map(lambda p: p * 0.90, mayores)
total_final = reduce(lambda acumulado, actual: acumulado + actual, con_descuento, 0.0)

print(f"Total procesado: ${total_final:.2f}")  # $513.00
```

---

# 30. <img src="https://api.iconify.design/lucide/regex.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Regex" /> EXPRESIONES REGULARES

Las expresiones regulares (*regex*, módulo `re`) constituyen un mini-lenguaje especializado para buscar, extraer, validar y sustituir patrones complejos dentro de cadenas de texto.

Utiliza siempre **cadenas crudas (`r"..."`)** al escribir patrones para evitar que Python interprete secuencias de escape como `\n` o `\d` antes de entregárselas al motor regex.

| Token | Significado | Ejemplo de coincidencia |
| ----- | ----- | ----- |
| `\d` / `\D` | Dígito (`0-9`) / No dígito | `7` / `A` |
| `\w` / `\W` | Carácter alfanumérico o `_` / No palabra | `user_1` / `@` |
| `\s` / `\S` | Espacio en blanco (` `, `\t`, `\n`) / No espacio | ` ` / `x` |
| `^` / `$` | Inicio de cadena / Final de cadena | Anclas de posición |
| `*`, `+`, `?` | `0 o más`, `1 o más`, `0 o 1` repeticiones | Cuantificadores codiciosos |
| `{n,m}` | Entre `n` y `m` repeticiones exactas | `\d{4}` (4 dígitos) |
| `(...)` | Grupo de captura | Extrae subcadenas específicas |

```python
import re

registro = "2026-11-28 16:40:12 [ERROR] IP=192.168.1.45 Usuario=admin_01"

patron = re.compile(
    r"(?P<fecha>\d{4}-\d{2}-\d{2})\s+"
    r"(?P<hora>\d{2}:\d{2}:\d{2})\s+"
    r"\[(?P<nivel>\w+)\]\s+"
    r"IP=(?P<ip>\d+\.\d+\.\d+\.\d+)"
)

coincidencia = patron.search(registro)
if coincidencia:
    print(coincidencia.groupdict())
```

---

# 31. <img src="https://api.iconify.design/lucide/hard-drive.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Recursos" /> MEMORIA Y GESTIÓN DE RECURSOS

CPython administra la memoria automáticamente mediante dos mecanismos complementarios:

1. **Conteo de referencias (*Reference Counting*):** Cada objeto en CPython mantiene un contador (`ob_refcnt`) con el número de referencias activas que apuntan a él. En el instante exacto en que ese contador llega a `0`, la memoria del objeto se libera inmediatamente.

2. **Recolector de basura cíclico (`gc`):** El conteo de referencias por sí solo no puede liberar objetos mutables que se referencian mutuamente formando un ciclo (por ejemplo, `lista_a.append(lista_b)` y `lista_b.append(lista_a)`). El módulo `gc` detecta y rompe estos ciclos periódicamente.

### Gestores de contexto (`contextlib`)

Para recursos externos finitos (archivos, conexiones de red, bloqueos de hilos, transacciones), no debes esperar al recolector de basura; usa `with` para garantizar una liberación determinista.

```python
from contextlib import contextmanager

@contextmanager
def sesion_recurso(nombre: str):
    print(f"--> Abriendo recurso: {nombre}")
    try:
        yield nombre.upper()
    finally:
        print(f"<-- Cerrando y limpiando recurso: {nombre}")

with sesion_recurso("conexion_sensor") as recurso:
    print(f"Trabajando con {recurso}")
```

---

# 32. <img src="https://api.iconify.design/lucide/workflow.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Concurrencia" /> CONCURRENCIA Y PARALELISMO

* **Concurrencia:** Capacidad de gestionar múltiples tareas cuyas ejecuciones se solapan en el tiempo (ideal cuando las tareas pasan tiempo esperando respuesta de red, disco o bases de datos).

* **Paralelismo:** Ejecución físicamente simultánea de múltiples tareas en distintos núcleos de CPU (ideal para cálculos matemáticos pesados, procesamiento de imágenes o compresión).

### El GIL (*Global Interpreter Lock*)

En CPython estándar, el **GIL** es un bloqueo mutex que garantiza que solo un hilo ejecute bytecode de Python a la vez dentro de un mismo proceso. Por esta razón:

* **`threading` / `ThreadPoolExecutor`:** Excelente para tareas limitadas por entrada/salida (**I/O-bound**), ya que el hilo libera el GIL mientras espera operaciones de red o disco.

* **`multiprocessing` / `ProcessPoolExecutor`:** Necesario para tareas intensivas de procesador (**CPU-bound**), ya que cada proceso tiene su propio intérprete y su propio espacio de memoria independiente. *(Nota: versiones recientes de CPython incorporan soporte experimental para compilaciones sin GIL / free-threaded).*

```python
from concurrent.futures import ThreadPoolExecutor

def verificar_servicio(puerto: int) -> str:
    return f"Puerto {puerto}: verificado"

puertos = [80, 443, 8080, 5432]
with ThreadPoolExecutor(max_workers=4) as ejecutor:
    resultados = list(ejecutor.map(verificar_servicio, puertos))

for r in resultados:
    print(r)
```

---

# 33. <img src="https://api.iconify.design/lucide/refresh-ccw-dot.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Asyncio" /> PROGRAMACIÓN ASÍNCRONA

`asyncio` permite escribir código concurrente de alto rendimiento en **un solo hilo** mediante un **bucle de eventos (*Event Loop*)** y **multiplexación cooperativa**:

* `async def`: Define una **corrutina** (una función que puede suspenderse y reanudarse).

* `await`: Cede voluntariamente el control al *event loop* mientras espera que finalice una operación asíncrona (una petición HTTP, una consulta a base de datos asíncrona o un temporizador), permitiendo que otras corrutinas avancen mientras tanto.

```python
import asyncio

async def consultar_api(nombre: str, latencia: float) -> dict:
    print(f"[{nombre}] Iniciando consulta...")
    await asyncio.sleep(latencia)  # Simula espera de red sin bloquear el hilo
    print(f"[{nombre}] Respuesta recibida")
    return {"servicio": nombre, "ok": True}

async def main() -> None:
    # Ejecuta las tres consultas de forma concurrente
    resultados = await asyncio.gather(
        consultar_api("AuthService", 0.3),
        consultar_api("BillingService", 0.1),
        consultar_api("InventoryService", 0.2),
    )
    print("Resultados:", resultados)

asyncio.run(main())
```

---

# 34. <img src="https://api.iconify.design/lucide/database.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Bases de datos" /> BASES DE DATOS

Python define la especificación **DB-API 2.0 (PEP 249)**, lo que hace que trabajar con SQLite (`sqlite3`, incluido en la biblioteca estándar), PostgreSQL (`psycopg`), MySQL o SQL Server siga un patrón muy consistente.

### Prevención crítica de Inyección SQL

**Nunca** construyas consultas SQL concatenando cadenas o usando *f-strings* con datos externos. Utiliza siempre **consultas parametrizadas** (`?` en SQLite, `%s` en PostgreSQL) para que el motor de base de datos trate los valores estrictamente como datos y nunca como código ejecutable.

```python
import sqlite3

with sqlite3.connect(":memory:") as conexion:
    cursor = conexion.cursor()
    cursor.execute("""
        CREATE TABLE usuarios (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nombre TEXT NOT NULL,
            correo TEXT UNIQUE NOT NULL
        )
    """)

    # Inserción segura parametrizada
    cursor.execute(
        "INSERT INTO usuarios (nombre, correo) VALUES (?, ?)",
        ("Marco", "marco@ejemplo.com")
    )

    # Consulta segura parametrizada
    cursor.execute("SELECT id, nombre, correo FROM usuarios WHERE nombre = ?", ("Marco",))
    for fila in cursor.fetchall():
        print(fila)
```

---

# 35. <img src="https://api.iconify.design/lucide/server.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="APIs" /> DESARROLLO WEB Y APIs

Python es uno de los ecosistemas más sólidos para construir aplicaciones web y servicios REST/GraphQL:

| Framework | Filosofía | Cuándo elegirlo |
| ----- | ----- | ----- |
| **FastAPI** | Moderno, asíncrono (ASGI), basado en *type hints* y Pydantic | APIs REST de alto rendimiento, microservicios y backends de IA con documentación OpenAPI automática |
| **Django** | Completo (*"batteries-included"*), síncrono y asíncrono | Aplicaciones web grandes que necesitan ORM, panel de administración, autenticación y seguridad integrados |
| **Flask** | Microframework minimalista y extensible (WSGI) | Prototipos rápidos, servicios ligeros o arquitecturas donde prefieres elegir cada componente |

```python
# Ejemplo de endpoint moderno con FastAPI (requiere: pip install fastapi uvicorn)
# Ejecutar con: uvicorn app:app --reload
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="API de Ejemplo")

class Articulo(BaseModel):
    nombre: str
    precio: float

@app.get("/estado")
async def obtener_estado():
    return {"servicio": "activo", "version": "1.0.0"}

@app.post("/articulos")
async def crear_articulo(articulo: Articulo):
    return {"mensaje": "Artículo creado", "datos": articulo}
```

---

# 36. <img src="https://api.iconify.design/lucide/flask-conical.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="Pruebas" /> PRUEBAS Y DEPURACIÓN

Escribir pruebas automatizadas garantiza que los cambios futuros no rompan funcionalidades existentes (*regresiones*).

* **`unittest`:** Incluido en la biblioteca estándar, inspirado en JUnit.

* **`pytest`:** Estándar de facto en la industria moderna por su sintaxis limpia usando `assert` estándar, parametrización sencilla y sistema de *fixtures*.

* **`breakpoint()` (Python 3.7+):** Función integrada que invoca al depurador interactivo (`pdb` por defecto) en cualquier punto del código para inspeccionar variables paso a paso.

> **Nota sobre `assert`:** Las sentencias `assert` pueden desactivarse completamente si el intérprete se ejecuta con el flag de optimización `python3 -O`. Por ello, úsalas en pruebas y comprobaciones internas de desarrollo, **nunca para validar entradas de usuario o reglas de seguridad en producción**.

```python
import unittest

def dividir(a: float, b: float) -> float:
    if b == 0:
        raise ZeroDivisionError("División entre cero no permitida")
    return a / b

class TestOperaciones(unittest.TestCase):
    def test_division_exacta(self):
        self.assertEqual(dividir(10, 2), 5.0)

    def test_division_por_cero(self):
        with self.assertRaises(ZeroDivisionError):
            dividir(10, 0)

if __name__ == "__main__":
    unittest.main()
```

---

# 37. <img src="https://api.iconify.design/lucide/shield-check.svg?color=%2300e5ff" width="28" height="28" align="absmiddle" alt="Seguridad" /> SEGURIDAD EN PYTHON

Adoptar prácticas de programación defensiva protege tus aplicaciones y los datos de tus usuarios:

1. **Gestión de secretos:** Nunca escribas contraseñas, tokens o claves API directamente en el código fuente. Léelos desde variables de entorno (`os.getenv("API_KEY")`) o archivos `.env` excluidos en `.gitignore`.

2. **Prohibido `eval()` y `exec()` con datos externos:** Estas funciones ejecutan código Python arbitrario; si reciben entrada controlada por un atacante, comprometen por completo el sistema.

3. **Deserialización segura:** Evita `pickle.loads()` sobre datos provenientes de redes o usuarios no confiables, ya que el protocolo `pickle` puede instanciar objetos arbitrarios y ejecutar código durante la deserialización. Prefiere formatos declarativos como `json`.

4. **Ejecución segura de subprocesos:** Al usar `subprocess.run()`, pasa siempre los argumentos como una lista (`["ls", "-la", ruta]`) con `shell=False` (valor por defecto) para evitar inyección de comandos de shell.

5. **Comparación en tiempo constante:** Al comparar tokens o hashes secretos, usa `secrets.compare_digest(a, b)` en lugar de `==` para mitigar ataques de temporización (*timing attacks*).

```python
import os
import secrets
import subprocess

# Lectura segura de secretos desde el entorno
token_secreto = os.getenv("APP_TOKEN", "")
es_valido = secrets.compare_digest(token_secreto, "esperado_en_runtime")

# Ejecución segura de comandos del sistema sin shell=True
resultado = subprocess.run(["python3", "--version"], capture_output=True, text=True, check=True)
print(resultado.stdout.strip())
```

---

# 38. <img src="https://api.iconify.design/lucide/gauge.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Rendimiento" /> RENDIMIENTO Y OPTIMIZACIÓN

La regla fundamental de la optimización es: **no optimices a ciegas; mide primero**. Usa `timeit` para micro-benchmarks y `cProfile` (`python3 -m cProfile -s tottime script.py`) para encontrar exactamente qué funciones consumen el tiempo de CPU.

### Complejidad algorítmica (Notación Big-O)

Elegir la estructura o algoritmo correcto suele aportar mejoras órdenes de magnitud mayores que cualquier micro-optimización sintáctica:

| Complejidad | Crecimiento | Ejemplo práctico en Python |
| ----- | ----- | ----- |
| $O(1)$ | Constante | Acceso por índice `lista[i]`, búsqueda `clave in diccionario` o `x in conjunto` |
| $O(\log n)$ | Logarítmico | Búsqueda binaria en una lista ordenada usando el módulo estándar `bisect` |
| $O(n)$ | Lineal | Recorrer una lista (`sum(lista)`, `x in lista`) |
| $O(n \log n)$ | Lineal-logarítmico | Ordenamiento con `sorted()` o `lista.sort()` (algoritmo Timsort) |
| $O(n^2)$ | Cuadrático | Dos bucles anidados comparando todos los pares de una colección |

```python
# Ejemplo de impacto algorítmico: buscar 10,000 elementos
datos_lista = list(range(100_000))
datos_set = set(datos_lista)  # Conversión única en O(n)

# '99_999 in datos_lista' recorre hasta 100,000 elementos -> O(n)
# '99_999 in datos_set'   calcula el hash y accede directo -> O(1)
print(99_999 in datos_set)
```

---

# 39. <img src="https://api.iconify.design/lucide/ruler.svg?color=%2300ff99" width="28" height="28" align="absmiddle" alt="PEP 8" /> BUENAS PRÁCTICAS Y PEP 8

Seguir convenciones estándar hace que cualquier desarrollador de Python pueda leer y mantener tu código sin fricción:

* **Nomenclatura PEP 8:**

  * `snake_case`: variables, funciones, métodos y nombres de módulos (`calcular_impuesto`, `gestor_archivos.py`).

  * `PascalCase` (*CapWords*): clases y excepciones personalizadas (`AnalizadorLogs`, `ErrorValidacion`).

  * `UPPER_SNAKE_CASE`: constantes a nivel de módulo (`MAX_CONEXIONES = 100`).

* **Longitud de línea y espacios:** Limita las líneas a un máximo de 79–88 caracteres (compatible con formateadores modernos como `ruff` o `black`) y deja dos líneas en blanco antes y después de definiciones de clases y funciones de nivel superior.

* **Anotaciones de tipo (*Type Hints*) y *Docstrings*:** Documenta el propósito de cada función pública y los tipos esperados para facilitar el autocompletado y el análisis estático con herramientas como `mypy` o `pyright`.

```text
Estructura profesional recomendada de un proyecto:
mi_proyecto/
├── pyproject.toml          # Configuración del proyecto, dependencias y herramientas
├── README.md               # Documentación general
├── .gitignore              # Exclusión de .venv, __pycache__, .env
├── src/
│   └── mi_paquete/
│       ├── __init__.py
│       ├── modelos.py
│       └── servicios.py
└── tests/
    └── test_servicios.py
```

---

# 40. <img src="https://api.iconify.design/lucide/code-2.svg?color=%23ff00ff" width="28" height="28" align="absmiddle" alt="Proyectos" /> EJERCICIOS Y PROYECTOS

Para consolidar lo aprendido, practica resolviendo problemas progresivos desde la lógica básica hasta sistemas completos:

### Ejercicios graduados

1. **Nivel inicial (Variables, condicionales y bucles):**
   Escribe un programa que solicite un número entero positivo $N$ y calcule por separado la suma de los números pares y la suma de los números impares comprendidos entre $1$ y $N$.

2. **Nivel intermedio (Estructuras de datos, cadenas y funciones):**
   Implementa una función `analizar_frecuencia(texto: str, top: int = 5) -> list[tuple[str, int]]` que normalice el texto a minúsculas, limpie signos de puntuación básicos y devuelva las `top` palabras más repetidas ordenadas de mayor a menor frecuencia.

3. **Nivel avanzado (POO, archivos JSON y excepciones):**
   Diseña un sistema de inventario con una clase `Producto` (`codigo`, `nombre`, `precio`, `stock`) y una clase `Inventario` que permita agregar productos, actualizar stock lanzando una excepción personalizada `StockInsuficienteError` si se intenta descontar más unidades de las disponibles, y persistir el estado completo en un archivo `.json`.

### Proyectos completos sugeridos

* **Gestor de finanzas personales por terminal (CLI):** Utiliza `argparse` para recibir comandos (`agregar`, `listar`, `resumen`), almacena transacciones con fecha, categoría y monto en `sqlite3`, y genera reportes mensuales por categoría.

* **Monitor asíncrono de disponibilidad de servicios:** Lee una lista de URLs o direcciones `host:puerto` desde un archivo de configuración, verifica su estado y latencia concurrentemente usando `asyncio`, y guarda un historial de caídas en un archivo de log rotativo (`logging`).

* **API REST de gestión de tareas con FastAPI:** Implementa operaciones CRUD completas (`GET`, `POST`, `PUT`, `DELETE`) validadas con modelos Pydantic, respaldadas por una base de datos relacional y acompañadas de una suite de pruebas automatizadas con `pytest`.

---

# <img src="https://api.iconify.design/lucide/bookmark.svg?color=%23FFD43B" width="28" height="28" align="absmiddle" alt="Recursos" /> RECURSOS OFICIALES

* [Documentación oficial de Python 3](https://docs.python.org/3/)

* [Tutorial oficial de Python](https://docs.python.org/3/tutorial/)

* [Referencia del lenguaje Python](https://docs.python.org/3/reference/)

* [PEP 8 — Guía de estilo para código Python](https://peps.python.org/pep-0008/)

* [Python Package Index (PyPI)](https://pypi.org/)

* [Real Python — Tutoriales y guías técnicas](https://realpython.com/)

---

<div align="center">

## <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="26" height="26" align="absmiddle" alt="Python" /> KEEP CODING. KEEP LEARNING.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:306998,50:FFD43B,100:050014&height=120&section=footer"/>

**PYTHON COMPLETE EDUCATIONAL DOCUMENTATION**

`[ SYSTEM STATUS: LEARNING MODE ]`

</div>