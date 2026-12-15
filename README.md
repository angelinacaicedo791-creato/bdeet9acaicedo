Trabajo teórico nro 2
1. ¿Qué es una lista en programación?
2. ¿Cómo se accede a un elemento específico dentro de una lista?
3. ¿Cuál es la diferencia entre una lista y una tupla?
4. ¿Qué operaciones básicas se pueden realizar sobre una lista?
5. ¿Qué es un diccionario en programación?
6. ¿Qué diferencia existe entre una lista y un diccionario?
7. ¿Qué son las claves y los valores dentro de un diccionario?
8. ¿Cómo se agrega un nuevo elemento a un diccionario?
9. ¿Qué sucede si se intenta acceder a una clave que no existe en un diccionario?
10. ¿En qué situaciones conviene usar una lista y en cuáles un diccionario?

    

1. ¿Qué es una lista en programación?
Una lista es una estructura de datos lineal y ordenada que almacena una colección de elementos ,que pueden ser del mismo tipo o de distintos tipos, según el lenguaje, como en Python. Mantiene el orden de inserción, permite elementos duplicados y, por lo general, es mutable su contenido puede modificarse después de crearse.

2. ¿Cómo se accede a un elemento específico dentro de una lista?
Se accede mediante su índice ,posición entre corchetes, por ejemplo lista[i]. En la mayoría de los lenguajes modernos ,como Python, JavaScript, C o Java, la indexación comienza en 0 para el primer elemento. En lenguajes como Python también se admiten índices negativos para contar desde el final

3. ¿Cuál es la diferencia entre una lista y una tupla?
La diferencia principal es la mutabilidad:

Lista: es mutable; puedes agregar, modificar o eliminar elementos una vez creada (en Python se escribe con corchetes [1, 2, 3]).

Tupla: es inmutable; una vez definida, sus elementos no pueden cambiarse, agregarse ni eliminarse (en Python se escribe con paréntesis 1, 2, 3 . Además, las tuplas suelen ser ligeramente más ligeras y seguras para datos fijos o como claves de diccionarios ,si contienen elementos inmutables.

4. ¿Qué operaciones básicas se pueden realizar sobre una lista?
Acceso y lectura: consultar elementos por índice, recorrerla (for) o verificar pertenencia (in).

Inserción: agregar al final (append), insertar en una posición específica (insert) o concatenar otra lista (extend / +).

Modificación: reasignar el valor de un índice, lista[0] = "nuevo".

Eliminación: quitar por valor (remove), por índice y devolviendo el valor (pop), o vaciarla (clear).

Consultas y ordenamiento: obtener longitud (len), contar ocurrencias (count), buscar posición (index), ordenar (sort / sorted) o invertir (reverse).

5. ¿Qué es un diccionario en programación?
Un diccionario ,también llamado mapa, arreglo asociativo o tabla hash según el lenguaje es una estructura de datos que almacena información en pares clave–valor ,clave: valor. Permite recuperar un valor rápidamente a partir de su clave única en lugar de depender de una posición numérica.

6. ¿Qué diferencia existe entre una lista y un diccionario?
Forma de acceso: una lista accede a sus datos por posición/índice numérico 0, 1, 2 . un diccionario accede mediante una clave descriptiva o identificado.

Estructura interna: la lista es una secuencia ordenada de elementos individuales; el diccionario asocia cada clave con un valor.

Claves: en un diccionario las claves son únicas q no se repiten y suelen requerir ser inmutables/hasheables ,como cadenas, números o tuplas inmutables.

7. ¿Qué son las claves y los valores dentro de un diccionario?
Clave (key): es el identificador único dentro del diccionario que sirve para buscar, actualizar o eliminar un dato asociado.

Valor (value): es la información o dato guardado bajo esa clave. Puede ser de cualquier tipo número, texto, booleano, lista, otro diccionario, función, etc. y puede repetirse entre distintas claves.

8. ¿Cómo se agrega un nuevo elemento a un diccionario?
Asignando un valor a una clave nueva mediante corchetes:
diccionario["nueva_clave"] = "nuevo_valor"

También se puede usar el método update({"otra_clave": "valor"}) o setdefault() si deseas asignarlo solo si la clave aún no existe. Si la clave ya existía, la asignación directa sobrescribirá su valor anterior.

9. ¿Qué sucede si se intenta acceder a una clave que no existe en un diccionario?
Con indexación directa diccionario["clave_inexistente"], se produce un error en tiempo de ejecución KeyError en Python.

Para evitar el error, se suele usar diccionario.get,"clave_inexistente", valor_por_defecto, que devuelve None ,o el valor por defecto indicado sin interrumpir el programa, o comprobar primero con "clave" in diccionario.

10. ¿En qué situaciones conviene usar una lista y en cuáles un diccionario?
Conviene usar una lista cuando:

El orden de los elementos es importante ,por ejemplo, una fila, historial cronológico, secuencia de pasos o ítems de un carrito.

Necesitas recorrer elementos en orden, ordenarlos o permitir duplicados.

Los datos son homogéneos o se identifican naturalmente por su posición.

Conviene usar un diccionario cuando:

Necesitas búsquedas rápidas por un identificador o nombre ,por ejemplo, datos de un usuario por id o legajo, configuración, conteo de frecuencias o caché.

Cada dato tiene un significado o etiqueta asociada ,como los campos de un registro: {"nombre": "Ana", "edad": 25}
