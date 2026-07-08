# Domain‐Driven Design (DDD)
Domain-Driven Design (DDD) es un enfoque de desarrollo de software que prioriza la lógica de negocio. En lugar de centrarse primero en la base de datos o la infraestructura, DDD modela el código basándose en el dominio real (el entorno, las reglas y los procesos de la empresa)

![](https://media.licdn.com/dms/image/v2/C4E12AQHhFEO0-mEM7Q/article-cover_image-shrink_600_2000/article-cover_image-shrink_600_2000/0/1648363285613?e=2147483647&v=beta&t=SU7-LCU94Myf5zreJ18kck5zGF-4HcKxW4A-rmtt1rI)

## Los componentes principales 

* **Lenguaje Ubicuo:** Es el pilar de DDD. Consiste en utilizar un vocabulario común entre los expertos del negocio y los desarrolladores para evitar malentendidos. Los términos utilizados en las juntas se reflejan exactamente en el código (clases, métodos, variables).

* **Separación de Capas:** DDD suele combinarse con enfoques como la Arquitectura Hexagonal o Clean Architecture. Las reglas de negocio permanecen independientes de la base de datos o frameworks, lo que facilita las pruebas y el mantenimiento a largo plazo.

* **Entidades y Value Objects:** En el núcleo del software, se definen los objetos que representan las reglas de la empresa. Por ejemplo, en un sistema de entregas, un "Camión" puede ser una Entidad (tiene un ID único que cambia de estado) y una "Dirección" puede ser un Value Object (se identifica por sus atributos, como calle y código postal).

* Capas del Dominio: En la arquitectura, el dominio actúa como el núcleo de la aplicación; contiene toda la lógica empresarial y no depende de las capas externas como la infraestructura o la base de datos.