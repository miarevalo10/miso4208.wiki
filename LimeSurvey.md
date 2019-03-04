# Exploración (Modelos de la aplicación)

## Modelo de GUI:



## Modelo de uso:



### Funcionalidades



## Instalación
Los requerimientos mínimos para la instalación que se encuentran en el [repositorio](https://github.com/LimeSurvey/LimeSurvey) son:
* Apache >= 2.4 | nginx >= 1.1 | any other php-ready webserver
* php >= 5.4* with mbstring and pdo-database drivers
* mysql >= 5.5.3 | pgsql >= 9 | mariadb >= 5.5 | mssql >= 2005

## Modelo de dominio
El modelo de dominio está en la documentación oficial de LimeSurvey en el documento [Database Layout](https://manual.limesurvey.org/LimeSurvey_2.5_database_layout_documentation).

# Arquitectura de la aplicación
La aplicación usa el patrón de arquitectura modelo-vista-controlador (MVC) y el framework Yii PHP. La construcción esta segmentada en admin y survey de acuerdo a dos roles que tiene la aplicación.

En cuanto a las pruebas ([documentación de LimeSurvey](https://manual.limesurvey.org/Regression_and_unit_tests)), usan PHP Unit, Selenium, Headless Firefox y Facebook Web Driver.
