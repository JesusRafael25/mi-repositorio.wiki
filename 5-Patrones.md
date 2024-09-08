## 1. Singleton(semifallo)
#### El Patrón de Diseño Singleton se utiliza cuando necesitamos garantizar que una clase tenga una única instancia en todo el programa. Esto es útil para coordinar acciones en todo el sistema o para gestionar recursos compartidos, como una base de datos o una cola de mensajes. El Singleton proporciona un punto de acceso global a su instancia única. Utiliza Singleton cuando necesitas:
* #### Evitar la creación de múltiples instancias de una clase.
* #### Compartir recursos o datos de forma centralizada.
* #### La acciones a nivel global en una aplicación.

##  2. Factory(fabrica)
El Patrón de Diseño Factory se aplica cuando no conoces de antemano la clase exacta de objetos que debes crear. En lugar de crear objetos directamente, delegas la creación a una fábrica. Esto es útil en situaciones donde deseas crear objetos de manera abstracta y permitir que una fábrica determine la clase concreta a instanciar. Utiliza Factory cuando necesitas:
* #### Desacoplar el código que crea objetos del código que los utiliza.
* #### Soportar extensiones de clases sin modificar el código existente.
* #### Facilitar la creación de objetos en un entorno de componentes o módulos.

## 3. Observer(Observador)
#### El Patrón de Diseño Observer se emplea para establecer una relación de dependencia uno a muchos entre objetos. Cuando un objeto cambia su estado, todos los observadores registrados son notificados y actualizados automáticamente. Este patrón es esencial para la implementación de sistemas de eventos y notificaciones. Utiliza Observer cuando necesitas:
* #### Notificar múltiples componentes sobre cambios en un objeto sin acoplarlos de manera rígida.
* #### Implementar un sistema de suscripción y notificación.
* #### Mantener coherencia entre objetos que dependen de otros.

## 4. Strategy(estrategia)
#### El Patrón de Diseño Strategy se utiliza para definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables. Esto permite que el cliente elija el algoritmo que desee utilizar en tiempo de ejecución. Strategy es útil cuando necesitas cambiar dinámicamente el comportamiento de un objeto. Utiliza Strategy cuando necesitas:
* #### Variar el comportamiento de un objeto sin cambiar su estructura.
* #### Seleccionar entre diferentes algoritmos según las necesidades del cliente.
* #### Redefinir un conjunto de algoritmos sin afectar a otros componentes del sistema.

## 5. Patrón de Diseño MVC (Model-View-Controller)(modelo-vista-controlador)
El Patrón de Diseño MVC (Model-View-Controller) se aplica cuando deseas separar la lógica de la aplicación en tres componentes distintos: Modelo, Vista y Controlador. El Modelo maneja los datos y la lógica de negocio, la Vista presenta la información al usuario, y el Controlador actúa como intermediario entre el Modelo y la Vista. Utiliza MVC cuando necesitas:
* #### Separar las preocupaciones en una aplicación para facilitar el mantenimiento y la escalabilidad.
* #### Hacer que la interfaz de usuario sea flexible y separada de la lógica subyacente.
* #### Trabajar en equipo de manera eficiente, ya que diferentes equipos pueden enfocarse en diferentes componentes.
