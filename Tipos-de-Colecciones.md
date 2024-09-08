# Las colecciones son estructuras que almacenan múltiples elementos. Los tipos de colecciones más comunes varían según el lenguaje, pero te daré un resumen de los más frecuentes:


## En C# (y lenguajes similares a .NET):

* ### Listas (List<T>): Similar a las listas en Python, pero con un tipo definido. Son colecciones ordenadas y dinámicas.

> List<int> numeros = new List<int>() { 1, 2, 3, 4 };


* ### Arreglos (Array): Colecciones de tamaño fijo.

> int[] numeros = { 1, 2, 3, 4 };


* ### Diccionarios (Dictionary<TKey, TValue>): Pares clave-valor, como los diccionarios de Python.

Dictionary<string, int> edades = new Dictionary<string, int>()
> {
>     { "Juan", 30 },
>     { "Maria", 25 }
> };


* ### Colas (Queue<T>): Colección que sigue el principio FIFO (First In, First Out).

> Queue<string> fila = new Queue<string>();
> fila.Enqueue("Juan");
> fila.Enqueue("Maria");


* ### Pilas (Stack<T>): Colección que sigue el principio LIFO (Last In, First Out).

> Stack<int> pila = new Stack<int>();
> pila.Push(1);
> pila.Push(2);
