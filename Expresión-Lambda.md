## Una expresión Lambda es una función anónima, es decir, una función sin nombre. Estas son muy útiles cuando necesitas una función pequeña y simple en un lugar específico, sin necesidad de definirla formalmente.

### Aquí lambda crea una función que toma dos parámetros x y y y devuelve la suma de ambos.
En otros lenguajes como C#, las expresiones lambda se usan para crear funciones anónimas de manera similar:

> Func<int, int, int> suma = (x, y) => x + y;
> Console.WriteLine(suma(5, 3));  // Resultado: 8

#### Las expresiones lambda suelen usarse en combinación con funciones como map(), filter(), o reduce() en Python, y con funciones como Where() o Select() en C#.

