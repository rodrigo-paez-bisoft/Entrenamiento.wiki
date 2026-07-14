# Scope
El scope en programación es el ámbito o región del código donde una variable, función o dato es accesible y puede ser utilizado.
Definición y concepto.

En informática, el scope (también llamado ámbito) determina dónde y durante cuánto tiempo una variable o función puede ser accedida dentro de un programa. Comprender el scope es fundamental para evitar errores, conflictos de nombres y problemas de memoria, además de facilitar la depuración y el mantenimiento del código.


1. Scope global:
Las variables declaradas fuera de cualquier función o bloque son globales, lo que significa que pueden ser accedidas desde cualquier parte del programa y su duración coincide con la ejecución completa del mismo 

2. Scope local:
Las variables declaradas dentro de una función, método o bloque de código son locales y solo existen dentro de ese bloque. Al finalizar el bloque, la variable se destruye y no puede ser utilizada fuera de él 

3. Scope de parámetros:
Los parámetros de una función también tienen un scope limitado a la función en la que se definen, funcionando como variables locales 

4. Scope lexicográfico (estático) y dinámico:

* Lexicográfico o estático: El alcance se determina en tiempo de compilación según la estructura del código.
* Dinámico: El alcance se determina en tiempo de ejecución, dependiendo del flujo del programa 

Importancia del scope
* Evita conflictos de nombres: Diferentes variables pueden tener el mismo nombre si están en scopes distintos.
* Optimiza memoria: Las variables locales se destruyen al salir del bloque, liberando recursos.
* Facilita la depuración: Permite identificar rápidamente dónde se puede acceder a cada variable.
* Mejora la mantenibilidad del código: Ayuda a organizar y estructurar el programa de manera clara 


# Clases abstractas vs Interfaces

Las clases abstractas y las interfaces son mecanismos de abstracción en la Programación Orientada a Objetos (POO), pero difieren en su propósito y capacidad de compartir estado. 

Herencia y Relación Semántica Una clase solo puede extender una sola clase abstracta (herencia simple), estableciendo una relación "es un" (identidad jerárquica).  En cambio, una clase puede implementar múltiples interfaces, definiendo una relación "puede hacer" (capacidad o comportamiento transversal), lo que permite esquivar la limitación de herencia múltiple. 

Implementación y Estado Las clases abstractas pueden contener métodos concretos (con cuerpo) y atributos de instancia (variables con estado), permitiendo compartir código común y datos entre subclases relacionadas.  Las interfaces, tradicionalmente, solo declaran métodos abstractos y permiten constantes (public static final), actuando como un contrato puro sin estado; aunque desde Java 8 permiten métodos default y static, siguen careciendo de constructores y atributos de instancia no finales. 

Cuándo usar cada una

Usa una clase abstracta cuando necesites compartir código o estado entre clases estrechamente relacionadas (ej.  Animal -> Perro).
Usa una interfaz cuando necesites definir un contrato para clases no relacionadas que compartan una habilidad específica (ej.  Volador, Imprimible).

| Característica | Clase Abstracta | Interfaz |
| :--- | :--- | :--- |
| **Herencia** | Simple (una sola clase base) | Múltiple (varias interfaces) |
| **Relación** | "Es un" (Identidad) | "Puede hacer" (Comportamiento) |
| **Métodos** | Abstractos y concretos | Abstractos (y `default`/`static` en Java 8+) |
| **Atributos** | Variables de instancia (estado) | Solo constantes (`static final`) |
| **Constructores** | Sí | No |

# Expresiones Lambda

En programación, una expresión lambda (también llamada función lambda, función literal o función anónima) es una subrutina definida que no está enlazada a un identificador (nombre).  Fue originada por el trabajo de Alonzo Church en su cálculo lambda de 1936. 

Su principal utilidad radica en:

* Concisión: Permiten definir funciones breves y temporales sin la sobrecarga de una declaración completa (def en Python, por ejemplo), ideales para usar una sola vez o en contextos específicos. 

* Funciones de orden superior: Son frecuentemente pasadas como argumentos a otras funciones (como map, filter o reduce) o utilizadas como callbacks y manejadores de eventos. 

* Clausuras (Closures): Permiten acceder a variables de ámbitos externos, guardando el estado léxico en el momento de su creación. 
La sintaxis varía por lenguaje (ej. lambda x: x*2 en Python, x -> x*2 en Java/Kotlin, o (x) => x*2 en C#), pero todas comparten la característica de ser valores de primera clase que pueden ser asignados, pasados y ejecutados como cualquier otro objeto. 
