# 🐍 PYTHON — COMPLETE PROGRAMMING GUIDE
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

# 📚 ÍNDICE GENERAL

1. Introducción a Python
2. Alto nivel, nivel medio y bajo nivel
3. Interpretación, compilación y bytecode
4. Instalación y ejecución
5. Sintaxis e indentación
6. Variables y asignación
7. Memoria, objetos y referencias
8. Tipos de datos
9. Conversión y comprobación de tipos
10. Operadores
11. Entrada y salida
12. Condicionales
13. Bucles
14. Funciones y `def`
15. Parámetros y argumentos
16. Ámbitos y variables locales/globales
17. Recursividad
18. Estructuras de datos
19. Cadenas de texto
20. Manejo de errores
21. Archivos y directorios
22. Módulos y paquetes
23. Programación orientada a objetos
24. Herencia y polimorfismo
25. Métodos especiales
26. Iteradores y generadores
27. Decoradores
28. Comprensiones
29. Programación funcional
30. Expresiones regulares
31. Memoria y gestión de recursos
32. Concurrencia y paralelismo
33. Programación asíncrona
34. Bases de datos
35. Desarrollo web y APIs
36. Pruebas y depuración
37. Seguridad
38. Rendimiento y optimización
39. Buenas prácticas
40. Ejercicios y proyectos

---

# 1. 🐍 INTRODUCCIÓN A PYTHON

## ¿Qué es Python?

Python es un lenguaje de programación de propósito general. Fue creado por Guido van Rossum y publicado inicialmente en 1991.

Su objetivo principal es permitir que los programadores escriban código legible y expresivo sin tener que gestionar manualmente tantos detalles técnicos del hardware.

Python es:

- De alto nivel.
- De tipado dinámico.
- De tipado fuerte.
- Multiparadigma.
- Generalmente interpretado mediante una implementación como CPython.
- Multiplataforma.
- De código abierto.

### ¿Qué significa cada característica?

**Alto nivel:** el programador trabaja con abstracciones como cadenas, listas, diccionarios y objetos en lugar de manipular directamente registros del procesador.

**Tipado dinámico:** no necesitas declarar previamente el tipo de una variable. El tipo pertenece al objeto al que hace referencia el nombre.

**Tipado fuerte:** Python no convierte automáticamente cualquier tipo en otro cuando una operación no es válida.

Ejemplo:

```python
numero = 10
texto = "20"

print(numero + texto)
```

Esto genera un `TypeError`, porque Python no suma automáticamente un entero y una cadena.

**Multiparadigma:** puedes programar utilizando funciones, objetos, procedimientos y técnicas funcionales.

## ¿Dónde se utiliza?

| Área | Aplicación |
|---|---|
| Automatización | Scripts para Linux y Windows |
| Inteligencia artificial | Machine Learning |
| Desarrollo web | Django, Flask, FastAPI |
| Ciberseguridad | Análisis de redes y automatización |
| Ciencia de datos | NumPy, Pandas |
| Videojuegos | Pygame y herramientas |
| Sistemas | Administración y monitorización |
| Redes | Clientes, servidores y protocolos |

---

# 2. 🧠 LENGUAJES DE ALTO, MEDIO Y BAJO NIVEL

Los niveles describen cuánto oculta un lenguaje los detalles de la computadora.

## 2.1 Lenguajes de alto nivel

Son lenguajes que permiten expresar operaciones complejas mediante instrucciones relativamente sencillas.

Ejemplo:

```python
numero = 10
resultado = numero + 20

print(resultado)
```

No necesitamos especificar en qué registro del procesador guardar el número ni cómo realizar manualmente la operación.

Ejemplos:

- Python
- Java
- JavaScript
- C#
- Ruby

## 2.2 Lenguajes de nivel medio

C y C++ permiten trabajar con abstracciones de alto nivel, pero también ofrecen herramientas para controlar recursos y memoria.

Ejemplo en C:

```c
#include <stdio.h>

int main() {
    int numero = 10;

    printf("%d\n", numero);

    return 0;
}
```

## 2.3 Lenguajes de bajo nivel

Están más relacionados con las instrucciones que entiende el procesador.

Ejemplo conceptual x86-64:

```asm
mov rax, 10
add rax, 20
```

- `mov`: mueve un valor.
- `add`: realiza una suma.
- `rax`: registro del procesador.

## Comparación

| Característica | Alto nivel | Medio nivel | Bajo nivel |
|---|---|---|---|
| Abstracción | Alta | Intermedia | Baja |
| Control de memoria | Generalmente indirecto | Alto | Muy directo |
| Portabilidad | Generalmente alta | Variable | Dependiente del hardware |
| Facilidad inicial | Mayor | Intermedia | Menor |
| Ejemplos | Python | C, C++ | Assembly |

**Advertencia:** esta clasificación no es una escala de calidad. Un lenguaje de bajo nivel no es necesariamente más rápido en todos los programas, y uno de alto nivel no es necesariamente lento.

---

# 3. ⚙️ CÓMO FUNCIONA PYTHON INTERNAMENTE

Para comprender Python es importante conocer cómo se ejecuta un programa.

En CPython, la implementación de Python más utilizada, el proceso simplificado es:

```text
       main.py
          |
          v
    Código fuente
          |
          v
   Análisis léxico
          |
          v
   Análisis sintáctico
          |
          v
    Árbol AST
          |
          v
   Compilación interna
          |
          v
       Bytecode
          |
          v
   Python Virtual Machine
          |
          v
      Ejecución
```

## 3.1 Código fuente

Es el código que escribe el programador.

```python
print("Hola")
```

## 3.2 AST

AST significa Abstract Syntax Tree.

Es una representación estructurada del programa que permite analizar sus instrucciones.

Ejemplo:

```python
import ast

codigo = "resultado = 10 + 20"

arbol = ast.parse(codigo)

print(ast.dump(arbol, indent=4))
```

## 3.3 Bytecode

Es una representación intermedia de instrucciones que ejecuta la máquina virtual de Python.

Puedes inspeccionarlo:

```python
import dis

def sumar(a, b):
    return a + b

dis.dis(sumar)
```

El resultado muestra instrucciones internas, no código máquina nativo equivalente a un ejecutable tradicional.

## 3.4 Python Virtual Machine

Es el mecanismo que ejecuta el bytecode en CPython.

## 3.5 ¿Qué es CPython?

Es la implementación de referencia de Python, desarrollada principalmente en C.

Existen otras implementaciones:

- CPython.
- PyPy.
- Jython.
- IronPython.
- MicroPython.

No todas ejecutan el código internamente de la misma forma.

---

# 4. 💻 INSTALACIÓN Y EJECUCIÓN

