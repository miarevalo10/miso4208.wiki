## Modelo de uso

Es una herramienta para realizar encuestas en línea, cuenta con estadísticas y envío de invitaciones para responder la encuesta.

### Funcionalidades

* Crear, importar, copiar y listar encuestas.
* Configurar opciones generales, elementos de texto, visualización, presentación, participantes y notificaciones de una encuesta.
* Agregar, eliminar, editar y listar grupos de preguntas de una encuesta.
* Agregar, eliminar, editar y listar preguntas de una encuesta.
* Reordenar preguntas.
* Informe de participantes de una encuesta.
* Agregar o editar archivos a la encuesta.
* Listar encuestas activas.
* Crear, editar o eliminar cuotas.
* Activar encuesta.
* Modificar plantillas de correo electrónico de invitación, recordatorio, confirmación y registro.
* Exportar estadísticas a archivos para herramientas como Excel, SPSS, R, Stata, CSV o PDF.
* Mostrar resumen de la encuesta.
* Previsualizar encuesta.
* Definir participantes en la encuesta.
* Definir política de datos.
* Configuración de notificaciones.
* Configuración de publicación y control de acceso de la encuesta.
* Configurar la aplicación.
* Configurar el correo del administrador.
* Configuración de seguridad.
* Configuración general de tamaño de letra en web y PDF.
* Configuración de idioma.

## Instalación
Los requerimientos mínimos para la instalación que se encuentran en el [repositorio](https://github.com/LimeSurvey/LimeSurvey) son:
* Apache >= 2.4 | nginx >= 1.1 | any other php-ready webserver
* php >= 5.4* with mbstring and pdo-database drivers
* mysql >= 5.5.3 | pgsql >= 9 | mariadb >= 5.5 | mssql >= 2005

## Modelo de dominio
El modelo de dominio está en la documentación oficial de LimeSurvey en el documento [Database Layout](https://manual.limesurvey.org/LimeSurvey_2.5_database_layout_documentation).

## Arquitectura de la aplicación
La aplicación usa el patrón de arquitectura modelo-vista-controlador (MVC) y el framework Yii PHP. La construcción esta segmentada en admin y survey de acuerdo a dos roles que tiene la aplicación.

En cuanto a las pruebas ([documentación de LimeSurvey](https://manual.limesurvey.org/Regression_and_unit_tests)), usan PHP Unit, Selenium, Headless Firefox y Facebook Web Driver.
