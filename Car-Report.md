## Exploración (modelos de la aplicación)
### Modelo de GUI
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