## Linux Gentoo

```bash
sudo emerge --ask dev-lang/python
```

## Debian / Ubuntu

```bash
sudo apt install python3 python3-pip
```

## Arch Linux

```bash
sudo pacman -S python python-pip
```

## Verificar versión

```bash
python3 --version
```

## Ejecutar un archivo

```bash
python3 main.py
```

## Modo interactivo

```bash
python3
```

En este modo puedes escribir instrucciones directamente:

```python
>>> 10 + 20
30

>>> print("Python")
Python
```

## Crear un archivo

```bash
touch main.py
```

Editar:

```bash
nano main.py
```

Ejecutar:

```bash
python3 main.py
```

---

# 5. 📝 SINTAXIS E INDENTACIÓN

La sintaxis es el conjunto de reglas que determinan cómo se escribe correctamente un programa.

Python utiliza la indentación para delimitar bloques de código.

Ejemplo:

```python
edad = 20

if edad >= 18:
    print("Mayor de edad")
    print("Acceso permitido")

print("Fin del programa")
```

Las instrucciones indentadas pertenecen al bloque `if`.

## ¿Qué sucede si no indentamos?

```python
if True:
print("Hola")
```

Produce:

```text
IndentationError
```

## ¿Cuántos espacios se utilizan?

La convención de PEP 8 recomienda cuatro espacios por nivel.

Ejemplo:

```python
def saludar():
    print("Hola")

    if True:
        print("Python")
```

**Advertencia:** no mezcles tabuladores y espacios de manera inconsistente.

---

# 6. 📦 VARIABLES Y ASIGNACIÓN

## ¿Qué es una variable?

Una variable es un nombre asociado a un objeto.

En Python no es exactamente una caja que almacena directamente un valor. Es un nombre que referencia un objeto.

Ejemplo:

```python
nombre = "Marco"
edad = 20
altura = 1.75
```

Aquí:

- `nombre` referencia una cadena.
- `edad` referencia un entero.
- `altura` referencia un número decimal.

## Declaración y asignación

```python
numero = 100
```

El operador `=` realiza una asignación.

No significa igualdad matemática.

Para comparar dos valores utilizamos `==`.

```python
numero = 10

print(numero == 10)
```

Resultado:

```text
True
```

## Reglas para nombrar variables

Correcto:

```python
nombre = "Marco"
edad_usuario = 20
numero1 = 100
```

Incorrecto:

```python
# 1numero = 100
# nombre usuario = "Marco"
# class = "Python"
```

Reglas:

- No comenzar con números.
- No utilizar espacios.
- No utilizar palabras reservadas.
- Se pueden utilizar letras, números y guion bajo.
- Los nombres distinguen mayúsculas y minúsculas.

Ejemplo:

```python
nombre = "Marco"
Nombre = "Ana"

print(nombre)
print(Nombre)
```

Son nombres diferentes.

## Asignación múltiple

```python
a, b, c = 10, 20, 30
```

## Asignación del mismo valor

```python
a = b = c = 0
```

## Intercambiar valores

```python
a = 10
b = 20

a, b = b, a
```

## Constantes

Python no impone constantes mediante una palabra reservada.

Por convención:

```python
PI = 3.141592
MAX_INTENTOS = 5
NOMBRE_APLICACION = "Mi programa"
```

La escritura en mayúsculas comunica que el valor no debería cambiar.

---

# 7. 🧠 MEMORIA, OBJETOS Y REFERENCIAS

Esta sección es especialmente importante para comprender las diferencias entre Python y C++.

## 7.1 ¿Dónde se almacenan los datos?

Durante la ejecución, Python administra objetos y referencias en memoria.

Un objeto tiene:

- Identidad.
- Tipo.
- Valor.

Ejemplo:

```python
numero = 100

print(id(numero))
print(type(numero))
print(numero)
```

`id()` devuelve un identificador de identidad del objeto durante su vida. En CPython suele estar relacionado con su dirección de memoria, pero no debes asumirlo para todas las implementaciones.

## 7.2 ¿Qué es una referencia?

Una referencia permite acceder a un objeto.

```python
a = [1, 2, 3]
b = a

b.append(4)

print(a)
print(b)
```

Resultado:

```text
[1, 2, 3, 4]
[1, 2, 3, 4]
```

¿Por qué?

Porque `a` y `b` hacen referencia al mismo objeto lista.

Representación:

```text
       a ---------+
                  |
                  v
             [1, 2, 3]
                  ^
                  |
       b --------+
```

## 7.3 Copiar una lista

Si queremos una lista independiente:

```python
a = [1, 2, 3]

b = a.copy()

b.append(4)

print(a)
print(b)
```

Resultado:

```text
[1, 2, 3]
[1, 2, 3, 4]
```

Para estructuras anidadas puede ser necesaria una copia profunda:

```python
import copy

original = [[1, 2], [3, 4]]

copia = copy.deepcopy(original)
```

## 7.4 Objetos mutables e inmutables

Un objeto mutable puede modificarse después de crearse.

Ejemplos:

- list
- dict
- set

Un objeto inmutable no permite modificar su contenido después de crearse.

Ejemplos:

- int
- float
- bool
- str
- tuple

Ejemplo:

```python
texto = "Hola"

texto = texto + " mundo"
```

No se modifica la cadena original. Se crea otra cadena y el nombre pasa a referenciarla.

## 7.5 Recolección de basura

Python administra la memoria automáticamente.

En CPython, el mecanismo principal es el conteo de referencias, complementado con un recolector de ciclos.

Ejemplo:

```python
import gc

print(gc.get_count())

gc.collect()
```

No necesitas liberar manualmente cada objeto como normalmente se hace con `free()` en C.

---

# 8. 🔢 TIPOS DE DATOS

Python dispone de distintos tipos de objetos.

## int — Enteros

Representan números enteros de precisión arbitraria, limitados por la memoria disponible.

```python
edad = 20
temperatura = -10
numero = 100000000000000000000000
```

Operaciones:

```python
a = 10
b = 3

print(a + b)
print(a - b)
print(a * b)
print(a // b)
print(a % b)
print(a ** b)
```

## float — Punto flotante

Representan números de punto flotante, normalmente con precisión de doble precisión en CPython.

```python
precio = 19.99
pi = 3.141592
```

**Advertencia:** los números float pueden presentar pequeñas diferencias de precisión.

```python
print(0.1 + 0.2)
```

El resultado puede ser:

```text
0.30000000000000004
```

Para cálculos decimales exactos relacionados con dinero, puedes utilizar `decimal`.

```python
from decimal import Decimal

a = Decimal("0.1")
b = Decimal("0.2")

print(a + b)
```

