# Arquitectura

![Testing Arquitecture](https://user-images.githubusercontent.com/16306421/53307320-34312880-3865-11e9-8778-cbdeb6f14edb.png)

La arquitectura propuesta para la suite de pruebas será una arquitectura por capas, donde el principal divisor entre las capas es el nivel de abstracción al cual se verán las pruebas.

En un primer nivel se propone utilizar el popular lenguaje de marcado llamadon Gherkin para la documentación de las pruebas y proponer los niveles de aceptación, donde se seguirá un modelo simple de aceptación, el cual se ejemplifica a continuación:

Dada cierta(s) precondición(es), cuando sucede(n) esta(s) acción(es), debería(n) suceder la(s) siguiente(s) aserción(es).

Como este es un lenguaje a muy alto nivel donde se asemeja bastante al lenguaje natural para poder determinar realmente que casos de test son necesarios para el problema que se esta tratando, se propone una siguiente capa que sea de traducción o conexión con las pruebas de lenguaje de código. Dado que se van a usar diferentes tecnologías, también se haran uso de distintos frameworks para lograr dicha conexión. En el caso de las aplicaciones móviles sera hecho con green-coffee para la conexión con Espresso y un driver controller tipo selenium para manejar las pruebas de appium. En el caso de la aplicación web se propone tratar la tecnología cucumber para utilizar con cypress. La decisión sobre estas tecnologías se basa principalmente en la popularidad y la facilidad de implementación, haciendo que el equipo se pueda concentrar mas en el contenido de las pruebas y no pasar tiempo de mas en la configuración de las pruebas.

El siguiente nivel al que se trabajaría es al nivel de las pruebas de código como tal. Las condiciones, ejecución y aserciones de cada uno de los casos determinados en la etapa de analisis. En el caso de las aplicaciones android seran hechas con Espresso y JUnit para las pruebas unitarias y con Appium para las pruebas de mas alto nivel. En el caso de la web sera con cypress.

Por último, ya para la ejecución se propone JUnit como motor de ejecución puesto que android se maneja principalmente en Java y todo esta construido sobre este lenguaje.

## Arquitectura Appium
![Appium](https://i.ibb.co/brbZQwY/Appium-Diagram.png)
