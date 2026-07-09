Los patrones de diseño son soluciones reutilizables y estandarizadas para problemas comunes en el desarrollo de software. Ayudan a crear código más limpio, escalable y mantenible. Se dividen principalmente en tres categorías: creacionales, estructurales y de comportamiento.

Aquí tienes la guía rápida para dominar estos 5 patrones esenciales, su propósito y cuándo usarlos.

### Resumen de Patrones

| Patrón | Tipo | Propósito Principal |
| :--- | :--- | :--- |
| **Singleton** | Creacional | Garantizar una única instancia global de una clase. |
| **Factory** | Creacional | Crear objetos sin exponer la lógica de instanciación al cliente. |
| **Strategy** | Comportamiento | Intercambiar algoritmos o comportamientos en tiempo de ejecución. |
| **Repository** | Arquitectura / Datos | Abstraer el acceso a datos ocultando el origen de la fuente. |
| **Builder** | Creacional | Construir objetos complejos paso a paso de forma limpia. |

---

### Detalles de Cada Patrón

#### 1. Singleton
* **Cuándo usarlo:** Cuando necesitas controlar estrictamente un recurso compartido.
* **Casos de uso:** Conexiones a bases de datos, gestores de configuración, sistemas de logs.
* **Ventaja:** Ahorra memoria al evitar duplicar instancias costosas.

#### 2. Factory (Factory Method)
* **Cuándo usarlo:** Cuando tu código no sabe de antemano el tipo exacto de objeto que necesitará.
* **Casos de uso:** Sistemas de notificaciones (elegir SMS, Email o Push) o generadores de reportes (PDF, Excel).
* **Ventaja:** Desacopla el código cliente de las clases concretas.

#### 3. Strategy
* **Cuándo usarlo:** Cuando tienes múltiples formas de hacer una tarea y quieres elegir una dinámicamente.
* **Casos de uso:** Pasarelas de pago (Stripe, PayPal), métodos de ordenamiento o cálculo de impuestos por país.
* **Ventaja:** Evita condicionales complejos (`if/else` o `switch`) interminables.

#### 4. Repository
* **Cuándo usarlo:** Para separar la lógica de negocio de la lógica de acceso a datos.
* **Casos de uso:** Aplicaciones que leen de bases de datos SQL, NoSQL o APIs externas.
* **Ventaja:** Permite cambiar la base de datos o hacer pruebas unitarias (Mocking) fácilmente.

#### 5. Builder
* **Cuándo usarlo:** Cuando un objeto requiere demasiados parámetros en su constructor o tiene variantes complejas.
* **Casos de uso:** Creación de peticiones HTTP complejas o configuradores de productos (ej. armar una pizza o un auto).
* **Ventaja:** Código de creación legible mediante encadenamiento de métodos (`.setX().setY()`).

# Inyección de dependencias

La inyección de dependencias es una técnica esencial en el desarrollo de software moderno que facilita la gestión de dependencias software y promueve una arquitectura limpia y escalable. En el ámbito de la programación orientada objetos, esta técnica permite desacoplar los componentes, mejorando la mantenibilidad y la reutilización del código.

El principio fundamental de la inyección de dependencias radica en delegar la creación y gestión de los objetos que una clase necesita para funcionar, evitando que la propia clase se encargue de instanciarlos. Esto se traduce en una estructura modular aplicaciones que facilita la evolución y el mantenimiento del sistema.

Herramientas como Maven, Gradle, npm, entre otras, son ejemplos de gestores que automatizan la gestión de dependencias software, permitiendo integrar componentes externos sin comprometer la estabilidad del proyecto. La correcta implementación de la inyección de dependencias es clave para construir aplicaciones robustas y escalables.
