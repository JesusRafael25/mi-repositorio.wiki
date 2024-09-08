#### Una API REST (Representational State Transfer) es un tipo específico de API que sigue un conjunto de principios y restricciones de diseño para facilitar la comunicación entre sistemas a través de la web. Es una de las formas más populares de crear APIs para aplicaciones web debido a su simplicidad y flexibilidad.


### Conceptos Clave de una API REST:
#### Recursos:
##### En REST, todo se trata como un "recurso". Un recurso es cualquier objeto o dato que pueda ser identificado de manera única, como un usuario, un pedido, un producto, etc.
##### Los recursos se representan mediante URLs (Uniform Resource Locators). ##### Por ejemplo, la URL https://api.ejemplo.com/usuarios podría representar el conjunto de todos los usuarios.
* ##### Métodos HTTP:
##### REST se basa en los métodos HTTP estándar para realizar acciones sobre los recursos. Los métodos más comunes son:
* ##### GET: Recupera información de un recurso.
* ##### POST: Crea un nuevo recurso.
* ##### PUT: Actualiza un recurso existente (generalmente reemplazándolo por completo).
* ##### PATCH: Actualiza parcialmente un recurso existente.
* ##### DELETE: Elimina un recurso.
##### Ejemplo:
##### GET https://api.ejemplo.com/usuarios/1: Obtiene la información del usuario con ID 1.
##### POST https://api.ejemplo.com/usuarios: Crea un nuevo usuario.
##### PUT https://api.ejemplo.com/usuarios/1: Actualiza completamente al usuario con ID 1.
##### https://api.ejemplo.com/usuarios/1: Actualiza parcialmente al usuario con ID 1.
##### DELETE https://api.ejemplo.com/usuarios/1: Elimina al usuario con ID 1.
#### Stateless (Sin Estado):
##### Las APIs REST son "stateless", lo que significa que cada solicitud de cliente a servidor debe contener toda la información necesaria para que el servidor la procese. El servidor no guarda ningún estado del cliente entre las solicitudes. Esto hace que REST sea muy escalable, ya que el servidor no tiene que gestionar sesiones de usuario.
#### Representación de Recursos:
##### Los recursos pueden tener diferentes representaciones, como JSON, XML, HTML, etc. Sin embargo, JSON es el formato más común para las APIs REST debido a su simplicidad y facilidad de uso en la web.
