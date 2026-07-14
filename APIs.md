# API
## Definición de API
Una API (por sus siglas en inglés, Application Programming Interface o Interfaz de Programación de Aplicaciones) es un conjunto de reglas y protocolos que permite que diferentes aplicaciones de software se comuniquen e intercambien datos entre sí de manera automática y segura.

![Imagen api](https://arsistema.com/guias/paginasweb/img/api1.jpg)

## ¿Cómo funciona una API?

Una buena analogía es pensar en una API como el mesero de un restaurante. 

Tú (el cliente) revisas el menú y haces un pedido. El mesero (la API) toma tu solicitud, la lleva a la cocina (el sistema o servidor), la cocina prepara el platillo, y finalmente el mesero te lo entrega.En términos técnicos, una aplicación le hace una solicitud a otra a través de la API, la segunda procesa la información y devuelve una respuesta estructurada (generalmente en formatos como JSON).

## ¿Para que sirve?

Una API sirve para conectar dos sistemas de software independientes y permitirles intercambiar datos y funciones de forma segura y automática.

## Tipos de API
![Tipos de apis](https://nbxsoluciones.com/wp-content/uploads/2022/06/Tipos-de-API.jpg)
* APIs Locales: Ofrecen servicios dentro de un mismo dispositivo. La aplicación y la API se ejecutan en el mismo espacio de memoria o sistema operativo. No requieren conexión a internet ni a redes.
* APIs Remotas: Interactúan a través de una red de comunicaciones. La aplicación que hace la petición corre en un dispositivo, mientras que la API que maneja el recurso corre en un servidor totalmente diferente.

## Nivel de acceso
* Públicas o Abiertas: Accesibles por cualquier desarrollador externo. Ejemplos comunes son la API de Google Maps o las de clima.
* Privadas o Internas: Diseñadas para uso exclusivo dentro de una misma empresa, conectando sus propios sistemas y bases de datos.
* De Socios (Partners): Compartidas con empresas aliadas o estratégicas para integrar servicios de forma controlada.

## Según su Arquitectura (Estilo Web)
* REST (Representational State Transfer): La más popular y utilizada. Transfiere datos mediante peticiones HTTP (GET, POST, PUT, DELETE) y es muy flexible.
* GraphQL: Desarrollada por Facebook. Permite a los clientes pedir exactamente los datos que necesitan en una sola consulta, ahorrando ancho de banda.
* SOAP: Un protocolo antiguo muy estricto y seguro, utilizado comúnmente en entornos corporativos, financieros o bancarios.
* gRPC: Creada por Google, destaca por su altísimo rendimiento y velocidad, ideal para conectar microservicios.
WebSockets: Permite comunicación bidireccional y en tiempo real (vital para apps de chat o trading).

| Tipo de API (Ubicación) | Nivel de Acceso | Arquitectura / Tecnología Común | Ejemplo Real |
| :--- | :--- | :--- | :--- |
| **Local** | Privada / Interna | Librerías de SO (JAR, DLL, Cocoa) | App accediendo al portapapeles o cámara del dispositivo. |
| **Remota** | Privada, de Socios o Pública | REST, GraphQL, SOAP, gRPC | App obteniendo datos del clima desde un servidor en la nube. |

#Seguridad

## JWT Json Web Token
JWT (JSON Web Token) es un estándar abierto (RFC 7519) que permite transmitir información segura y compacta entre dos partes como un objeto JSON. Se utiliza principalmente para la autenticación y autorización en aplicaciones web y APIs, permitiendo a los servidores verificar la identidad del usuario sin necesidad de almacenar sesiones.

### ¿Cómo funciona?
![](https://media.geeksforgeeks.org/wp-content/uploads/20250908173351627043/client.webp)
Cuando un usuario inicia sesión, el servidor genera un JWT y se lo devuelve al cliente. En lugar de mantener una sesión activa en el servidor, el cliente almacena este token (por ejemplo, en el navegador) y lo envía en cada solicitud posterior. El servidor decodifica el token y valida su firma para saber exactamente quién realiza la solicitud y qué permisos tiene.

### Estructura

![Estructura de JWT](https://miro.medium.com/v2/1*Hsg9_jEiRsx5dptri6Rq1A.png)
1. **Header (Encabezado):** Indica el tipo de token (JWT) y el algoritmo criptográfico utilizado para la firma (como HS256).
2. **Payload (Carga útil):** Contiene la información (llamada claims o reclamos) del usuario, como su ID, rol o el tiempo de expiración del token.
3. **Signature (Firma):** Se crea combinando el Header y el Payload codificados con una clave secreta del servidor. Garantiza que el token no haya sido alterado durante la transmisión.

#Documentación

## OpenAPI

OpenAPI es un estándar independiente del lenguaje para describir y documentar APIs RESTful en formato JSON o YAML, permitiendo que herramientas y desarrolladores comprendan las capacidades de un servicio sin acceder al código fuente.  En el ecosistema C# y .NET, esta especificación se implementa mediante bibliotecas como Swashbuckle (históricamente la más usada) y NSwag, o mediante el soporte integrado nativo introducido en .NET 9 a través del paquete Microsoft.AspNetCore.OpenApi. 

La integración en ASP.NET Core facilita tres funciones clave:

Generación automática: Extrae información de los controladores y modelos para crear el documento de especificación. 
Documentación interactiva: Exponer un interfaz de usuario visual (como Swagger UI) para probar los puntos de la API directamente desde el navegador. 
Generación de clientes: Utilizar la descripción OpenAPI para generar librerías o clientes fuertemente tipados en C# que consumen la API de forma segura. 

# Validación

## Fluent validation

FluentValidation es una librería popular en .NET para construir reglas de validación fuertemente tipadas mediante una sintaxis fluida y expresiva, sirviendo como alternativa superior a las Data Annotations tradicionales. 

Ventajas principales

* Separación de preocupaciones: Mantiene la lógica de validación fuera de los modelos, evitando el acoplamiento. 

* Sintaxis legible: Las reglas se leen casi como inglés (ej. .NotEmpty().MinimumLength(3)). 

* Mayor flexibilidad: Soporta validaciones complejas, condicionales (When), asíncronas y acceso a dependencias inyectadas. 

* Testing: Al estar en clases separadas, es mucho más fácil de probar unitariamente.

Ejemplo básico en C#
Para implementarlo, crea una clase que herede de AbstractValidator<T>:

```csharp
using FluentValidation;

public class UserValidator : AbstractValidator<User>
{
    public UserValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("El nombre es obligatorio")
            .MinimumLength(3).WithMessage("Mínimo 3 caracteres");

        RuleFor(x => x.Email)
            .EmailAddress().WithMessage("Email inválido");
            
        RuleFor(x => x.Age)
            .InclusiveBetween(18, 99).WithMessage("Edad inválida");
    }
}

```

