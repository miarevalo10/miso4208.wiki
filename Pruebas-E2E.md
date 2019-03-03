# Car Report

# Glucosio

# LimeSurvey

## Escenarios

* Autenticación del administrador.
  * Autenticación exitosa.
  * Autenticación fallida.
* Creación de encuesta.
* Búsqueda de encuesta.
  * Búsqueda con resultados.
  * Búsqueda sin resultados.
* Creación de grupo de preguntas.
* Creación de pregunta.
  * Creación exitosa.
  * Validación de obligatoriedad de código.
* Eliminar encuesta

## Ejecución

Las pruebas fueron implementadas en Cypress ([Script de pruebas](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/cypress/cypress/integration/e2e-spec.js)).

![Resultado de las pruebas ejecutadas.](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/screenshots/e2e.png)

La ejecución de las pruebas puede ser vista en este [vídeo](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/screenshots/e2e_ejecucion.mov).

## Hallazgos

### Aplicación
Se detectaron las siguientes posibles errores en la aplicación: 
* La creación de grupos de preguntas se puede crear si un título o título repetido y esto puede generar confusión en la creación de las preguntas dentro de un grupo.
* Se pueden crear preguntas sin enunciado.

### Herramientas
Las herramientas de automatización ofrecen varios beneficios:
* Ejecución periódica de las pruebas.
* Detección temprana de errores.
* Reducción de pruebas manuales y mayor cobertura de escenarios de prueba. 