## str — Cadenas

```python
nombre = "Python"
```

Las cadenas son secuencias Unicode inmutables.

```python
print(nombre[0])
print(nombre[-1])
print(len(nombre))
```

## bool — Booleanos

```python
activo = True
apagado = False
```

Se utilizan en condiciones.

```python
if activo:
    print("Sistema activo")
```

## NoneType

Representa la ausencia de un valor.

```python
resultado = None
```

Se comprueba con:

```python
if resultado is None:
    print("No existe resultado")
```

## complex

Números complejos:

```python
numero = 3 + 4j

print(numero.real)
print(numero.imag)
```

## bytes y bytearray

`bytes` representa datos binarios inmutables.

```python
datos = b"Hola"

print(datos)
```

`bytearray` permite modificar los datos binarios.

```python
datos = bytearray(b"Hola")

datos[0] = 74

print(datos)
```

---

# 9. 🔄 CONVERSIÓN Y COMPROBACIÓN DE TIPOS

## type()

Permite conocer el tipo de un objeto.

```python
numero = 10

print(type(numero))
```

## isinstance()

Comprueba si un objeto pertenece a un tipo o jerarquía de tipos.

```python
numero = 10

print(isinstance(numero, int))
```

## Conversión

```python
numero = int("100")
decimal = float("3.14")
texto = str(123)
booleano = bool(1)
```

## Conversión de entrada

```python
edad = int(input("Edad: "))
```

**Advertencia:** si el usuario introduce texto que no representa un entero, se producirá `ValueError`.

Forma segura:

```python
try:
    edad = int(input("Edad: "))
except ValueError:
    print("Introduce un número entero válido")
```

## Truthy y falsy

Python puede interpretar determinados objetos como verdaderos o falsos en una condición.

Valores falsy comunes:

```python
False
None
0
0.0
""
[]
{}
set()
```

Ejemplo:

```python
nombre = ""

if not nombre:
    print("No escribiste un nombre")
```

---

# 10. ➕ OPERADORES

## Aritméticos

| Operador | Función | Ejemplo |
|---|---|---|
| + | Suma | 10 + 5 |
| - | Resta | 10 - 5 |
| * | Multiplicación | 10 * 5 |
| / | División | 10 / 5 |
| // | División hacia abajo | 10 // 3 |
| % | Módulo | 10 % 3 |
| ** | Potencia | 2 ** 3 |

## Comparación

```python
==  # Igual
!=  # Diferente
>   # Mayor
<   # Menor
>=  # Mayor o igual
<=  # Menor o igual
```

## Lógicos

```python
and
or
not
```

Ejemplo:

```python
edad = 20
identificado = True

if edad >= 18 and identificado:
    print("Acceso permitido")
```

## Identidad

```python
is
is not
```

Comparan identidad, no igualdad de valores.

```python
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False
```

## Pertenencia

```python
in
not in
```

```python
frutas = ["manzana", "pera"]

print("pera" in frutas)
```

## Operadores bit a bit

Trabajan sobre la representación binaria de números enteros.

```python
a = 5
b = 3

print(a & b)
print(a | b)
print(a ^ b)
print(~a)
print(a << 1)
print(a >> 1)
```

---

# 11. ⌨️ ENTRADA Y SALIDA

## print()

Muestra información en la salida estándar.

```python
print("Hola")
```

Argumentos importantes:

```python
print("Hola", "Python", sep=" - ")
print("Hola", end=" ")
print("Mundo")
```

- `sep`: separador.
- `end`: terminación.
- `file`: destino de salida.
- `flush`: fuerza el vaciado del búfer.

## input()

Lee una línea de entrada y devuelve una cadena.

```python
nombre = input("Nombre: ")
```

## f-strings

```python
nombre = "Marco"
edad = 20

print(f"Me llamo {nombre} y tengo {edad} años")
```

También permiten expresiones:

```python
a = 10
b = 20

print(f"Resultado: {a + b}")
```

---

# 12. 🔀 CONDICIONALES

Los condicionales controlan qué instrucciones se ejecutan.

## if

```python
edad = 20

if edad >= 18:
    print("Mayor de edad")
```

Python evalúa la condición y ejecuta el bloque únicamente cuando es verdadera.

## else

```python
edad = 15

if edad >= 18:
    print("Mayor")
else:
    print("Menor")
```

## elif

```python
nota = 85

if nota >= 90:
    print("Excelente")
elif nota >= 70:
    print("Aprobado")
else:
    print("Reprobado")
```

## Condiciones combinadas

```python
edad = 25

if 18 <= edad <= 30:
    print("Edad dentro del rango")
```

## Condicionales anidados

```python
usuario = "admin"
contrasena_correcta = True

if usuario == "admin":
    if contrasena_correcta:
        print("Acceso permitido")
    else:
        print("Contraseña incorrecta")
else:
    print("Usuario desconocido")
```

## match / case

Disponible desde Python 3.10.

```python
opcion = 2

match opcion:
    case 1:
        print("Inicio")
    case 2:
        print("Configuración")
    case 3:
        print("Salir")
    case _:
        print("Opción desconocida")
```

---

# 13. 🔁 BUCLES

Los bucles permiten ejecutar instrucciones repetidamente.

## while

Repite mientras una condición sea verdadera.

```python
contador = 0

while contador < 5:
    print(contador)
    contador += 1
```

Funcionamiento:

1. Evalúa la condición.
2. Si es verdadera, ejecuta el bloque.
3. Actualiza las variables.
4. Vuelve a evaluar.
5. Termina cuando la condición es falsa.

## for

Itera sobre elementos de un iterable.

```python
frutas = ["manzana", "pera", "uva"]

for fruta in frutas:
    print(fruta)
```

## range()

```python
range(5)
range(1, 6)
range(0, 10, 2)
```

`range(inicio, final, paso)` no incluye el valor final.

## break

Termina el bucle actual.

## continue

Salta a la siguiente iteración.

## pass

Es una instrucción vacía que permite dejar un bloque pendiente.

## enumerate()

Permite obtener el índice y el valor durante una iteración.

```python
frutas = ["manzana", "pera", "uva"]

for indice, fruta in enumerate(frutas):
    print(indice, fruta)
```

## zip()

Combina elementos de varios iterables.

```python
nombres = ["Ana", "Luis"]
edades = [20, 25]

for nombre, edad in zip(nombres, edades):
    print(nombre, edad)
```

## else en bucles

Puede ejecutarse cuando el bucle termina normalmente, sin haber ejecutado `break`.

```python
for numero in range(5):
    if numero == 10:
        break
else:
    print("El bucle terminó normalmente")
```

