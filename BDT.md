# Car Report
Las pruebas fueron implementadas en calabash ([Código fuente](https://github.com/miarevalo10/miso4208/tree/master/CarReport/BDT/features))
## Create car
```
Feature: Create a car

  @reset
  Scenario: Create a car with empty fields
     When I press view with id "btn_create_car"
     Then I see "ADD CAR"
     When I press view with id "menu_save"
     Then I see "Must not be empty"

  @reset
  Scenario: Create a car succesfully
    When I press "Create a car"
    Then I see "ADD CAR"
    Then I enter text "BDD Test" into field with id "edt_name"
    Then I enter text "666" into field with id "edt_initial_mileage"
    When I press view with id "menu_save"
    Then I see "Reports" 
```


## Add refuel
```
Feature: Create a refuel register
 
  Scenario: Create a refuel register correctly
    When I press fab
    Then I see "Refueling"
    When I press "Refueling"
    Then I see "Add refueling"
    Then I enter text "12345" into field with id "edt_mileage"
    Then I enter text "45" into field with id "edt_volume"
    Then I enter text "55" into field with id "edt_price"
    Then I press view with id "menu_save"
    When I swipe left
    Then I press "BDD Test"
    Then I should see "12345km"
    Then I should see "35.00"
    Then I should see "55.00"

  Scenario: Create a refuel register with empty fields
    When I press fab
    Then I see "Refueling"
    When I press "Refueling"
    Then I see "Add refueling"
    When I press view with id "menu_save"
    Then I should see "Has to be greater 0"
```

## Add other expenditure
Feature: Create an other expenditure register
```
  Scenario: Create an other expenditure correctly
    When I press fab
    Then I should see "Other expenditure"
    When I press "Other expenditure"
    Then I should see "Add other expenditure"
    Then I enter text "Expenditure BDD" into field with id "edt_title"
    Then I enter text "200" into field with id "edt_mileage"
    Then I enter text "666" into field with id "edt_price"
    Then I press view with id "menu_save"
    When I swipe left
    Then I wait to see "BDD Test"
    Then I press "BDD Test"
    Then I should see "Other Expenditures"
    Then I press "Other Expenditures"
    Then I should see "Expenditure BDD"
    Then I should see "200"
    Then I should see "666.00"
```

# Glucosio

# LimeSurvey
Las pruebas fueron implementadas en Cypress ([Código fuente](https://github.com/miarevalo10/miso4208/tree/master/LimeSurvey/cucumber-cypress))

La definición de los escenarios se encuentra [aquí](https://github.com/miarevalo10/miso4208/tree/master/LimeSurvey/cucumber-cypress/cypress/integration)

La implementación de los pasos en Cypress se encuentra [aquí](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/cucumber-cypress/cypress/support/step_definitions/steps.js)

## Login
```
Feature: Login into administration panel

Scenario: Login is correct
    Given I go to administration login
    When I fill "user" with "admin"
    When I fill "password" with "admin"
    When I press button name "login_submit"
    Then I see the message "Esta es la interfaz de administración de LimeSurvey"

Scenario: Login failed
    Given I go to administration login
    When I fill "user" with "admin"
    When I fill "password" with "1234"
    When I press button name "login_submit"
    Then I see the message "¡Nombre de usuario y/o contraseña incorrectos!"
```
![Ejecución de las pruebas BDT del login](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/screenshots/bdd_login.gif)

## Crear encuesta
```
Feature: Create a survey

Scenario: Create a survey
    Given I go to administration panel
    When I press button "panel-1"
    When I fill "surveyls_title" with "Encuesta Pruebas E2E"
    When I press button "save-form-button"
    Then I expect to see survey details
```
![Ejecución de las pruebas BDT de la creación de una encuesta](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/screenshots/bdd_create_survey.gif)

## Buscar encuesta
```
Feature: Search a survey

Scenario: Search a survey with results
    Given I go to administration panel
    When I press button "panel-2"
    When I fill "Survey_searched_value" with "Encuesta Pruebas E2E"
    When I press input name "yt0"
    Then Search table shows "Encuesta Pruebas E2E"

Scenario: Search a survey without results
    Given I go to administration panel
    When I press button "panel-2"
    When I fill "Survey_searched_value" with "Encuesta 12349kasjdlfkajdflkjadlfkjadfl"
    When I press input name "yt0"
    Then Search table shows "Ninguna encuesta encontrada"
```
![Ejecución de las pruebas BDT de la búsqueda de una encuesta](https://github.com/miarevalo10/miso4208/blob/master/LimeSurvey/screenshots/bdd_search_survey.gif)