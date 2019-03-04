# Car Report

# Glucosio

## Video

![End 2 end video of glucosio](https://user-images.githubusercontent.com/16306421/53707611-b2f60a80-3dfd-11e9-9e7d-7c5f8df7d60c.gif)

## Escenarios

* Creación de cuenta
* Agregar nuevo registro
  * Nuevo registro de nivel de glucosa en la sangre
  * Nuevo registro de lectura de HB1AC
  * Nuevo registro de peso corporal
  * Nuevo registro de presión arterial
  * Nuevo registro de Cetonas
  * Nuevo registro de Nivel de colesterol
* Ver grafica de registros
* Calculadora de A1C
* Guardar registro de A1C
* Crear correctamente un recordatorio

## Hallazgos

Se encontro que el funcionamiento de los principales requerimientos de la aplicación funcionan bien de manera atomica. Puede que se necesite un test mas extensivo que prueba el funcionamiento de la aplicación con multiples registros, pero en general todo funciona como deberia y no se observa ningun bug de la UI tampoco.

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