---

# 14. ⚡ FUNCIONES Y DEF

Una función es una unidad reutilizable de código que realiza una operación específica.

Permite dividir programas grandes en partes pequeñas y organizadas.

## ¿Qué significa def?

`def` es una palabra reservada que permite definir una función.

Sintaxis:

```python
def nombre_funcion(parametros):
    instrucciones
    return resultado
```

## Función sin parámetros

```python
def saludar():
    print("Hola mundo")

saludar()
```

Al definirla, Python crea un objeto función. Su cuerpo no se ejecuta hasta que se llama.

## Función con parámetros

```python
def saludar(nombre):
    print(f"Hola {nombre}")

saludar("Marco")
```

`nombre` es un parámetro.

`"Marco"` es un argumento.

## Varios parámetros

```python
def sumar(a, b):
    resultado = a + b
    print(resultado)

sumar(10, 20)
```

## return

Devuelve un resultado al lugar donde se llamó la función.

```python
def sumar(a, b):
    return a + b

resultado = sumar(10, 20)

print(resultado)
```

Una función sin `return` explícito devuelve `None`.

## print frente a return

```python
def ejemplo_print():
    print(10)

def ejemplo_return():
    return 10
```

`print()` muestra un valor.

`return` entrega un valor al código que llamó a la función.

Esto permite reutilizar resultados:

```python
def multiplicar(a, b):
    return a * b

resultado = multiplicar(5, 4)
doble = resultado * 2

print(doble)
```

## Parámetros predeterminados

```python
def saludar(nombre="Usuario"):
    print(f"Hola {nombre}")

saludar()
saludar("Marco")
```

**Advertencia importante:** evita utilizar listas o diccionarios mutables como valores predeterminados.

Incorrecto:

```python
def agregar(valor, lista=[]):
    lista.append(valor)
    return lista
```

La misma lista puede conservarse entre llamadas.

Correcto:

```python
def agregar(valor, lista=None):
    if lista is None:
        lista = []

    lista.append(valor)
    return lista
```

## Argumentos posicionales

```python
def usuario(nombre, edad):
    print(nombre, edad)

usuario("Marco", 20)
```

Se asignan según su posición.

## Argumentos nombrados

```python
usuario(edad=20, nombre="Marco")
```

Se asignan mediante el nombre del parámetro.

## *args

Permite recibir una cantidad variable de argumentos posicionales.

```python
def sumar(*numeros):
    print(numeros)
    return sum(numeros)

print(sumar(1, 2, 3, 4))
```

Dentro de la función, `numeros` es una tupla.

## **kwargs

Permite recibir argumentos nombrados variables.

```python
def mostrar_datos(**datos):
    for clave, valor in datos.items():
        print(clave, valor)

mostrar_datos(
    nombre="Marco",
    edad=20,
    pais="México"
)
```

Dentro de la función, `datos` es un diccionario.

## Type hints

Permiten documentar los tipos esperados.

```python
def sumar(a: int, b: int) -> int:
    return a + b
```

También puedes utilizar tipos más complejos:

```python
def obtener_nombres() -> list[str]:
    return ["Ana", "Luis"]
```

Las anotaciones no obligan al intérprete a comprobar los tipos automáticamente.

## Docstrings

Son cadenas que documentan funciones, clases y módulos.

```python
def sumar(a, b):
    """
    Suma dos números.

    Args:
        a: Primer número.
        b: Segundo número.

    Returns:
        La suma de ambos números.
    """
    return a + b
```

Puedes consultar la documentación:

```python
help(sumar)
```

---

# 15. 🌍 ÁMBITOS DE VARIABLES

El ámbito determina dónde puede utilizarse un nombre.

Python utiliza la regla LEGB para resolver nombres:

1. Local.
2. Enclosing.
3. Global.
4. Built-in.

## Variables locales

Se crean dentro de una función.

```python
def ejemplo():
    mensaje = "Hola"
    print(mensaje)

ejemplo()
```

Fuera de la función, `mensaje` no está disponible directamente.

## Variables globales

Se definen en el nivel del módulo.

```python
nombre = "Marco"

def saludar():
    print(nombre)

saludar()
```

## global

Permite reasignar una variable global desde una función.

```python
contador = 0

def incrementar():
    global contador
    contador += 1

incrementar()

print(contador)
```

## nonlocal

Permite modificar una variable de una función externa anidada.

```python
def exterior():
    contador = 0

    def interior():
        nonlocal contador
        contador += 1

    interior()

    print(contador)

exterior()
```

---

# 16. 🔄 RECURSIVIDAD

La recursividad ocurre cuando una función se llama a sí misma.

Una función recursiva necesita:

- Caso base: condición que detiene la recursión.
- Caso recursivo: operación que vuelve a llamar a la función.

Ejemplo:

```python
def factorial(n):

    if n <= 1:
        return 1

    return n * factorial(n - 1)

print(factorial(5))
```

Proceso:

```text
factorial(5)
    |
    5 * factorial(4)
            |
            4 * factorial(3)
                    |
                    3 * factorial(2)
                            |
                            2 * factorial(1)
                                    |
                                    1
```

Resultado:

```text
120
```

**Advertencia:** demasiadas llamadas recursivas pueden provocar `RecursionError`.

Para recorridos muy grandes, un bucle puede ser más apropiado.

---

# 17. 📚 ESTRUCTURAS DE DATOS

Una estructura de datos permite organizar información para acceder a ella y modificarla de manera eficiente.

## 17.1 Listas

Son colecciones ordenadas y mutables.

```python
numeros = [10, 20, 30]
```

Acceso:

```python
print(numeros[0])
print(numeros[-1])
```

Modificar:

```python
numeros[0] = 100
```

Agregar:

```python
numeros.append(40)
numeros.insert(0, 5)
numeros.extend([50, 60])
```

Eliminar:

```python
numeros.remove(20)
numeros.pop()
del numeros[0]
```

Ordenar:

```python
numeros.sort()
```

Copiar:

```python
copia = numeros.copy()
```

### Slicing

Permite extraer partes de una secuencia.

```python
numeros = [10, 20, 30, 40, 50]

print(numeros[1:4])
print(numeros[:3])
print(numeros[::2])
print(numeros[::-1])
```

## 17.2 Tuplas

Son secuencias ordenadas e inmutables.

```python
coordenadas = (10, 20)
```

Desempaquetado:

```python
x, y = coordenadas
```

Una tupla puede contener objetos mutables, aunque no se puedan sustituir directamente sus elementos.

## 17.3 Diccionarios

Almacenan pares clave-valor.

```python
usuario = {
    "nombre": "Marco",
    "edad": 20,
    "activo": True
}
```

