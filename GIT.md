## ¿Qué es Git?
#### Git es un sistema de control de versiones distribuido. Esto significa que cada copia del repositorio (un proyecto o conjunto de archivos gestionados por Git) es una copia completa con toda la historia del proyecto. Es diferente de los sistemas centralizados, donde hay un único servidor central.

### 1. Conceptos Clave:
#### Repositorio (Repo): Es donde Git almacena los archivos del proyecto y su historial. Puede ser local (en tu máquina) o remoto (en un servidor como GitHub).
#### Commit: Es una instantánea de los cambios en el proyecto. Cada commit tiene un identificador único y un mensaje que describe lo que se cambió.
#### Branch (Rama): Permite trabajar en diferentes versiones de un proyecto al mismo tiempo. Por ejemplo, puedes tener una rama "main" para la versión estable y otra "feature" para desarrollar una nueva funcionalidad.
#### Merge: Es la acción de combinar los cambios de una rama en otra.
#### Clone: Es copiar un repositorio remoto a tu máquina local.
#### Pull & Push: Pull actualiza tu repositorio local con los cambios del remoto. Push sube tus cambios al repositorio remoto.
### 2. Comandos Básicos:
1. #### git init: Inicializa un nuevo repositorio en tu carpeta de trabajo.
2. #### git clone [url]: Clona un repositorio remoto a tu máquina local.
3. #### git status: Muestra el estado de los archivos en tu proyecto (modificados, no rastreados, etc.).
4. #### git add [archivo]: Añade un archivo al área de preparación para incluirlo en el próximo commit.
5. #### git commit -m "mensaje": Crea un commit con los cambios preparados.
6. #### git push: Envía tus commits al repositorio remoto.
7. #### git pull: Trae los cambios del repositorio remoto a tu copia local.
8. #### git branch: Muestra las ramas existentes.
9. #### git checkout -b [nombre-rama]: Crea y cambia a una nueva rama.
10. #### git merge [nombre-rama]: Fusiona la rama especificada en la rama actual.
### 3. Flujo de Trabajo Común:
* #### Clonar el repositorio si es la primera vez.
* #### Crear una nueva rama para la funcionalidad o el cambio que vas a implementar.
* #### Hacer cambios en tu código y usar git add y git commit para guardar esos cambios.
* #### la rama con git merge cuando esté listo.
* #### Enviar tus cambios al repositorio remoto con git push.


## ¿Qué es una Rama?
#### Una rama es una línea de desarrollo en Git. Imagina que tu proyecto es un árbol, con cada rama representando un camino diferente de crecimiento. Cada rama es esencialmente una serie de commits (o cambios) que están conectados entre sí.

### Propósito de las Ramas:
#### Aislar Trabajo: Las ramas permiten que trabajes en una nueva funcionalidad, corrección de errores o experimentación sin afectar el código estable de la rama principal (como la rama main o master).
#### Colaboración: Diferentes desarrolladores pueden trabajar en diferentes ramas al mismo tiempo, y luego fusionar sus cambios cuando estén listos.
#### Historial Limpio: Facilitan un historial de commits más organizado y manejable. Puedes ver qué cambios pertenecen a cada funcionalidad o mejora.
### Rama Principal:
#### main o master: Tradicionalmente, la rama master (ahora muchas veces reemplazada por main en nuevos proyectos) es la rama "principal" o "predeterminada". Es la versión estable y desplegable del proyecto. A menudo, esta rama solo contiene código listo para producción.
### Ramas de Características (Feature Branches):
#### Creadas para Nuevas Funcionalidades: Cuando comienzas a trabajar en una nueva funcionalidad, normalmente creas una nueva rama basada en main o master. Una vez que terminas de desarrollar y probar la funcionalidad, puedes fusionar esa rama de nuevo en main.
### Ejemplo:
#### Si estás trabajando en una nueva función de "login", puedes crear una rama llamada feature/login. Todo tu trabajo relacionado con la funcionalidad de login estará en esa rama.
#### Comandos Relacionados con Ramas:
* ##### Crear una Nueva Rama: git branch [nombre-rama]
* ##### Cambiar de Rama: git checkout [nombre-rama]
* ##### Crear y Cambiar a una Nueva Rama: git checkout -b [nombre-rama]
* ##### Listar Todas las Ramas: git branch o git branch -a (para ver todas las ramas, incluyendo las remotas)
* ##### Fusionar Ramas: git merge [nombre-rama]
* ##### Eliminar una Rama: git branch -d [nombre-rama]
* ##### Flujo de Trabajo Común con Ramas:
#### Crear una nueva rama: Antes de empezar una nueva tarea, creas una rama para mantener tu trabajo separado.
#### Trabajar en la rama: Haces commits a medida que avanzas en tu trabajo en esa rama.
#### y revisar: Una vez que el trabajo está listo, puedes probarlo en esa rama.
#### Fusionar la rama: Si todo funciona correctamente, fusionas la rama con la rama principal (main), y luego puedes eliminar la rama si ya no es necesaria.


