# Car Report
En general la aplicación sirve para llevar un control de los gastos de uno o más carros. Se puede diferenciar cada gasto y generar diversos reportes.
## Funcionalidades
* Ingresar datos de un "tanqueo" de gasolina
* Ingresar otros tipos de gastos personalizados
* Hacer cálculos como "cuánta gasolina se necesita para x distancia" o "cuánto cuesta x cantidad de gasolina"
* Añadir mas de un carro
* Visualizar reportes de consumo de gasolina, precio de la gasolina, kilometraje y costos promedio del carro por diferentes rangos de tiempo
* Exportar o importar datos como csv, o a servicios de almacenamiento como Dropbox, Drive o WebDAV
* Recordatorios relacionados al mantenimiento del carro
## Permisos
* Se deben otorgar permisos para leer y escribir en la tarjeta SD para guardar los reportes CSV.
* Permisos a las cuentas de Dropbox/Drive/WebDAV

# Glucosio

Se identifica como una aplicación movil que tiene como fin principal ayudar a los usuarios a manejar su diabetes y a recolectar información sobre esta enfermedad para futuras investigaciones.

## Funcionalidades

* Crear un perfil para guardar los datos importantes como peso y nivel de azucar en la sangre.
* Añadir reportes de: Nivel de glucosa en la sangre, lectura de HbA1c, peso corporal, presión arteriasl, cetonas y nivel de colesterol.
* Visualizar el historial de los diferentes reportes en los distintos indicadores.
* Permite al usuario calcular el A1C
* Perimte añadir y eliminar recordatorios, principalmente enfocados a la toma de medicamentos y al consumo de ciertos alimentos.
* Permite respaldar los datos con una copia tipo .csv o subiendo el archivo a drive.
* Permite donar a la aplicación, puesto que es totalmente gratis y no maneja ningún tipo de publicidad.
* Permite invitar a amigos a usar la aplicación.

## Permisos
* Al iniciar la aplicación pide permiso para mandar datos a google analytics.

## Uso
* La aplicación puede ser usada de manera independiente o con un smart watch para mandar reportes de manera automatica y continua sobre el estado del usuario

# LimeSurvey
Es una herramienta para realizar encuestas en línea.

## Funcionalidades

* Crear, importar, copiar y listar encuestas.
* Configurar opciones generales, elementos de texto, visualización, presentación, participantes y notificaciones de una encuesta.
* Agregar, eliminar, editar y listar preguntas de una encuesta.
* Agregar, eliminar, editar y listar grupos de preguntas de una encuesta.
* Reordenar preguntas.
* Informe de participantes de una encuesta.
* Agregar o editar archivos a la encuesta.
* Listar encuestas activas.
* Crear, editar o eliminar cuotas.
* Modificar plantillas de correo electrónico de invitación, recordatorio, confirmación y registro.
* Exportar estadísticas a archivos para herramientas como Excel, SPSS, R, Stata, CSV o PDF.
## Instalación
Los requerimientos mínimos para la instalación que se encuentran en el [repositorio](https://github.com/LimeSurvey/LimeSurvey) son:
* Apache >= 2.4 | nginx >= 1.1 | any other php-ready webserver
* php >= 5.4* with mbstring and pdo-database drivers
* mysql >= 5.5.3 | pgsql >= 9 | mariadb >= 5.5 | mssql >= 2005

Luego de cumplir con estos requisitos mínimos la aplicación se puede instalar sin ningún problema.