Acceder:

```python
print(usuario["nombre"])
```

Usar get:

```python
print(usuario.get("email", "No disponible"))
```

Agregar:

```python
usuario["pais"] = "México"
```

Eliminar:

```python
usuario.pop("edad")
```

Recorrer:

```python
for clave, valor in usuario.items():
    print(clave, valor)
```

Las claves deben ser objetos hashables.

## 17.4 Sets

Son conjuntos de elementos únicos.

```python
numeros = {1, 2, 3, 3, 4}
```

Agregar:

```python
numeros.add(5)
```

Operaciones:

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)
print(a & b)
print(a - b)
print(a ^ b)
```

Los conjuntos no garantizan un orden de acceso como las listas.

---

# 18. 📝 CADENAS DE TEXTO

Las cadenas son secuencias inmutables de caracteres Unicode.

```python
texto = "Python es poderoso"
```

Acceso:

```python
print(texto[0])
print(texto[-1])
```

Longitud:

```python
print(len(texto))
```

Métodos:

```python
texto.upper()
texto.lower()
texto.capitalize()
texto.title()
texto.strip()
texto.replace("Python", "C++")
texto.split()
texto.find("es")
texto.startswith("Python")
texto.endswith("poderoso")
```

Unir cadenas:

```python
palabras = ["Python", "es", "genial"]

resultado = " ".join(palabras)

print(resultado)
```

Formatear:

```python
nombre = "Marco"
edad = 20

mensaje = f"Hola {nombre}, edad: {edad}"
```

---

# 19. 🚨 MANEJO DE ERRORES Y EXCEPCIONES

Una excepción es un objeto que representa una situación anormal durante la ejecución.

## try y except

```python
try:
    numero = int(input("Número: "))
    resultado = 10 / numero

except ValueError:
    print("El valor debe ser numérico")

except ZeroDivisionError:
    print("No puedes dividir entre cero")
```

## else

Se ejecuta cuando no ocurre ninguna excepción en el bloque `try`.

```python
try:
    numero = int(input("Número: "))

except ValueError:
    print("Valor inválido")

else:
    print("Número correcto:", numero)
```

## finally

Se ejecuta al salir de la estructura, incluso si ocurrió una excepción.

```python
try:
    archivo = open("datos.txt")

except FileNotFoundError:
    print("Archivo inexistente")

finally:
    print("Operación terminada")
```

## raise

Lanza una excepción manualmente.

```python
edad = -10

if edad < 0:
    raise ValueError("La edad no puede ser negativa")
```

## Excepciones personalizadas

```python
class SaldoInsuficienteError(Exception):
    pass
```

Uso:

```python
saldo = 100
retiro = 200

if retiro > saldo:
    raise SaldoInsuficienteError("Saldo insuficiente")
```

## Errores frecuentes

| Excepción | Significado |
|---|---|
| SyntaxError | Sintaxis incorrecta |
| IndentationError | Indentación incorrecta |
| NameError | Nombre no definido |
| TypeError | Operación incompatible |
| ValueError | Valor inválido |
| IndexError | Índice inexistente |
| KeyError | Clave inexistente |
| AttributeError | Atributo inexistente |
| ImportError | Error de importación |
| FileNotFoundError | Archivo no encontrado |
| ZeroDivisionError | División por cero |
| RecursionError | Recursión excesiva |

---

# 20. 📁 ARCHIVOS Y DIRECTORIOS

Python permite trabajar con archivos de texto, binarios y directorios.

## Escribir un archivo

```python
with open("datos.txt", "w", encoding="utf-8") as archivo:
    archivo.write("Hola desde Python")
```

## Leer

```python
with open("datos.txt", "r", encoding="utf-8") as archivo:
    contenido = archivo.read()

print(contenido)
```

## Leer línea por línea

```python
with open("datos.txt", encoding="utf-8") as archivo:

    for linea in archivo:
        print(linea.strip())
```

## Agregar

```python
with open("datos.txt", "a", encoding="utf-8") as archivo:
    archivo.write("\nNueva línea")
```

## pathlib

Permite manejar rutas de forma orientada a objetos.

```python
from pathlib import Path

ruta = Path("documentos")

ruta.mkdir(exist_ok=True)

archivo = ruta / "datos.txt"

archivo.write_text("Hola", encoding="utf-8")

contenido = archivo.read_text(encoding="utf-8")
```

## Modos de apertura

| Modo | Descripción |
|---|---|
| r | Lectura |
| w | Escritura, sobrescribe |
| a | Agregar |
| x | Crear exclusivamente |
| b | Binario |
| t | Texto |
| + | Lectura y escritura |

La estructura `with` administra correctamente el cierre del archivo.

---

# 21. 📦 MÓDULOS Y PAQUETES

Un módulo es un archivo Python que contiene código reutilizable.

## Crear un módulo

Archivo `operaciones.py`:

```python
def sumar(a, b):
    return a + b

def restar(a, b):
    return a - b
```

Archivo `main.py`:

```python
import operaciones

print(operaciones.sumar(10, 20))
```

## Importaciones

```python
import math

from math import sqrt

import math as matematicas
```

## __name__

Cuando un archivo se ejecuta directamente, su variable `__name__` normalmente contiene `"__main__"`.

```python
def main():
    print("Programa principal")

if __name__ == "__main__":
    main()
```

Esto permite reutilizar un archivo como módulo sin ejecutar automáticamente su programa principal al importarlo.

## Paquetes

Un paquete organiza varios módulos dentro de una estructura de directorios.

```text
proyecto/
|
├── main.py
|
└── operaciones/
    ├── __init__.py
    ├── suma.py
    └── resta.py
```

## Librerías estándar

| Módulo | Función |
|---|---|
| os | Sistema operativo |
| sys | Intérprete |
| math | Matemáticas |
| random | Aleatoriedad |
| datetime | Fechas y horas |
| json | Datos JSON |
| pathlib | Rutas |
| re | Expresiones regulares |
| subprocess | Procesos |
| socket | Redes |
| sqlite3 | Bases de datos |
| logging | Registros |
| argparse | Argumentos de terminal |
| collections | Estructuras adicionales |
| itertools | Iteradores |
| functools | Herramientas funcionales |

---

# 22. 🏗️ PROGRAMACIÓN ORIENTADA A OBJETOS

La POO permite modelar programas mediante objetos que combinan datos y comportamiento.

## Clase

Una clase define la estructura y el comportamiento de determinados objetos.

```python
class Persona:
    pass
```

## Objeto

Un objeto es una instancia de una clase.

```python
usuario = Persona()
```

## Constructor

`__init__` inicializa los atributos de una instancia.

```python
class Persona:

    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

