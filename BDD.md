# Car Report

# Glucosio

# LimeSurvey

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