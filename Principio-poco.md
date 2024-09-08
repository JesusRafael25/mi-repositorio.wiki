#### El Principio POCO (Plain Old CLR Object, por sus siglas en inglés) es un concepto que se refiere a la creación de objetos en .NET que no dependen de marcos de trabajo (frameworks) específicos ni contienen lógica de negocio asociada a una infraestructura o patrón particular. Los objetos POCO son simples, independientes y enfocados únicamente en la representación de los datos o el comportamiento básico.


## Características de POCO:
1.  ### Independencia de frameworks:

#### Los objetos POCO no requieren heredar de clases base específicas o implementar interfaces impuestas por algún marco de trabajo, como ORM (Entity Framework) o sistemas de inyección de dependencias.

2.  ### Simplicidad:

#### Son simples objetos de C# que contienen propiedades, métodos o lógica de negocio mínima, representando únicamente los datos que maneja la aplicación. No tienen dependencias externas que no sean necesarias.

3.  ### Flexibilidad:

#### Al no estar acoplados a una infraestructura específica, los objetos POCO pueden usarse en diferentes escenarios o proyectos sin necesidad de refactorización importante.



### Ejemplo de POCO:
#### Aquí hay un ejemplo simple de un objeto POCO en C#:


> > > public class Persona
> > > {
> > >     public int Id { get; set; }
> > >     public string Nombre { get; set; }
> > >     public string Apellido { get; set; }

> > >     public void Saludar()
> > >     {
> > >         Console.WriteLine($"Hola, soy {Nombre} {Apellido}.");
> > >     }
> > > }