usuario = Persona("Marco", 20)
```

## self

Representa la instancia actual en un método de instancia.

Permite acceder a sus atributos y otros métodos.

```python
class Persona:

    def __init__(self, nombre):
        self.nombre = nombre

    def saludar(self):
        print(f"Hola, soy {self.nombre}")
```

## Atributos de instancia

Pertenecen a cada objeto.

```python
class Persona:

    def __init__(self, nombre):
        self.nombre = nombre
```

## Atributos de clase

Se comparten como atributos definidos en la clase, salvo que una instancia los sobrescriba mediante un atributo propio.

```python
class Persona:

    especie = "Humano"

    def __init__(self, nombre):
        self.nombre = nombre
```

## Métodos de instancia

Reciben `self`.

```python
class Calculadora:

    def sumar(self, a, b):
        return a + b
```

## Métodos de clase

Reciben `cls`.

```python
class Persona:

    especie = "Humano"

    @classmethod
    def obtener_especie(cls):
        return cls.especie
```

## Métodos estáticos

No reciben automáticamente `self` ni `cls`.

```python
class Calculadora:

    @staticmethod
    def sumar(a, b):
        return a + b
```

## Encapsulamiento

Python utiliza convenciones de nombres para comunicar el acceso esperado.

```python
class Cuenta:

    def __init__(self, saldo):
        self.__saldo = saldo

    def consultar(self):
        return self.__saldo
```

Un atributo con doble guion bajo utiliza name mangling. No representa seguridad ni privacidad absoluta.

## Propiedades

Permiten controlar el acceso a atributos.

```python
class Persona:

    def __init__(self, edad):
        self._edad = edad

    @property
    def edad(self):
        return self._edad

    @edad.setter
    def edad(self, valor):
        if valor < 0:
            raise ValueError("Edad inválida")

        self._edad = valor
```

---

# 23. 🧬 HERENCIA Y POLIMORFISMO

## Herencia

Permite crear una clase a partir de otra.

```python
class Animal:

    def hablar(self):
        print("Sonido")

class Perro(Animal):

    def hablar(self):
        print("Guau")

perro = Perro()
perro.hablar()
```

## super()

Permite acceder a métodos de la siguiente clase en el orden de resolución de métodos.

```python
class Animal:

    def __init__(self, nombre):
        self.nombre = nombre

class Perro(Animal):

    def __init__(self, nombre, raza):
        super().__init__(nombre)
        self.raza = raza
```

## Polimorfismo

Permite utilizar diferentes objetos mediante una interfaz común.

```python
class Gato:

    def hablar(self):
        print("Miau")

class Perro:

    def hablar(self):
        print("Guau")

animales = [Gato(), Perro()]

for animal in animales:
    animal.hablar()
```

## Herencia múltiple

Una clase puede heredar de varias clases.

```python
class Volador:

    def volar(self):
        print("Volando")

class Nadador:

    def nadar(self):
        print("Nadando")

class Pato(Volador, Nadador):
    pass
```

## MRO

Method Resolution Order determina el orden en el que Python busca métodos en una jerarquía de herencia.

```python
print(Pato.mro())
```

---

# 24. 🔧 MÉTODOS ESPECIALES

Los métodos especiales permiten definir cómo interactúan los objetos con las operaciones del lenguaje.

| Método | Función |
|---|---|
| __init__ | Inicialización |
| __new__ | Creación del objeto |
| __str__ | Representación legible |
| __repr__ | Representación técnica |
| __len__ | Longitud |
| __eq__ | Igualdad |
| __lt__ | Menor que |
| __add__ | Suma |
| __iter__ | Obtener iterador |
| __next__ | Obtener siguiente elemento |
| __contains__ | Pertenencia |
| __enter__ | Entrada en un context manager |
| __exit__ | Salida de un context manager |

Ejemplo:

```python
class Persona:

    def __init__(self, nombre):
        self.nombre = nombre

    def __str__(self):
        return f"Persona: {self.nombre}"

usuario = Persona("Marco")

print(usuario)
```

---

# 25. 🔄 ITERADORES Y GENERADORES

## Iterable

Es un objeto del que se puede obtener un iterador.

Ejemplos:

- Listas.
- Tuplas.
- Cadenas.
- Diccionarios.
- Conjuntos.

## Iterador

Es un objeto que proporciona elementos uno a uno.

```python
numeros = [10, 20, 30]

iterador = iter(numeros)

print(next(iterador))
print(next(iterador))
print(next(iterador))
```

Cuando no quedan elementos, `next()` produce `StopIteration`.

## Generadores

Son una forma sencilla de crear iteradores.

```python
def numeros():

    yield 10
    yield 20
    yield 30

for numero in numeros():
    print(numero)
```

## yield

Suspende temporalmente la ejecución de la función y entrega un valor.

Cuando se solicita el siguiente valor, la función continúa desde donde quedó.

## Ventaja

Permiten procesar secuencias grandes sin tener que almacenar todos los resultados simultáneamente.

---

# 26. 🎭 DECORADORES

Un decorador es una función que recibe otra función y devuelve una función modificada o envuelta.

Ejemplo:

```python
from functools import wraps

def registrar(funcion):

    @wraps(funcion)
    def wrapper(*args, **kwargs):

        print("Ejecutando función")

        resultado = funcion(*args, **kwargs)

        print("Función terminada")

        return resultado

    return wrapper

@registrar
def saludar(nombre):
    print(f"Hola {nombre}")

saludar("Marco")
```

## ¿Qué hace @?

Es una sintaxis especial para aplicar un decorador.

La expresión:

```python
@registrar
def saludar():
    pass
```

Es conceptualmente equivalente a:

```python
def saludar():
    pass

saludar = registrar(saludar)
```

---

# 27. ⚡ COMPRENSIONES

Permiten construir estructuras de datos de forma compacta.

## List comprehension

```python
cuadrados = [x ** 2 for x in range(10)]
```

## Con condiciones

```python
pares = [
    x for x in range(20)
    if x % 2 == 0
]
```

## Set comprehension

```python
valores = {x for x in range(10)}
```

## Dictionary comprehension

```python
cuadrados = {
    x: x ** 2
    for x in range(10)
}
```

## Generator expression

```python
numeros = (x ** 2 for x in range(10))
```

Las comprensiones son útiles, pero no conviene hacerlas tan complejas que pierdan legibilidad.

---

# 28. 🧮 PROGRAMACIÓN FUNCIONAL

Es un paradigma que utiliza funciones como herramientas principales de composición y transformación.

Conceptos importantes:

- Funciones de primera clase.
- Funciones de orden superior.
- Funciones puras.
- Inmutabilidad.
- Composición.
- map.
- filter.
- reduce.

## Funciones de primera clase

Las funciones pueden asignarse a variables y pasarse como argumentos.

```python
def saludar():
    print("Hola")

