A short test plan for **Adblock Plus** extension, as part of the technical assessment.

## Objectives 🎯

* Functional testing of the API, at user level.

## Assumptions 🤔

* Extension is ready and deployed in demo environment.
* Unit tests were made by the Development team, and have passed in the development environment.

## Useful questions to ask before the testing process ?

* What do the JSON requests trace? How are they formed? Where does the data come?
* Could you provide more information about the requests and responses sent?

## Test Scenarios 💻

```gherkin
Feature: As a user, I should be able to perform any config in the extension

# "ID" and "Timestamp" are calculated when the request is sent
Scenario: Add a custom filter list
    Given the following body request value "ID", "CustomFilterName", "Timestamp"
    When I send it
    Then I should get a successful body response
    And the status code should be 200

Scenario: Attempt to get a custom filter that does not exist
   Given the following {{url}}/customfilters/{{id}} GET endpoint with a non-existing ID
   When I send it
   Then I should see an error message
   And the status code should be 404
```

## Risks ☠️

* Lack of clarity in the requirements about the product under test.
* Extraordinary events, such as vacations, illnesses, pandemics, deaths, PTOs, holidays, etcetera.
* Deadline.