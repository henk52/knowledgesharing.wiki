# Testing using Cucumber

## Introduction

Provide an overview of the Cumcumber testing framework.

Cucumber allows you

### Purpose

TODO make starting what cucumber is testing, somthing that is handled before cucumber is run
  This way the cucumber test can be run locally and against deployed services

### Vocabulary

* feature
* steps
* world
* [rule](https://cucumber-rs.github.io/cucumber/current/writing/rule.html) - used to group together several scenarios belonging to the business rule.
  * No additional work is required on the implementation side to support Rules.
* gherkin

### References

* [Cucumber](https://cucumber.io/)
* [Introduction to Cucumber](https://www.youtube.com/watch?v=lC0jzd8sGIA)
* [Write Great Cucumber Tests](https://saucelabs.com/resources/blog/write-great-cucumber-tests)

### overview

TODO micro SwArcDoc

```text
Feature: Animal feature
    
  Rule: Hungry cat becomes satiated
      
    Scenario: If we feed a hungry cat it will no longer be hungry
      Given a hungry cat
      When I feed the cat
      Then the cat is not hungry
```
