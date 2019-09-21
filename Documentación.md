# Descripción del problema
Se debe desarrollar una aplicación en el lenguaje C++ para poder visualizar posters, trailers, así como demás información relevante sobre gran cantidad de películas, permitiendo diferentes tipos de visualización como paginación, sin paginación, paginación tradicional y scroll infinito.

# Planificación y administración del proyecto
## Lista de features
* Mostrar un listado de películas con su información 
* Mostrar el póster y el trailer de las películas
* Navegar por la paginación
* Mostrar paginación tradicional
* Mostrar scroll infinito
* Mostrar modo de no paginación
* Mostrar el uso de memoria

## Historias de usuario
* Como usuario espero que la interfaz para ver las películas sea intuitiva para que haya un mejor manejo de lo que se desea observar
* Como usuario espero poder ver toda la información relevante de cada película, para poder tener un mayor conocimiento sobre estas
* Como usuario espero que en la interfaz se pueda observar tanto el póster la película como su trailer para poder conocer más sobre la película.
* Como usuario espero tener acceso a 3 páginas en el modo de paginación, la anterior, actual y siguiente. Para poder tener acceso a varias películas.
* Como usuario espero que haya un modo que sea de scroll infinito para poder ver muchas más películas.
* Como usuario espero que haya un modo de paginación tradicional para poder acceder diferentes páginas de manera más rápida.
* Como usuario espero poder cambiar el tamaño de la ventana con el fin de poder observar mayor cantidad de películas
* Como usuario espero que haya un modo de no paginación, donde se vean todas las películas que hayan cargadas.
* Como usuario espero poder ver el uso de memoria que se utiliza en el programa para poder comprar entre los distintos modos que este tiene

## Distribución de historias de usuario por criticalidad
![](https://github.com/paola0298/TecFlix/blob/master/Screenshot%20from%202019-09-20%2022-57-17.png)

## Plan de iteraciones
### Iteración 1
* Como usuario espero que la interfaz para ver las películas sea intuitiva para que haya un mejor manejo de lo que se desea observar (1)
* Como usuario espero que en la interfaz se pueda observar tanto el póster la película como su trailer para poder conocer más sobre la película. (3)
### Iteración 2
* Como usuario espero poder ver toda la información relevante de cada película, para poder tener un mayor conocimiento sobre estas (2)
### Iteración 3
* Como usuario espero tener acceso a 3 páginas en el modo de paginación, la anterior, actual y siguiente. Para poder tener acceso a varias películas. (4)
* Como usuario espero que haya un modo de no paginación, donde se vean todas las películas que hayan cargadas. (8)
### Iteración 4
* Como usuario espero que haya un modo de paginación tradicional para poder acceder diferentes páginas de manera más rápida. (6)
### Iteración 5
* Como usuario espero que haya un modo que sea de scroll infinito para poder ver muchas más películas. (5)
* Como usuario espero poder ver el uso de memoria que se utiliza en el programa para poder comprar entre los distintos modos que este tiene (9)
### Iteración 6
* Como usuario espero poder cambiar el tamaño de la ventana con el fin de poder observar mayor cantidad de películas (7)

## Descomposición de historias de usuario en tareas
### Como usuario espero que la interfaz para ver las películas sea intuitiva para que haya un mejor manejo de lo que se desea observar
* Creación de ventana de inicio
* Determinar la cantidad de pósters a colocar en cada página
* Colocar espacio para seleccionar el modo de ver las películas
### Como usuario espero poder ver toda la información relevante de cada película, para poder tener un mayor conocimiento sobre estas
* Cargar y parsear el csv
* Crear una nueva ventana para ver la información 
* Mostrar la sinopsis de la película
* Mostrar el año de de lanzamiento
* Mostrar la puntuación
* Mostrar la duración 
### Como usuario espero que en la interfaz se pueda observar tanto el póster la película como su trailer para poder conocer más sobre la película.
* Cargar el póster de las películas con su respectivo nombre en la ventana principal
* Crear un botón en el poster para acceder a la información
* Crear espacio para mostrar el trailer de la película
* Reproducir el trailer de la película
### Como usuario espero tener acceso a 3 páginas en el modo de paginación, la anterior, actual y siguiente. Para poder tener acceso a varias películas.
* Cargar en memoria la información de la página actual
* Cargar en memoria la información de la página anterior
* Cargar en memoria la información de la página siguiente
* Colocar espacio para seleccionar las diferentes páginas
### Como usuario espero que haya un modo que sea de scroll infinito para poder ver muchas más películas.
* Cargar en memoria la información de las películas visibles
* Colocar un scroll a la ventana
* Mostrar las películas
* Liberar memoria de peliculas no visibles
### Como usuario espero que haya un modo de paginación tradicional para poder acceder diferentes páginas de manera más rápida.
* Cargar en memoria la información de la página anterior, la actual y la siguiente
* Mostrar todas las páginas existentes 
* Permitir navegación entre diversas páginas
### Como usuario espero poder cambiar el tamaño de la ventana y posters con el fin de poder observar mayor cantidad de películas
* Colocar más películas en la ventana al hacerla grande
* Colocar menos películas en la ventana al hacerla más pequeña
* Cargar o descargar las películas según sea el caso
* Hacer zoom a los posters de la película
### Como usuario espero que haya un modo de no paginación, donde se vean todas las películas que hayan cargadas.
* Se carga toda la información en memoria
* Se muestran las películas en la ventana
### Como usuario espero poder ver el uso de memoria que se utiliza en el programa para poder comprar entre los distintos modos que este tiene
* Calcular el uso de memoria
* Mostrar el uso de memoria en la interfaz

## Diagrama de clases
![](https://github.com/paola0298/TecFlix/blob/master/Screenshot%20from%202019-09-21%2000-02-13.png)

## Descripción de las estructuras de datos desarrollados
Para este proyecto no se desarrolló ninguna estructura de datos

## Descripción detallada de los algoritmos utilizados
En este proyecto se utilizó ifstream, que pertence a fstream, para poder leer los archivos csv donde están almacenados los datos de las películas. Además, se utilizó para poder acceder a cada línea del csv y posteriormente a cada dato. Cada set de registros de almacenó como un string en un vector, para poder ser accedido de una manera más eficiente haciendo uso de los índices. 
También se utilizó la libreria curl, con el fin de poder obtener el html de la página de la película que se está consultado, para poder obtener diversos datos.