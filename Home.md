![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/logo.png)

El juego **"Escapando del Galaxy Kebab"** consiste en un scape room donde tienes que salir de un restaurante donde te han secuestrado. Durante la partida el jugador tendrá que pasar varias salas respondiendo varias preguntas que le harán ganar o perder vidas. El objetivo es conseguir pasarse el juego con la mayor cantidad de vidas posible.

**1.- Funcionamiento**

Al correr el programa ves una pantalla donde te da dos opciones: inicar el juego o salir de el.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/1.PNG)

Después de iniciar el juego, el programa te pide registrarte o iniciar sesión.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/2.PNG)

Tras registrarte o iniciar sesión, te vuelve a dar dos opciones: leer las instrucciones del juego o empezar a jugar

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/3.PNG)

Si decides leer las instrucciones te lleva a un texto donde se explica el funcionamiento del juego. Ahí también se podrá recibir más información acerca de otros aspectos del juego. 

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/4.PNG)

Tras salir de las instrucciones se vuelven a dar dos opciones:

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/5.PNG)

Si se decide empezar a jugar tendrás que elegir el modo de juego:

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/6.PNG)

Tras elegirlo, empieza la partida.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/7.PNG)

En este link está un gameplay del juego en modo difícil donde se ven todas las soluciones y todo el desarrollo del juego.


**2.- Explicación del código**

El juego se ha hecho en el entorno de programación **CODEBLOCKS**

**Ficheros:**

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



**FUNCIONES CON SUSS PROTOTIPOS**

**FUNCIONES DE LAS SALAS**

Para que fuera más fácil actualizar el juego y los modos de dificultad, hemos creado una función para cada sala. En el modo fácil están las salas 1, 2 y 5; mientras que en el modo difícil están las salas 1, 2, 3, 4, y 5. Los códigos de estas salas están divididos en fácil.c y difícil.c.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/menu1.PNG)

En esta imagen podemos ver que al elegir la dificultad te lleva a dos funciones: juegofacil y juegodificil. Ambas son voids donde están las salas que corresponden a cada modo. 

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/menu2.PNG)

Este es el void juegofacil. Aquí se incluyen las salas de de ese modo. Más abajo está el desarrollo de las salas. Estas incluyen mayoritariamente printf con la historia. La manera de responder a las preguntas es con un bucle do while, donde se escanea con scanf la cadena de caracteres escrita por el usuario. Se compara y si es igual hay varias opciones: Si se ha acertado a la primera se gana una vida y en las sucesivas no. Si se falla la pregunta, hay más intentos (2 o 3, dependen de la pregunta). Si no se acierta se pierde una vida.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/f1.PNG)

Este es el void juegodificil:

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/menu3.PNG)

**FUNCIÓN CRONOSEC**

Alojada en crono.h y crono.c
Esta función mide los segundos en los que el jugador ha logrado pasarse una sala. Es una especie de cronómetro, que permite desafiar al jugador y poder batir sus tiempos.
Está programada con la librería time.h, tiene un único prototipo que recibe un número entero (0 si se quiere empezar a contar el tiempo y 1 si se quiere detener el tiempo).

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/prototipocrono.jpeg)

Desarrollo de la función:
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/cronocode.jpeg)
Funcionamiento en el programa:
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/8cadb8bbae8eda6500cf12ec396f5b148d89bb0e/images/cronoprograma.jpeg)

**AHORCADO**
Este juego se encuentra en la sala 4.
Este es el único prototipo de la función ahorcado, que la llamaremos cuando sea necesario en el modo difícil. En el que recibe un numero entero que son las vidas que lleva el usuario en ese momento.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado1.png)

Guardamos en el vector de cadenas de caracteres las palabras a adivinar en este caso hemos seleccionado 7 palabras pero se puede ampliar todo lo que se quiera. Se genera un número aleatorio, para elegir una palabra aleatoria del vector. Hay diferentes variables que nos servirán a lo largo del programa (están explicadas en el programa).
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado2.png)

