## 1.Poltergeist
### Clases o métodos que actúan como intermediarios innecesarios y que no aportan valor real al sistema.
#### Problema: Introducen complejidad adicional sin necesidad, haciendo que el sistema sea más difícil de entender y mantener.
#### Solución: Eliminar estos intermediarios y simplificar las interacciones directas entre componentes.
## 2.Soft Coding (Codificación Suave)
### Almacenar lógica de negocio o reglas en archivos de configuración o bases de datos, en lugar de en el código fuente.
#### Problema: La lógica de negocio que debería estar en el código se vuelve difícil de rastrear, probar y mantener.
#### Solución: Mantener la lógica de negocio en el código, y utilizar configuraciones solo para valores que realmente necesitan ser ajustados sin recompilar el código.
## 3.Silver Bullet (Bala de Plata)
### Creencia en una única solución mágica que resolverá todos los problemas del proyecto o sistema.
#### Problema: Esta mentalidad lleva a la adopción de soluciones sin un análisis profundo y sin considerar sus limitaciones, lo que puede resultar en un fracaso.
#### Solución: Evaluar las soluciones en función de su adecuación a los problemas específicos y estar dispuesto a utilizar múltiples enfoques según sea necesario.
## 4.Hacking (Parcheo Rápido)
Implementar soluciones rápidas y sucias para resolver un problema sin pensar en el impacto a largo plazo o en la calidad del código.
#### Problema: Las soluciones "hack" tienden a deteriorar la calidad del código con el tiempo, acumulando deuda técnica.
#### Solución: Optar por soluciones bien pensadas y robustas, incluso si requieren más tiempo para implementarse.
## 5.Lasagna Code (Código Lasaña)
### Código que tiene demasiadas capas o niveles de abstracción, con dependencias complejas entre ellas.
#### Problema: Esto lleva a un código difícil de navegar y entender, con la posibilidad de que cualquier cambio en una capa afecte a varias otras.
#### Solución: Simplificar la estructura del código, reducir el número de capas y asegurar que cada capa tenga una responsabilidad clara.

