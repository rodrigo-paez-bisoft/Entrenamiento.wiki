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