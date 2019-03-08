## Exploración (modelos de la aplicación)
### Modelo de GUI
![CarReportGUI](https://github.com/miarevalo10/miso4208/blob/master/CarReport/CarReportGUI.png)
### Modelo de Uso
En general la aplicación sirve para llevar un control de los gastos de uno o más carros. Se puede diferenciar cada gasto y generar diversos reportes.
#### Funcionalidades
* Ingresar datos de un "tanqueo" de gasolina
* Ingresar otros tipos de gastos personalizados
* Hacer cálculos como "cuánta gasolina se necesita para x distancia" o "cuánto cuesta x cantidad de gasolina"
* Añadir mas de un carro
* Visualizar reportes de consumo de gasolina, precio de la gasolina, kilometraje y costos promedio del carro por diferentes rangos de tiempo
* Exportar o importar datos como csv, o a servicios de almacenamiento como Dropbox, Drive o WebDAV
* Recordatorios relacionados al mantenimiento del carro
### Permisos
* Se deben otorgar permisos para leer y escribir en la tarjeta SD para guardar los reportes CSV.
* Permisos a las cuentas de Dropbox/Drive/WebDAV

### Modelo de dominio
#### Especificaciones de la aplicación
* MinSDK=15
* TargetDK=28
* Version=3.25.0

#### Formulario crear carro
* Name: Campo de texto (validación de no estar vacío, no tiene límite de caracteres)
* Initial mileage: Campo numérico
* Color in reports: Componente personalizado para seleccionar colores
* Suspend: Checkbox

#### Formulario Add refueling
* Total distance [km]: Campo numérico (validación mayor a 0, no tiene límite de caracteres)
* Volume [l]: Campo numérico (Validación mayor a 0, no tiene límite de caracteres)
* Fuel type: Spinner
* Partial: Checkbox
* Total price: Campo numérico
* Date: Calendario
* Time: Reloj (distingue am, pm)
* Note: Campo de texto
* Car: Spinner (para seleccionar el carro correspondiente al refuel)

#### Formulario otros gastos
* Title: Campo de texto
* Total distance: Campo numérico
* Price: Campo numérico (validación mayor a 0)
* Date: Calendario
* Time: Reloj (distingue am, pm)
* Recurrence: Spinner
* Note: Campo de texto
* Car: Spinner (para seleccionar el carro correspondiente al gasto)

#### Formulario añadir otros ingresos
* Title: Campo de texto
* Total distance: Campo numérico
* Price: Campo numérico (validación mayor a 0)
* Date: Calendario
* Time: Reloj (distingue am, pm)
* Recurrence: Spinner
* Note: Campo de texto
* Car: Spinner (para seleccionar el carro correspondiente al gasto)

#### Calculator
* Conversion: Spinner para elegir que se desea convertir
* Campo para ingresar números


