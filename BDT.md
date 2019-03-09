# Car Report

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