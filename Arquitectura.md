# Domain‐Driven Design (DDD)
Domain-Driven Design (DDD) es un enfoque de desarrollo de software que prioriza la lógica de negocio. En lugar de centrarse primero en la base de datos o la infraestructura, DDD modela el código basándose en el dominio real (el entorno, las reglas y los procesos de la empresa)

![](https://media.licdn.com/dms/image/v2/C4E12AQHhFEO0-mEM7Q/article-cover_image-shrink_600_2000/article-cover_image-shrink_600_2000/0/1648363285613?e=2147483647&v=beta&t=SU7-LCU94Myf5zreJ18kck5zGF-4HcKxW4A-rmtt1rI)

## Los componentes principales 

* **Lenguaje Ubicuo:** Es el pilar de DDD. Consiste en utilizar un vocabulario común entre los expertos del negocio y los desarrolladores para evitar malentendidos. Los términos utilizados en las juntas se reflejan exactamente en el código (clases, métodos, variables).

* **Separación de Capas:** DDD suele combinarse con enfoques como la Arquitectura Hexagonal o Clean Architecture. Las reglas de negocio permanecen independientes de la base de datos o frameworks, lo que facilita las pruebas y el mantenimiento a largo plazo.

* **Entidades y Value Objects:** En el núcleo del software, se definen los objetos que representan las reglas de la empresa. Por ejemplo, en un sistema de entregas, un "Camión" puede ser una Entidad (tiene un ID único que cambia de estado) y una "Dirección" puede ser un Value Object (se identifica por sus atributos, como calle y código postal).

* Capas del Dominio: En la arquitectura, el dominio actúa como el núcleo de la aplicación; contiene toda la lógica empresarial y no depende de las capas externas como la infraestructura o la base de datos.


# SOLID
Los principios SOLID son cinco reglas de diseño de software creadas para hacer que los programas sean más legibles, flexibles y fáciles de mantener. Son fundamentales en la Programación Orientada a Objetos (POO) y ayudan a evitar el código espagueti y el acoplamiento excesivo.
![](https://anahisalgado.com/wp-content/uploads/2022/07/image-12-1024x645.png)

* S (Single Responsibility Principle - Principio de Responsabilidad Única): Una clase debe tener una y solo una razón para cambiar. Esto significa que cada clase debe realizar una tarea específica.
* O (Open/Closed Principle - Principio de Abierto/Cerrado): Las entidades de software deben estar abiertas a la extensión, pero cerradas a la modificación. Debes poder añadir nuevas funcionalidades sin cambiar el código existente.
* L (Liskov Substitution Principle - Principio de Sustitución de Liskov): Los objetos de un programa deben ser reemplazables por instancias de sus subtipos sin alterar la integridad del programa. Las clases hijas deben comportarse de manera coherente con la clase padre.
* I (Interface Segregation Principle - Principio de Segregación de Interfaces): Es mejor tener muchas interfaces específicas para cada cliente que una interfaz de propósito general. Ninguna clase debe verse obligada a depender de métodos que no utiliza.
* D (Dependency Inversion Principle - Principio de Inversión de Dependencias): Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones (interfaces), y las abstracciones no deben depender de los detalles.

![](https://old.netmentor.es/Imagen/04322e39-b280-49b3-9b1b-7fe17e78a4fc.jpg)

# dry (don't repeat yourself)

El principio de programación DRY (Don't Repeat Yourself) es una directriz de desarrollo de software que establece que "cada pieza de conocimiento debe tener una representación única, no ambigua y autoritaria dentro de un sistema".  Fue popularizado por Andy Hunt y Dave Thomas en el libro The Pragmatic Programmer. 

El objetivo principal es reducir la redundancia duplicando lógica, patrones o procesos, reemplazándolos con abstracciones reutilizables o automatización. Al adherirse a este principio, los desarrolladores logran:

* Mayor mantenibilidad: Los cambios se realizan en un solo lugar, propagándose automáticamente. 
* Reducción de errores: Se minimiza el riesgo de inconsistencias y "bugs" derivados de actualizaciones parciales. 
* Código más limpio: Se elimina la duplicación innecesaria, facilitando la lectura y comprensión del sistema. 


# KISS 

(acrónimo de Keep It Simple, Stupid, que se traduce como "Mantenlo simple, estúpido") es un principio de diseño que establece que la mayoría de los sistemas funcionan mejor si se mantienen simples en lugar de complejos. 

* Origen: Fue acuñado en los años 60 por Kelly Johnson, ingeniero jefe de Lockheed Skunk Works, para diseñar aviones militares que pudieran ser reparados por mecánicos promedio en el campo de batalla con herramientas básicas. 

* Aplicación: En la actualidad, es fundamental en ingeniería de software, marketing y gestión de proyectos para evitar la complejidad innecesaria, la sobre ingeniería y facilitar la comprensión, mantenimiento y depuración. 

* Filosofía: No implica crear soluciones primitivas, sino buscar la forma más directa y clara de resolver un problema, priorizando la simplicidad sobre la sofisticación técnica no justificada.

# Paginación

En programación y desarrollo web, la paginación es la técnica de dividir grandes conjuntos de datos o contenido en secciones manejables llamadas páginas, en lugar de cargar toda la información a la vez.  Esto mejora significativamente la experiencia del usuario y el rendimiento del sistema, ya que reduce los tiempos de carga, minimiza la saturación del navegador y facilita la navegación mediante controles como números de página o botones de siguiente/anterior. 

En el contexto de bases de datos y backend (como con Entity Framework Core), la paginación se implementa recuperando resultados en bloques limitados (por ejemplo, usando LIMIT y OFFSET), lo cual es crucial para evitar la sobrecarga del servidor y la base de datos. Es fundamental garantizar que la ordenación sea única (por ejemplo, por ID) para asegurar que los registros no se omitan o dupliquen al navegar entre páginas. 

Además, existen variantes modernas como el desplazamiento infinito (scroll infinito), común en redes sociales, que carga contenido automáticamente al llegar al final de la página, ofreciendo una navegación más fluida en dispositivos móviles, aunque requiere una gestión cuidadosa del rendimiento y la accesibilidad.

 
