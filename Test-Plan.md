A short test plan for **Adblock Plus** extension, as part of the technical assessment.

## Objectives 🎯

Validate the JSON format and frequency.

* **Coverage:** Data Integration testing.
* **Non Coverage:** Unit Testing, System Testing, Performance Testing.

**Environment:** Demo.
**Test Strategy:** Methodical, to validate the different code responses (happy path and non-happy path).

## Assumptions 🤔

* Extension is ready and deployed in demo environment.
* Demo environment is available and ready to use.
* Prior review with the Development team, the unit tests were made according to the AC, having other unit tests that covered edge cases.
* Unit tests have passed in the development environment.
* The **Development** team and the **PO** gave a brief walkthrough to the Testing team through the app to check what was made and if the features met the requirements.

## Useful questions to ask before the testing process ?

* What do the JSON requests trace? How are they formed? Where does the data come from?
* Are there validations for the properties sent to the server?
* What are the server responses? How are they formed?
* Why if the server returns a 4xx status code, the ID and timestamp are deleted?
* Are the data stored in a DB? Do we have access to it?
* Are there observability tools available for development/testing, like Splunk?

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

* Development team and PO may not be available to answer all the questions about the product under test.
* Lack of clarity in the requirements about the product under test.
* Extraordinary events, such as vacations, illnesses, pandemics, deaths, PTOs, holidays, etcetera.
* Deadline.