#Metodos http

Los métodos HTTP son las acciones (o verbos) que un cliente (como un navegador) utiliza para indicar al servidor la operación que desea realizar sobre un recurso. 

![](https://gautambiztalkblog.wordpress.com/wp-content/uploads/2015/03/crud.jpg)

Los más comunes son GET (solicitar datos), POST (crear recursos), PUT (actualizar totalmente), y DELETE (eliminar).

***

![](https://content-media-cdn.codefinity.com/courses/87dc501e-89a6-4a4b-afd4-8b38c46a80c7/section1/update+image/methods+HTTP.png)

* GET: Solicita la representación de un recurso específico. Los datos viajan en la URL y se utiliza para obtener o recuperar datos sin modificar el servidor (es un método seguro e idempotente).
* POST: Envía datos procesables al servidor para crear un nuevo recurso. Por ejemplo, cuando envías un formulario de registro, la información viaja en el cuerpo (body) de la petición.
* PUT: Se utiliza para actualizar completamente un recurso existente. Si el recurso no existe, a veces puede crearlo. Es un método idempotente (no importa cuántas veces lo ejecutes, el resultado es el mismo).
* DELETE: Solicita la eliminación de un recurso específico identificado por su URL.
* PATCH: Se utiliza para realizar modificaciones parciales en un recurso. A diferencia de PUT, solo actualiza los campos enviados sin afectar al resto del objeto.
* OPTIONS: Sirve para describir las opciones de comunicación y los métodos permitidos que tiene un recurso de destino.
* HEAD: Solicita una respuesta idéntica a GET, pero sin el cuerpo de la respuesta (solo devuelve los encabezados). Es útil para verificar si un recurso existe o si ha cambiado sin descargar todo el contenido.


# ¿Que significa idempotente?

Un método HTTP es idempotente si realizar la misma petición varias veces seguidas produce el mismo resultado en el servidor que realizarla una sola vez. En palabras simples: no importa si haces clic en "Enviar" una o cien veces, el estado del sistema no cambiará después de la primera petición exitosa.

# Cors

CORS (Cross-Origin Resource Sharing) es un mecanismo de seguridad basado en encabezados HTTP que permite que las aplicaciones web cargadas en un origen (dominio, protocolo o puerto) interactúen de forma segura con recursos alojados en un origen diferente. 

Este sistema funciona como una extensión de la política de mismo origen implementada por los navegadores, la cual bloquea por defecto las solicitudes entre dominios para prevenir ataques como CSRF (falsificación de solicitudes entre sitios).  Para que una solicitud cruzada sea exitosa, el servidor debe responder con encabezados específicos como Access-Control-Allow-Origin, indicando explícitamente qué dominios están autorizados a acceder a sus datos. 

Los detalles clave de su funcionamiento incluyen:

* Solicitudes Simples: El navegador envía la petición directamente y verifica si el servidor autoriza el origen mediante el encabezado Access-Control-Allow-Origin. 

* Solicitudes Preflight (Verificación Previa): Para peticiones complejas (como usar métodos PUT, DELETE o encabezados personalizados), el navegador envía primero una petición OPTIONS para negociar permisos con el servidor antes de realizar la acción real.

* Configuración: Se habilita configurando el servidor (API Gateway, Nginx, Apache, etc.) para incluir los encabezados CORS adecuados, evitando el uso excesivo del comodín * para mantener la seguridad.