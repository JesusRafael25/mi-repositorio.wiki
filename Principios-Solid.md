#### Cuando se trata de programación, diseño, ingeniería, arquitectura y desarrollo de software, los principios SOLID juegan un papel primordial porque son absolutamente vitales para los profesionales del desarrollo web. 


### ¿Qué es SOLID?¿Cuáles son los Principios SOLID?
### SOLID es un acrónimo que agrupa 5 principios clave para el desarrollo eficiente, replicable, mantenible y escalable de software. Estos Son:

#### S - Single Responsibility Principle (SRP) o Principio de Responsabilidad Única.

#### O - Open/Closed Principle (OCP) o Principio de Código Abierto - Cerrado.

#### L - Liskov Substitution Principle (LSP) o Principio de Sustitución de Liskov.

#### I - Interface Segregation Principle (ISP) o Principio de Segregación de Interfaz.

#### D - Dependency Inversion Principle (DIP) o Principio de Inversión de Dependencia.


## 1. Single Responsibility Principle (SRP) o Principio de Responsabilidad Única

#### Toda clase debería tener una sola responsabilidad: esta debería tener un solo propósito en el sistema, y solo debería haber una razón para cambiarla.

### ¿Y esto qué significa?

#### Según este principio, cada clase debería tener una única responsabilidad. O en otras palabras, un solo trabajo. Y este principio puede aplicarse a clases, componentes y microservicios. Al trabajar con código heredado, los desarrolladores pueden modificar las clases por múltiples razones, lo que podría llevar a errores y módulos incompatibles. Dicho de otro modo, las clases saturadas saturan el sistema y pueden llevarlo a colapsar. En cambio, al concederles un solo propósito, son mucho más fáciles de segmentar y de corregir en caso de errores, lo que te ayuda a organizar las clases y hacerlas más escalables. Además, el SRP previene problemas de fusión y compatibilidad en diferentes equipos y sistemas y facilita la colaboración entre equipos de desarrollo. 



## 2. Open/Closed Principle (OCP) o Principio de Código Abierto/Cerrado

#### El código debería estar abierto a la extensión pero cerrado a la modificación. Si tenemos un buen diseño (de código) no tenemos que cambiar tanto código para agregar nuevas funciones. En otras palabras, en lugar de cambiar el código de una clase existente, se debe agregar una nueva funcionalidad para evitar posibles errores, tanto de compatibilidad como de código heredado. Este principio suele ejecutarse a través de interfaces y clases abstractas. Estas son capaces de darle más flexibilidad al código y hacerlo más extensible. Al no modificar el código, puedes preservar el código probado, evitar errores y facilitar tanto el mantenimiento como la evolución del software. Y en el caso de que una de las extensiones no funcione, puedes eliminarla sin dañar el código original. Nota: este principio puede ser controversial. Si agregas demasiadas extensiones y no usas el diseño adecuado, el código puede volverse excesivamente complicado y difícil de mantener, lo que puede generar más errores. 



## 3. Liskov Substitution Principle (LSP) o Principio de Sustitución de Liskov

#### Los objetos de las subclases deberían ser reemplazables por objetos de sus clases superiores a lo largo del código. Dicho de otro modo, los objetos deben poder reemplazarse por sus respectivas clases inferiores sin afectar la integridad del programa ni el funcionamiento del sistema. Este principio garantiza la operatividad del sistema. Además, permite que puedas reemplazar instancias de claves derivadas SIN tocar las instancias de la clase base, lo que permite extender el software sin errores en su código base.


## 4. Interface Segregation Principle (ISP) o Principio de Segregación de Interfaz

#### Una interfaz específica de cliente para cada tipo particular de clientes. En otras palabras, es mejor contar con muchas interfaces para clientes específicos que una sola interfaz general para muchos tipos de clientes. Una interfaz como la última suele contener un sinnúmero de funciones y métodos para muchos tipos de cliente. En la práctica, la gran mayoría de estos métodos no se usan y pueden entorpecer el funcionamiento del sistema.  Siempre es mejor una interfaz más pequeña y específica. Bajo este principio, los clientes solo deben depender de las interfaces que utilicen o vayan a utilizar. Así, puedes desarrollar una interfaz mejor personalizada, más fácil de acoplar y mucho más flexible. Por tanto, Uncle Bob recomienda evitar las interfaces genéricas. Una interfaz específica para cada cliente requiere de más trabajo. Pero, a largo plazo, será muchísimo más fácil de manejar, corregir y extender. 