funcion = saludar

funcion()
```

## map()

Transforma cada elemento de un iterable.

```python
numeros = [1, 2, 3]

resultado = list(map(lambda x: x * 2, numeros))
```

## filter()

Filtra elementos mediante una condición.

```python
numeros = [1, 2, 3, 4, 5]

pares = list(filter(lambda x: x % 2 == 0, numeros))
```

## reduce()

Combina elementos progresivamente.

```python
from functools import reduce

numeros = [1, 2, 3, 4]

resultado = reduce(lambda a, b: a + b, numeros)
```

---

# 29. 🔍 EXPRESIONES REGULARES

Las expresiones regulares permiten buscar y validar patrones en cadenas.

Se utilizan mediante el módulo `re`.

```python
import re

texto = "Mi número es 12345"

resultado = re.search(r"\d+", texto)

if resultado:
    print(resultado.group())
```

Patrones comunes:

| Patrón | Significado |
|---|---|
| \d | Dígito |
| \D | No dígito |
| \w | Carácter de palabra |
| \W | No carácter de palabra |
| \s | Espacio |
| \S | No espacio |
| . | Cualquier carácter excepto salto de línea por defecto |
| ^ | Inicio |
| $ | Final |
| * | Cero o más |
| + | Uno o más |
| ? | Cero o uno |

Otros métodos:

```python
re.search()
re.match()
re.fullmatch()
re.findall()
re.finditer()
re.sub()
re.split()
```

---

# 30. 🧠 MEMORIA Y GESTIÓN DE RECURSOS

## Recolección de basura

Python administra automáticamente la memoria de los objetos.

En CPython se utiliza principalmente el conteo de referencias y un recolector para determinados ciclos de referencias.

```python
import gc

gc.collect()
```

## Stack y heap

Es útil conocer estos conceptos, pero no debes imaginar que Python tiene exactamente el mismo modelo de memoria que C.

- Stack: estructura utilizada para gestionar llamadas y marcos de ejecución.
- Heap: zona donde se gestionan objetos dinámicos.
- Referencias: permiten acceder a los objetos.
- Garbage Collector: administra la eliminación de objetos que ya no son necesarios.

En CPython los marcos de ejecución y los objetos tienen detalles internos propios. No todos los objetos y referencias se deben interpretar como simples variables de C.

## Administradores de contexto

`with` permite administrar recursos de forma segura.

```python
with open("datos.txt", encoding="utf-8") as archivo:
    contenido = archivo.read()
```

El archivo se cierra al salir del bloque.

---

# 31. ⚙️ CONCURRENCIA Y PARALELISMO

## Concurrencia

Consiste en gestionar varias tareas durante periodos de tiempo que pueden solaparse.

## Paralelismo

Consiste en ejecutar tareas simultáneamente en distintos recursos de procesamiento.

## threading

Permite trabajar con hilos.

```python
import threading

def tarea():
    print("Ejecutando hilo")

hilo = threading.Thread(target=tarea)

hilo.start()
hilo.join()
```

## multiprocessing

Permite utilizar procesos separados.

```python
from multiprocessing import Process

def tarea():
    print("Proceso ejecutado")

if __name__ == "__main__":
    proceso = Process(target=tarea)

    proceso.start()
    proceso.join()
```

## Diferencias

| Tecnología | Uso habitual |
|---|---|
| threading | Operaciones de entrada/salida |
| multiprocessing | Trabajo intensivo de CPU |
| asyncio | Entrada/salida asíncrona |

En CPython tradicional, el GIL limita la ejecución simultánea de bytecode Python en varios hilos dentro de un mismo intérprete. Existen versiones y configuraciones de CPython con ejecución sin GIL experimental o disponible según la versión.

---

# 32. 🌐 PROGRAMACIÓN ASÍNCRONA

Permite escribir código que espera operaciones sin bloquear innecesariamente todo el flujo de ejecución.

## async

Define una función asíncrona.

## await

Espera el resultado de una operación awaitable.

Ejemplo:

```python
import asyncio

async def tarea(nombre):
    print(f"Iniciando {nombre}")

    await asyncio.sleep(2)

    print(f"Finalizando {nombre}")

async def main():

    await asyncio.gather(
        tarea("A"),
        tarea("B"),
        tarea("C")
    )

asyncio.run(main())
```

Las tres tareas pueden avanzar durante el tiempo de espera.

**Importante:** `asyncio` es especialmente útil para operaciones de entrada/salida. No convierte automáticamente un cálculo pesado en un cálculo paralelo.

---

# 33. 🗄️ BASES DE DATOS

Python permite conectarse a diferentes sistemas de bases de datos.

## SQLite

Es una base de datos integrada que no necesita un servidor independiente.

```python
import sqlite3

conexion = sqlite3.connect("usuarios.db")

