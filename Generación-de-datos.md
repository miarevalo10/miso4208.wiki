# LimeSurvey

Para la generación de datos se uso [Mockaroo](https://mockaroo.com/), se generaron 1000 registros para 5 tipos de datos mostrados a continuación:

![Parámetros de generación de datos en mockaroo.](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/screenshots/gen_datos.png)

En las pruebas de BDT ([link del repositorio](https://github.com/miarevalo10/miso4208/tree/master/LimeSurvey/cucumber-cypress)) se realizó el cambio en escenarios donde los datos pueden ser aleatorios.

## Implementación
Se uso el JSON descargado de Mockaroo como set de datos en Cypress usando la función fixtures que tiene Cypress para el cargue de los datos. Adicionalmente se realizó una función para obtener un dato aleatorio de acuerdo al valor de entrada, si el valor se encuentra con el formato _random:<tipo_dato>_ entonces, la función genera un valor aleatorio del tipo de dato (este puede ser título, descripción, usuario, password o email) de acuerdo al set de datos generados en Mockaroo.

```
var data_mock;
const RANDOM_COUNT = 1000
const SEP_RANDOM = ":"
const RANDOM = "random" + SEP_RANDOM

beforeEach(() => {
  cy.fixture("mock_data").then((data) => {
    data_mock = data
  });

  /** Otras acciones */
})

When(`I fill {string} with {string}`, (id, value) => {
  cy.get('input[id="' + id + '"]').click().type(getValue(value))
})

/** Otros pasos */

function getValue(value) {
  if (value.startsWith(RANDOM)) {
    let res = value.split(SEP_RANDOM);
    let indice = Math.floor(Math.random() * 1000);    
    return data_mock[indice][res[1]];
  } else {
    return value;
  }
}
```