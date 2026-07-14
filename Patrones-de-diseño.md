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

## En .NET

La inyección de dependencias en .NET Core nos permite de manera simple seguir el patrón DI y optimizar el uso de las clases y servicios que inyectamos a través de la aplicación. Una de las cosas que más hay que tomar en cuenta es el uso de recursos y de memoria que esto conlleva. Si nosotros inyectamos dependencias de manera indiscriminada copiando instancias de objetos cada que hacemos ese proceso, muy pronto empezaremos a llenar la memoria de objetos que probablemente no sean necesarios y al momento de recibir muchas peticiones corremos el riesgo de degradar el performance de nuestra aplicación.

Para optimizar el uso de la inyección de dependencias, .NET Core nos ofrece varios scopes para generar la inyección en la clase Startup.cs:

* Transient .- Cuando inyectamos una dependencia usando Transient, se generará una copia del objeto cada vez que esta dependencia sea requerida (tanto durante el request como a través de varios requests). Es el tipo de inyección más común pero también el que ocupa más memoria:
```
services.Addtransient<IMyInterface, Instance>();
```

Scoped .- Scoped genera una única instancia del objeto durante el ciclo de vida de un request, pero generará un nuevo objeto en cada request que invoquemos:
```
services.AddScoped<IMyInterface, Instance>()
```

Singleton .- Como su nombre lo indica, Singleton generará una única instancia del objeto tanto durante el ciclo de vida de un request como para todos los requests.
```
services.AddSingleton<IMyInterface, Instance>()
```

Entonces, ¿dónde debería aplicar cada caso?. Bien, esto depende del uso que le daremos a nuestra dependencia:

* Por ejemplo, si queremos utilizar objetos donde queremos que dicha operación sea única y que sus propiedades no se compartan por otras instancias (por ejemplo, una transacción única) entonces debemos usar Transient.

* Si por ejemplo, nuestro objeto contiene propiedades que pueden compartirse durante el ciclo de vida de un request (por ejemplo, una conexión a base de datos que va a realizar varias consultas para obtener un resultado único) deberíamos utilizar Scoped

* En cambio, si nuestro objeto necesita compartir propiedades con todas las instancias y todos los ciclos de vida de los requests de nuestra aplicación (por ejemplo, un servicio que conecta a un recurso como una impresora o cualquier servicio que utilice colas de entrada / salida) deberíamos utilizar Singleton.
## Transient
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


## Service Lifetime .NET

El ciclo de vida del servicio en .NET se refiere a la duración transitoria o controlada de los servicios registrados en un contenedor de servicios. Los servicios transitorios se crean cada vez que se solicita desde el contenedor y se eliminan al final de la solicitud, mientras que los servicios de ámbito controlado se crean una vez por cada conexión de cliente. Las aplicaciones que procesan solicitudes deben gestionar los servicios de manera adecuada para evitar problemas de estado.