cursor = conexion.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS usuarios (
    id INTEGER PRIMARY KEY,
    nombre TEXT,
    edad INTEGER
)
""")

conexion.commit()
conexion.close()
```

## Insertar datos

```python
import sqlite3

conexion = sqlite3.connect("usuarios.db")

conexion.execute(
    "INSERT INTO usuarios (nombre, edad) VALUES (?, ?)",
    ("Marco", 20)
)

conexion.commit()
conexion.close()
```

## Consultar

```python
import sqlite3

conexion = sqlite3.connect("usuarios.db")

cursor = conexion.execute(
    "SELECT * FROM usuarios"
)

for fila in cursor:
    print(fila)

conexion.close()
```

**Advertencia de seguridad:** utiliza consultas parametrizadas. No construyas consultas SQL concatenando directamente datos introducidos por usuarios.

---

# 34. 🌍 DESARROLLO WEB Y APIs

Python puede utilizarse para construir servidores web y APIs.

## Frameworks

| Framework | Uso |
|---|---|
| Django | Aplicaciones web completas |
| Flask | Aplicaciones web ligeras |
| FastAPI | APIs modernas |
| Starlette | Aplicaciones ASGI |
| Pyramid | Aplicaciones web flexibles |

## Ejemplo con Flask

Instalación:

```bash
python -m pip install flask
```

Código:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def inicio():
    return "Hola desde Python"

if __name__ == "__main__":
    app.run(debug=True)
```

## Ejemplo con FastAPI

Instalación:

```bash
python -m pip install fastapi uvicorn
```

Código:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def inicio():
    return {"mensaje": "Hola Python"}
```

Ejecutar:

```bash
uvicorn main:app --reload
```

---

# 35. 🧪 PRUEBAS Y DEPURACIÓN

Las pruebas permiten comprobar que el programa funciona correctamente.

## assert

Comprueba una condición.

```python
def sumar(a, b):
    return a + b

assert sumar(2, 3) == 5
```

Las instrucciones `assert` son útiles para depuración y pruebas internas, pero no deben utilizarse para validar datos de entrada en producción, porque pueden desactivarse con optimizaciones.

## unittest

Biblioteca estándar para pruebas.

```python
import unittest

def sumar(a, b):
    return a + b

class TestCalculadora(unittest.TestCase):

    def test_suma(self):
        self.assertEqual(sumar(2, 3), 5)

if __name__ == "__main__":
    unittest.main()
```

## pytest

Framework de pruebas externo.

```bash
python -m pip install pytest
```

## pdb

Depurador incluido en Python.

```python
import pdb

pdb.set_trace()
```

Permite inspeccionar variables y avanzar por el programa paso a paso.

---

# 36. 🔐 SEGURIDAD EN PYTHON

Buenas prácticas:

- Nunca guardar contraseñas directamente en el código.
- No ejecutar código desconocido con `eval()`.
- Evitar `pickle` con datos no confiables.
- Validar los datos recibidos.
- Utilizar consultas SQL parametrizadas.
- Mantener las dependencias actualizadas.
- No publicar claves API.
- Utilizar variables de entorno para secretos.
- Evitar ejecutar comandos del sistema con datos no confiables.

## Variables de entorno

```python
import os

api_key = os.getenv("API_KEY")
```

## Advertencia sobre eval

```python
eval("2 + 2")
```

Puede ejecutar expresiones Python arbitrarias. No utilices datos de usuarios directamente en `eval()`.

---

# 37. 🚀 RENDIMIENTO Y OPTIMIZACIÓN

No siempre es necesario optimizar todo el código.

Primero debes identificar qué parte es lenta.

## timeit

Permite medir el tiempo de ejecución.

```python
import timeit

tiempo = timeit.timeit(
    "sum(range(1000))",
    number=10000
)

print(tiempo)
```

## cProfile

Permite analizar dónde se consume tiempo.

```bash
python -m cProfile main.py
```

## Complejidad algorítmica

La notación Big O describe cómo crece el costo de un algoritmo.

| Complejidad | Ejemplo |
|---|---|
| O(1) | Acceso promedio a una posición de lista |
| O(log n) | Búsqueda binaria |
| O(n) | Recorrido lineal |
| O(n log n) | Muchos algoritmos de ordenamiento |
| O(n²) | Dos bucles anidados sobre n elementos |

Ejemplo O(n):

```python
def buscar(lista, objetivo):

    for elemento in lista:
        if elemento == objetivo:
            return True

    return False
```

---

# 38. 📐 BUENAS PRÁCTICAS Y PEP 8

PEP 8 es la guía de estilo oficial más conocida para escribir código Python.

## Nombres de variables

```python
nombre_usuario = "Marco"
```

## Funciones

```python
def calcular_promedio():
    pass
```

## Clases

```python
class CalculadoraCientifica:
    pass
```

## Constantes

```python
VELOCIDAD_MAXIMA = 100
```

## Comentarios

```python
# Este código calcula el promedio

promedio = (10 + 20 + 30) / 3
```

## Docstrings

```python
def calcular_area(base, altura):
    """Calcula el área de un rectángulo."""
    return base * altura
```

## Organización

Evita escribir todo el programa en un único bloque enorme.

Una estructura habitual:

```text
proyecto/
|
├── main.py
├── config.py
├── requirements.txt
|
├── src/
|   ├── __init__.py
|   └── operaciones.py
|
└── tests/
    └── test_operaciones.py
```

---

# 39. 💀 ERRORES COMUNES

| Error | Causa |
|---|---|
| SyntaxError | Sintaxis incorrecta |
| IndentationError | Indentación incorrecta |
| NameError | Nombre inexistente |
| TypeError | Tipo incompatible |
| ValueError | Valor incorrecto |
| IndexError | Índice inexistente |
| KeyError | Clave inexistente |
| AttributeError | Atributo inexistente |
| ImportError | Problema de importación |
| ModuleNotFoundError | Módulo no encontrado |
| ZeroDivisionError | División por cero |
| FileNotFoundError | Archivo no encontrado |
| RecursionError | Recursividad excesiva |
| MemoryError | No hay memoria suficiente |

---

# 40. 🎯 EJERCICIOS PRÁCTICOS

## 🟢 Nivel principiante

- [ ] Mostrar Hola Mundo.
- [ ] Crear variables de diferentes tipos.
- [ ] Utilizar operadores aritméticos.
- [ ] Crear una calculadora.
- [ ] Comprobar si un número es par.
- [ ] Calcular el promedio de tres notas.
- [ ] Crear un conversor de temperatura.
- [ ] Utilizar if, elif y else.
- [ ] Crear un contador con while.
- [ ] Mostrar tablas de multiplicar.

## 🟡 Nivel intermedio

- [ ] Crear funciones con parámetros.
- [ ] Crear funciones con return.
- [ ] Utilizar *args y **kwargs.
- [ ] Crear un gestor de listas.
- [ ] Crear un sistema de inventario.
- [ ] Leer y escribir archivos.
- [ ] Utilizar diccionarios.
- [ ] Crear un sistema de usuarios.
- [ ] Crear módulos propios.
- [ ] Manejar excepciones.
- [ ] Crear clases y objetos.
- [ ] Trabajar con SQLite.

## 🔴 Nivel avanzado

- [ ] Crear un decorador.
- [ ] Crear un generador.
- [ ] Implementar iteradores.
- [ ] Crear una API REST.
- [ ] Crear una aplicación asíncrona.
- [ ] Utilizar multiprocessing.
- [ ] Crear pruebas automatizadas.
- [ ] Analizar rendimiento.
- [ ] Diseñar una aplicación modular.
- [ ] Crear un proyecto completo.

---

# 📚 RECURSOS OFICIALES

- [Python Documentation](https://docs.python.org/3/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Language Reference](https://docs.python.org/3/reference/)
- [PEP 8](https://peps.python.org/pep-0008/)
- [Python Package Index](https://pypi.org/)
- [Real Python](https://realpython.com/)

---

<div align="center">

## 🐍 KEEP CODING. KEEP LEARNING.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:306998,50:FFD43B,100:050014&height=120&section=footer"/>

**PYTHON COMPLETE EDUCATIONAL DOCUMENTATION**

`[ SYSTEM STATUS: LEARNING MODE ]`

</div>