Empezamos con el bucle do-while, este bucle no terminará hasta que las oportunidades se acaben o si ha ganado el usuario. Utilizamos system ("cls") para limpiar la pantalla por cada intento y así actualizar el juego. Al principio del bucle, se rellena con _ o espacios, típico del juego del ahorcado. Se mide también la dimensión de la palabra escogida y se lo asignamos a la variable dimensión. Con ayuda de la librería string.h, podemos comprobar la longitud de la palabra y si la palabra es igual a la palabra que ha introducido el usuario.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado3.png)
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado4.png)

En el momento en el que se consigue la palabra completa se le asigna el valor '1' a la variable win.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado5.png)

En el programa se vería tal que así:

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado6.png)
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/ahorcado7.png)

**TRES EN RAYA**

Este juego se encuentra en la sala 4.

Prototipos de las funciones que vamos a utilizar para este juego (están explicadas en el mismo  programa)
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya2.png)

La función que  llama a la función que así mismo llama a las otras funciones.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya3.png)

Se da los valores al tablero para que el usuario pueda elegir la posición de la ficha. Si el numero de intentos es par el turno es para el usuario.
En un bucle do-while.
Según los valores de las variables se ganará,se perderá o se empatará.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya4.png)
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya5.png)

La función del turno del usuario, en el que se contempla todos los casos posibles. En los 9 casos posibles, si está ocupada la casilla o no. El usuario tendrá como ficha la 'X'.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya6.png)

La función del turno del pc, en el que se contempla todos los casos posibles. En los 9 casos posibles, si está ocupada la casilla o no. El usuario tendrá como ficha la 'O'.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya7.png)

Así es como se imprime el tablero.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya8.png)

Todas las posibles situaciones se programan para saber si se ha empatado, ganado o perdido. Esto es una situación.
![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya9.png)

Así se vería en el programa:

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya1.png)

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/raya10.png)

**3.- Organización del trabajo**

Por problemas de solapamientos con el código, decidimos crear una carpeta individual para cada miembro del equipo donde se desarrollaba la parte de cada uno. En un primer momento se creó un archivo común con el menú y los prototipos de las funciones a desarrollar. Después de haber acabado cada uno su parte, Álex se encargó de unificarlo todo y subirlo en la carpeta **programa final**. Ahí están **todos los archivos respectivos al trabajo**.Con sus respectivas cabeceras y sus desarrollos en los archivos .c, así queda más ordenado y por tanto más fácil de encontrar el código que se quiera revisar. El resto de carpetas con los nombres de los integrantes nos han  sido de utilidad para trabajar individualmente, pero los archivos que contienen son solo borradores incompletos. La carpeta importante es **PROGRAMA FINAL**. Con el archivo cbp y todos los demás para que funcione correctamente.

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/carpeta.png)

**4.- Resultado final**

En comparación con los objetivos iniciales, hemos conseguido crear un videojuego estilo 'escape room' correctamente. Tiene distintos niveles de dificultad, una historia interesante, dos juegos entretenidos y preguntas tanto divertidas como curiosas. Además, es fácilmente modificable, ya que se pueden añadir salas con tan sólo crear una función y añadirla a la dificultad donde se quiera poner. También se pueden cambiar las preguntas de manera sencilla. 

Diagrama de flujo:

Se ha ido actualizando conforme íbamos avanzando en el desarrollo del programa. Al principio teníamos una idea mucho más general sobre el trabajo y nos ayudo a ver esa idea de forma esquematizada. Fuimos añadiendo los ficheros, las salas, la distribución del menú. Este es el resultado final del diagrama de flujo, contiene toda la idea del trabajo de forma esquematizada:

![](https://github.com/aigora/twE100_2122-galaxy-kebab/blob/master/images/diagrama.png)



