La estrategia de pruebas debe contemplar el presupuesto, la aplicación y el objetivo de las pruebas, el presupuesto es común para las aplicaciones que se probaran y cada aplicación tendrá objetivos de pruebas de acuerdo con el tipo de aplicación.

# Presupuesto
Los recursos con los que se cuentan son:

* 3 personas para diseñar, implementar y ejecutar las pruebas.
* 12 horas del grupo cada semana para realizar las actividades.

# Aplicaciones

## Car Report
El objetivo de las pruebas en esta aplicación es encontrar la mayor cantidad de defectos en sus funcionalidades principales.

### Estrategia de pruebas
1. Niveles de pruebas 
* Se realizarán pruebas unitarias JUnit de las actividades principales de la aplicación. Esto con el objetivo de probar los componentes de manera aislada asegurando su correcto funcionamiento
* Después se realizarán pruebas de integración donde se añadan diferentes registros y se verá cómo esto afecta la generación de reportes y
* Finalmente se ejecutarán pruebas de sistema, end to end donde se probarán flujos completos de la aplicación. Se creará un carro y se le agregarán diversos consumos de gasolina y gastos varios. Además se probará la funcionalidad de recordatorios, simulando el paso del tiempo

2. Funcionalidades a probar
* Ingreso de consumo de gasolina
* Ingreso de otros gastos
* Reporte de consumo de gasolina
* Reporte de precio de gasolina
* Visualización de registros de consumo
* Recordatorios programados


## Glucosio

### Estrategia de pruebas

1. Alcance y resumen
     * Este documento está pensado para definir todo el ciclo de vida y los componentes de pruebas que van a ser realizados en torno a la aplicación Glucosio. Los responsables de leer y acatar este documento serán los desarrolladores y el equipo de QA para lograr obtener un producto de alta calidad y alta resiliencia.

2. Como se desarrollaran las pruebas
     * La principal categorización de las pruebas a realizar para la aplicación será entre pruebas unitarias, de integración y end-to-end. Tambien se añade un grupo de pruebas más a realizar que serán las pruebas de usabilidad, puesto que la aplicación se enfoca en un grupo específico de personas que pueden llegar a tener problemas de usabilidad con la aplicación, ya sea por sobrepeso, falta de extremidades, falta de movilidad, entre otros.
     * Las pruebas unitarias deben ser responsabilidad de los programadores. Estos deben garantizar que la aplicación funciona como es esperado en el nivel atómico. Se espera tener una cobertura por lo menos del 90% en donde se encuentre incluido todo el código y funcionamiento crucial de los features principales de la aplicación. Seran realizadas con JUnit.
     * Las pruebas de integración son responsabilidad del equipo de QA de tenerlos actualizados, pero es responsabilidad de los desarrolladores que antes de hacer entrega de una nueva versión se compruebe que pasen los test de integración. Como pruebas cruciales debe haber por lo menos una de cada uno de los features principales encontrados durante la etapa de exploración. Seran realizadas con Espresso.
     * Las pruebas end-to-end serán responsabilidad completa del equipo de QA de hacerlas, ejecutarlas y mantenerlas. Esto será requisitio indispensable para dar aprobación a cualquier nueva versión de la aplicación. Seran realizadas sobre las pruebas de integración y con tecnología appium.
     * Las pruebas de usabilidad tienen que tener a una persona que simule algunas de las discapacidades presentadas frecuentemente por diabéticos, para determinar si si es posible usar la aplicación bajo dichos términos.

3. Ciclo de pruebas
     * Como primer paso se entiende la creación de la estrategia de pruebas como el primer paso dentro del ciclo de pruebas.
     * Dadas las restricciones presentadas en este documento se puede comenzar con el desarrollo de todas las pruebas que se deban implementar para dar satisfación a todos los constraints aquí presentados.
     * Posterior mente se debe hacer la ejecución de las pruebas, en caso de error en alguna de ellas se debe detener la salida de la aplicación y encontrar de donde proviene el error. Los distintos niveles de pruebas que se van a manejar permiten saber con mayor exactitud en donde puede estar ubicado el problema.
     * Finalmente se mira que se cumplan con todos los requisitos necesarios y de ser asi se libera la aplicación a la play store.
     * Notese que este paso a paso es un ciclo, debido a que después de hacer la entrega final, los requerimientos a cumplir pueden cambiar y asi lo deberá hacer la estrategia de pruebas y todos los elementos posteriores.

4. Funcionalidades a probar
* Crear un perfil para guardar los datos importantes como peso y nivel de azucar en la sangre.
* Añadir reportes de: Nivel de glucosa en la sangre, lectura de HbA1c, peso corporal, presión arteriasl, cetonas y nivel de colesterol.
* Visualizar el historial de los diferentes reportes en los distintos indicadores.
* Permite al usuario calcular el A1C
* Perimte añadir y eliminar recordatorios, principalmente enfocados a la toma de medicamentos y al consumo de ciertos alimentos.
## LimeSurvey

La aplicación está construida con Yii PHP Framework, este framework usa PHPUnit para realizar pruebas unitarias y LimeSurvey tiene implementadas varias pruebas unitarias.

### Objetivos

* Pruebas de carga para evaluar la concurrencia de varios usuarios al responder una encuesta.
* Realizar pruebas e2e de los escenarios más comunes.
* Pruebas manuales para evaluar la usabilidad.