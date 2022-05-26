![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/logo.png)

El juego **"Escapando del Galaxy Kebab"** consiste en un scape room donde tienes que salir de un restaurante donde te han secuestrado. Durante la partida el jugador tendrá que pasar varias salas respondiendo varias preguntas que le harán ganar o perder vidas. El objetivo es conseguir pasarse el juego con la mayor cantidad de vidas posible.

**1.- Funcionamiento**

**2.- Explicación del código**

**ficheros**

Este programa tiene 2 ficheros en total, uno llamado usuario.txt (alojada en login.h y login,c) que tiene la función de una base de datos para poder registrar usuarios y por tanto también iniciar sesión con los datos guardados. Y el otro llamado creditos.txt, es un texto guardado para imprimirlo al final de la partida únicamente si ha conseguido pasarse el juego con vida suficientes.
**USUARIO.txt:**

Esta compuesta por una estructura llamada usuario, con dos vectores de tipo carácter para almacenar el nick y la contraseña.
Una función tipo int que nos devolverá un numero u otro según si el fichero se ha abierto correctamente o no.
Y las funciones void de iniciar sesión y registrar.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/prototipologin.jpeg)

En la función int hay que pasarle el vector estructura y el puntero int. Si el fichero no se abre correctamente la función nos devolverá un 0, y si el fichero se puede abrir correctamente no delvolverá un 0.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/logincode.jpeg)

Si el fichero se ha abierto correctamente, el siguiente paso es leer el propio fichero y asignarle un valor al puntero. Para así contar los usuarios ya registrados y en caso de registrar un nuevo usuario, asignarle su posición correspondiente para que no se produzcan solapamientos con otros usuarios.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/login.jpeg)

Pasamos a las funciones registrar y login.
La función registrar recibe una cadena de caracteres (va a ser el nick que introduzca el usuario),el puntero(para la posición asignada anteriormente) y por último el vector estructuras para poder almacenar el nick y la contraseña en este mismo vector y poder imprimirlo fácilmente en el fichero txt.
El primer paso es comprobar si el nick introducido ya esta almacenado en el fichero.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/logincode2.jpeg)

Si el nick no está en el fichero el programa continua y guarda en el vector estructura con su posición correspondiente el nick introducido.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/logincode3.jpeg)

Hacemos el mismo proceso con la contraseña. Primero comprobamos si existe la contraseña en el fichero(librería string.h), en caso contrario lo almacenamos en nuestro vector estructura.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/logincode4.jpeg)

La ultima acción es esta función es imprimir en el fichero el nick y la contraseña.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/logincode5.jpeg)

La función login recibe una cadena de caracteres (va a ser el nick que introduzca el usuario),el puntero(para la posición asignada en la primera función) y por último el vector estructuras para poder almacenar el nick y la contraseña en este mismo vector y poder imprimirlo fácilmente en el fichero txt.
Pide al usuario el nick y la contraseña, comprueba si los datos introducidos están almacenados en el fichero y por tanto son correctos o no están en el fichero y por tanto los datos introducidos son incorrectos.(Se comprueba por la librería string.h y con un bucle for, recorriendo todo el vector estructuras).

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/logincode6.jpeg)

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/loginprograma.jpeg)

**CREDITOS.txt**

Es un fichero que guarda un texto, en este caso los créditos del juego:
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/creditos.jpeg)

Se lee y se muestra en el programa al final de la última sala únicamente si has conseguido pasártelo con vida.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/ficherocreditos.jpeg)

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/creditosprograma.jpeg)



**funciones con sus prototipos**

**FUNCIÓN CRONOSEC**

Alojada en crono.h y crono.c
Esta función mide los segundos en los que el jugador ha logrado pasarse una sala. Es una especie de cronómetro, que permite desafiar al jugador y poder batir sus tiempos.
Está programada con la librería time.h, tiene un único prototipo que recibe un número entero (0 si se quiere empezar a contar el tiempo y 1 si se quiere detener el tiempo).

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/prototipocrono.jpeg)

Desarrollo de la función:
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/cronocode.jpeg)
Funcionamiento en el programa:
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/cronoprograma.jpeg)



**3.- Organización del trabajo**

Por problemas de solapamientos con el código, decidimos crear una carpeta individual para cada miembro del equipo donde se desarrollaba la parte de cada uno. En un primer momento se creo un archivo común con el menú y los prototipos de las funciones a desarrollar. Después de haber acabado cada uno su parte, Álex se encargó de unificarlo todo y subirlo en la carpeta **programa final**. Ahí están **todos los archivos respectivos al trabajo**. El resto de carpetas nos han  sido de utilidad para trabajar individualmente pero los archivos que contienen son solo borradores incompletos.

**4.- Resultado final**

En comparación con los objetivos iniciales, hemos conseguido crear un videojuego estilo 'escape room' correctamente. Tiene distintos niveles de dificultad, una historia interesante y preguntas tanto divertidas como curiosas. 
