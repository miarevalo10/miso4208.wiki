# Arquitectura

![Testing Arquitecture](https://user-images.githubusercontent.com/16306421/53307320-34312880-3865-11e9-8778-cbdeb6f14edb.png)

La arquitectura propuesta para la ejecución automatica de las pruebas esta compuesta por tres componentes principales, donde la principal división se da por las responsabilidades que cada uno ejecuta.

En una primera instancia estará una aplicación, en el caso final será de una aplicación web, que se encargue de recibir toda la información necesaria del usuario que quiera hacer las pruebas, dentro de esta información se econtrará: Nombre, plataforma, lenguaje manejado, framework usado en el script, versión, entre otras . Adicionalmente también se le pedirá al usuario que proporcione un apk, un link de la pagina o un build de esta; junto con el documento que contendrá el testing. Estos archivos se guardaran en un bucket en el segundo componente de la arquitectura. 

La aplicación web tendra tres conexiones con el coordinador. La primera sera de tipo _Observer_ para mantener informado al usuario del estado de la ejecución de la prueba y del resultado final de esta. La segunda será de tipo _Publisher_ con la cola de tareas que estará esperando a ser consumida por los workers. Acá habra un objeto que describirá como realizar la prueba y la ubicación de los archivos necesarios para ejecutarla. Por último, se encuentra una conexión normal con el bucket donde se irán subiendo los archivos para las pruebas.

El coordinador, el corazón de esta arquitectura, sirve como puente y distribuidor de tareas entre los usuarios que deseen ejecutar pruebas y los recursos disponibles para realizarlas. Tiene tres componentes principales que no estan fuertemente acoplados. EL primero es la base de datos de los reportes donde se almacenarán e irán cambiando los estados y resultados de las ejecuciones de las pruebas. El segundo es la cola _FIFO_ (First in, First out) donde estarán las tareas a ejecutar de testing. Y, el tercero, es el bucket donde estarán todos los archivos para las pruebas. Estos componentes estarán siendo ejecutados en la nube, posiblemente en AWS.

El tercer componente, el worker, será el ejecutor de las pruebas. Estará encargado de suscribirse a la cola de tareas para esperar una o ejecutarla en caso de que ya haya, conectarse con el bucket para descargar el archivo y preparar la ejecución de la prueba. También, a traves de un componente asincrono, estará notificando del estado de las pruebas a la base de datos en la nube. 

## Arquitectura Appium
![Appium](https://i.ibb.co/brbZQwY/Appium-Diagram.png)
