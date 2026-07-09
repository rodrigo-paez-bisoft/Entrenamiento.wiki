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

# Transient
Transient genera una nueva instancia cada vez que el servicio es solicitado. Es apropiado para componentes livianos, sin estado y que no requieren persistencia entre llamadas.

Ejemplo: Calcular la prima de riesgo y el total de la cotización cada vez que un cliente lo solicite. Para este ejemplo consideremos la siguiente fórmula para calcular la prima de riesgo y la cotización:

```
CostoTotalContrato = ValorArriendo * Meses
PrimaRiesgo = CostoTotalContrato * FactorRiesgo / 100
TotalCotizacion = CostoTotalContrato + PrimaRiesgo
```

Donde:

* ValorArriendo: Refleja el costo base de la renta por mes.
* Meses: Duración del contrato.
* FactorRiesgo: Coeficiente variable que ajusta el precio según condiciones como historial del cliente o ubicación.
* PrimaRiesgo: Representa el costo adicional que se cobra por asumir el riesgo.


# Pipeline

Un pipeline (o tubería) en desarrollo de software es una serie automatizada de etapas que gestiona el ciclo de vida del código, desde su escritura hasta su despliegue en producción, optimizando la eficiencia y reduciendo errores humanos. 

Estos flujos de trabajo se alinean principalmente con las prácticas de Integración Continua (CI) y Entrega/Despliegue Continuo (CD), permitiendo que los cambios de código pasen automáticamente por procesos críticos como:

Compilación y Construcción: Transformación del código fuente en ejecutables o artefactos. 
Ejecución de Pruebas: Verificación automática mediante pruebas unitarias, de integración y de aceptación. 
Despliegue: Liberación del software en entornos de desarrollo, staging o producción. 
La implementación de pipelines agiliza la entrega de software, garantiza la consistencia del proceso y permite una detección temprana de errores, facilitando iteraciones rápidas y seguras. 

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