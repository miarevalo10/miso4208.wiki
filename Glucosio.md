# Exploración (Modelos de la aplicación)

## Modelo de GUI:

![gui glucosio](https://user-images.githubusercontent.com/16306421/53302422-eba94900-382b-11e9-9c63-abd07888609d.png)

## Modelo de uso:

Se identifica como una aplicación movil que tiene como fin principal ayudar a los usuarios a manejar su diabetes y a recolectar información sobre esta enfermedad para futuras investigaciones.

### Funcionalidades

* Crear un perfil para guardar los datos importantes como peso y nivel de azucar en la sangre.
* Añadir reportes de: Nivel de glucosa en la sangre, lectura de HbA1c, peso corporal, presión arterial, cetonas y nivel de colesterol.
* Visualizar el historial de los diferentes reportes en los distintos indicadores.
* Permite al usuario calcular el A1C
* Perimte añadir y eliminar recordatorios, principalmente enfocados a la toma de medicamentos y al consumo de ciertos alimentos.
* Permite respaldar los datos con una copia tipo .csv o subiendo el archivo a drive.
* Permite donar a la aplicación, puesto que es totalmente gratis y no maneja ningún tipo de publicidad.
* Permite invitar a amigos a usar la aplicación.

### Permisos
* Al iniciar la aplicación pide permiso para mandar datos a google analytics.

### Uso
* La aplicación puede ser usada de manera independiente o con un smart watch para mandar reportes de manera automatica y continua sobre el estado del usuario.

## Modelo de dominio

### Especificaciones de la aplicación:
*  MinSDK = 24
*  TargetSDK = 27
*  Current version = 1.5.0 (43)

### Formulario de inicio para el usuario:
*  Pais: Spinner
*  Idioma: Spinner
*  Edad: Campo de texto para numeros
*  Sexo: Spinner
*  Tipo de diabetes: Spinner
*  Unidad de glucosa preferida: Spinner
*  Compartir datos: Checkbox

### Nivel de glucosa
*  Nivel de glucosa - Campo de texto para numeros (mg/dl) (Tiene rango)
*  Fecha: Android calendar
*  Hora: Android clock
*  Medido: Spinner
*  Observaciones: Campo de texto

### Lectura de HB1AC
*  HB1AC: Campo de texto para numeros (no verifica)
*  Fecha: Android calendar
*  Hora: Android clock

### Peso corporal
*  Peso: Campo de texto para numeros (no verifica)
*  Fecha: Android calendar
*  Hora: Android clock

### Presion arterial
*  minima/maxima: Campo de texto para numeros (no verifica)
*  Fecha: Android calendar
*  Hora: Android clock

### Cetonas
*  Cetonas: Campo de texto para numeros (no verifica)
*  Fecha: Android calendar
*  Hora: Android clock

### Nivel de colesterol
*  Colestero total: Campo de texto para numeros (mg/dl) (no verifica)
*  Colestero LDL: Campo de texto para numeros (mg/dl) (no verifica)
*  Colestero HDL: Campo de texto para numeros (mg/dl) (no verifica)
*  Fecha: Android calendar
*  Hora: Android clock

### Calculador de A1c
*  Nivel medio de glucosa: Campo de texto para numeros (mg/dl) (no verifica)

### Recordatorios
*  Label: Campo de texto (no puede ser vacio)
*  Hora: Android clock

## Modelo contextual

Teniendo en cuenta que la aplicación sirve principalmente para tener un historial de diferentes mediciones relacionadas con la salud se espera que la situación normal en la que se haga uso de la aplicación sea principalmente en interiores justo después de haberse realizado una de las pruebas medicas para determinar el estado de salud.

Por otro lado, la aplicación tiene como foco principal a la población con diabetes, por lo tanto se debe tener en especial consideración las situaciones que estas pueden presentar al momento de usar la aplicación. La implicación mas común que está relacionada con el uso de una aplicación movil es la ceguera causada por la diabetes. También hay que tener en cuenta que cerca de un 9% de la población mundial padece de esta enfermedad por lo cual muy posiblemente personas mayores tambié entrarían dentro del grupo focal de la aplicación.

# Arquitectura de la aplicación

La aplicación en cuestión (Glucosio - android) sigue una estructura estandar MVP (Modelo-vista-presentador) para el manejo de las tareas que realiza. Posee diferentes modulos para manejar diferentes logicas, entre ellos esta la logica para analitycs, guardar datos en el telefono, recibir datos de un wearable, algoritmos de comprobación de distintos datos, etc...

Dentro de las principales librerias que usa son las de soporte de android, recyclerview, cardview y butterknife para el binding de la UI con el codigo. Adicionalmente, para el testing, utiliza roboelectric, junit y espresso.
