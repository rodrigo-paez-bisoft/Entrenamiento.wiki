![Imagen api](https://arsistema.com/guias/paginasweb/img/api1.jpg)


![Tipos de apis](https://nbxsoluciones.com/wp-content/uploads/2022/06/Tipos-de-API.jpg)


# JWT Json Web Token
JWT (JSON Web Token) es un estándar abierto (RFC 7519) que permite transmitir información segura y compacta entre dos partes como un objeto JSON. Se utiliza principalmente para la autenticación y autorización en aplicaciones web y APIs, permitiendo a los servidores verificar la identidad del usuario sin necesidad de almacenar sesiones.

## ¿Cómo funciona?

Cuando un usuario inicia sesión, el servidor genera un JWT y se lo devuelve al cliente. En lugar de mantener una sesión activa en el servidor, el cliente almacena este token (por ejemplo, en el navegador) y lo envía en cada solicitud posterior. El servidor decodifica el token y valida su firma para saber exactamente quién realiza la solicitud y qué permisos tiene.

## Estructura

1. **Header (Encabezado):** Indica el tipo de token (JWT) y el algoritmo criptográfico utilizado para la firma (como HS256).
2. **Payload (Carga útil):** Contiene la información (llamada claims o reclamos) del usuario, como su ID, rol o el tiempo de expiración del token.
3. **Signature (Firma):** Se crea combinando el Header y el Payload codificados con una clave secreta del servidor. Garantiza que el token no haya sido alterado durante la transmisión.
