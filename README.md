Ejercicio práctico: “Gestión de datos de estudiantes”
1.. EJERCICIOS INTRODUCTORIOS::
¿Qué es un tipo de dato?
¿Qué significa que un lenguaje sea dinámicamente tipado o estáticamente tipado?
¿Cuáles son sus pros y sus contras?
¿Qué significa que un lenguaje sea fuertemente tipado o débilmente tipado? ¿Cuáles son
sus pros y sus contras?
¿Qué quiere decir que un programa sea interpretado o compilado?


1. Ejercicios introductorios
¿Qué es un tipo de dato?
Es una clasificación que le indica al lenguaje de programación (y al compilador o intérprete) qué clase de valores puede almacenar una variable o expresión (por ejemplo, enteros, decimales, texto o booleanos), cuánta memoria ocupa en bytes y qué operaciones son válidas sobre ella (por ejemplo, sumar dos números o concatenar cadenas).

Tipado dinámicamente tipado vs. estáticamente tipado
Estáticamente tipado: El tipo de cada variable se conoce y verifica en tiempo de compilación (antes de ejecutar el programa). Normalmente se declara explícitamente (ej. int edad = 20; en C o Java).

Pros: Detecta errores de tipos antes de ejecutar, mejor rendimiento y optimización, autocompletado y documentación implícita más clara en código grande.

Contras: Sintaxis más verbosa y menos flexibilidad inmediata para cambiar el tipo de una variable.

Dinámicamente tipado: El tipo se asocia al valor y se verifica en tiempo de ejecución (ej. edad = 20 y luego edad = "veinte" en Python).

Pros: Código más ágil y conciso para escribir/prototipar, mayor flexibilidad en estructuras genéricas.

Contras: Los errores de tipo pueden aparecer tarde durante la ejecución (a veces en rutas de código poco probadas) y suele haber mayor sobrecarga en tiempo de ejecución.

Fuertemente tipado vs. débilmente tipado
Fuertemente tipado: El lenguaje impone reglas estrictas sobre los tipos y evita conversiones implícitas automáticas que pierdan información o no tengan sentido (por ejemplo, sumar un int y un str sin conversión explícita lanza error).

Pros: Menos bugs silenciosos o corrupciones de datos inesperadas.

Contras: Requiere conversiones explícitas (casting, int(), Integer.parseInt(), etc.) con mayor frecuencia.

Débilmente tipado: El lenguaje realiza conversiones implícitas automáticas con frecuencia para que una operación proceda (por ejemplo, concatenar o coercionar números y cadenas según el contexto).

Pros: Menos código explícito de conversión en ciertos casos sencillos.

Contras: Puede producir resultados sorpresivos o difíciles de depurar (p. ej., concatenar en vez de sumar o perder decimales/signo sin aviso).

Programa interpretado vs. compilado
Compilado: El código fuente es traducido previamente por un compilador a código máquina (o binario nativo para una arquitectura/SO) antes de ejecutarse. Suele ejecutarse más rápido y mostrar errores de compilación de antemano, pero requiere recompilar al cambiar el código.

Interpretado: Un intérprete lee, analiza y ejecuta las instrucciones del código fuente (o bytecode intermedio, según el lenguaje/implementación) durante la ejecución. Facilita pruebas rápidas y portabilidad del script, aunque suele tener mayor sobrecarga de ejecución. (Nota: muchos lenguajes modernos combinan ambos enfoques, como bytecode + máquina virtual/JIT en Java o bytecode en Python).
