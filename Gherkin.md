Cucumberish parses your .feature file which are written specification in a language called Gherkin.

**Gherkin** is plain-text English with a specific structure.
It is designed to be easy to understand by non-technical guys; yet well structured to allow comprehensive expression of business rules in real-world manner.

Example feature written in Gherkin:

```Gherkin
Feature: Profile
As a user I want to be able to create profile and update my details

Scenario: Create profile
    Given it is home screen
    When I tap the "Profile" button
    And I write "example@example.com" into the "Email" field
    Then I write "Ahmed Ali" into the "Name" field
    And I set the "Birthdate" picker date to "25-12-1990"
    And I tap "Save Profile" button
    Then I should see the text "Ahmed Ali" in the "Header" view
```

Every line that is not a blank line, has a meaning. Also Gherkin has some specific keywords.

- [Feature](https://github.com/Ahmed-Ali/Cucumberish/wiki/Feature)
- [Background](https://github.com/Ahmed-Ali/Cucumberish/wiki/Background)
- [Scenario](https://github.com/Ahmed-Ali/Cucumberish/wiki/Scenario)
- [Scenario Outline](https://github.com/Ahmed-Ali/Cucumberish/wiki/Scenario)
- [Examples](https://github.com/Ahmed-Ali/Cucumberish/wiki/Scenario)
- Given, When, Then, But, And ([Steps](https://github.com/Ahmed-Ali/Cucumberish/wiki/Steps))

Beside those obvious words, there are other symbols that has a meaning.

- # ([Comments](https://github.com/Ahmed-Ali/Cucumberish/wiki/Comments))
- @ ([Tags](https://github.com/Ahmed-Ali/Cucumberish/wiki/Tags))
- """ ([Doc Strings](https://github.com/Ahmed-Ali/Cucumberish/wiki/Doc-Strings))
- | ([Data Tables](https://github.com/Ahmed-Ali/Cucumberish/wiki/Data-Tables))

And the free text that appears directly under the feature name line is considered a feature description.