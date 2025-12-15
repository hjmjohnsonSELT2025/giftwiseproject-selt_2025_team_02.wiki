# Sprint 3 Summary
In Sprint 3, our group focused on completing the core functionality of GiftWise while improving our test coverage, AI reliability, gift offer purchase options, UI, and overall user experience. This spring emphasized refining and preparing the app for delivery. We addressed issues from earlier sprints, expanding testing, and finalized several user-facing features that tie together recipients, events, gift lists, gift offers, and AI suggestions.

Key accomplishments included enhancing AI gift suggestions with better guardrails and context, expanding recipient and event data models to support more personalization, improving navigation and UI clarity, and introducing RSpec test coverage for authentication and user flows.

## Overall Summary
This sprint focused on avoiding duplicate or inappropriate recommendations from the AI feature, added optional contextual data (recipient hobbies, occupations, age ranges, event details, etc.), and ensured this information is safely stored and conditionally displayed. We also improved the apps's architecture and usability by refactoring routes, standardizing RESTful flows, and simplifying navigation. RSpec tests for the user model, users controller, and sessions controller, as well as expanding cucumber scenarios, to cover new functionality and edge cases.

## User Stories Accomplished
* Set Personal Budget [US23](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/25)
* AI Saves Previous Suggestions [US30](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/30)
* AI uses Profile and Event Information [US31](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/31)
* AI Doesn't Suggest Bad Gifts [US36](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/36)
* Gift Status [US37](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/37)
* Add Offers for a Gift [US69](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/69)
* Define Recipients More [US79](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/79)
* Add Recipient Extra Info Section [US81](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/81)
* Add Recipient Age Range [US83](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/83)
* Add Event Extra Info When Creating an Event [US85](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/85)
* For Recipients: Categorize Gifts in Gift Lists by Status [US95](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/95)
* Add extra event info when editing an event [US103](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/103)
* See extra event info on the event page [US104](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/104)
* Hide extra event info when it is empty [US105](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/105)
* Store extra event info in the database [US106](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/106)
* Allow extra event info to be optional but limited in length [US107](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/107)
* Enhance Gift Offer Feature [US121](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/121)
* Add RSpec Tests for User Model [US122](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/122)
* Add RSpec Tests for Users Controller [US126](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/126)
* Add RSpec Tests for Sessions Controller [US128](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/128)

## Problems encountered
* **Unhandled record lookup errors**: Users could encounter `ActiveRecord::RecordNotFound` errors when navigating to invalid URLS or attempted to access deleted records, resulting in application error pages rather than displaying an error message and graceful response.

* **Controller deletion edge cases**: Deleting recipients, gift lists, or events occasionally triggered foreign key or routing errors due to missing dependent associations or outdated redirects.

* **Merge conflicts affecting UI navigation**: A merge conflict unintentionally removed the overview tab, leading to broken navigation. This required a bug fix to restore a consistent app-wide gift list view.

* **Database and environment inconsistencies**: Differences between local SQLite use and production PostgreSQL behavior exposed migration and constraint issues, requiring environment-specific config fixes.

* **GiftList objects creation**: GiftList objects were not being created when adding a recipient to an existing event via the add_recipient action. Refactored the controller logic to decouple the gift list creation from instance variables, allowing the logic to be shared between the create and add_recipient actions.

* **Google Oauth**: Forgetting to add the Heroku URL to google cloud console for the Google Oauth sign-in feature to work correctly.

## Future iterations
* **Collaboration feature**: The collaborators feature introduced breaking schema and model changes as "stage 1" of the collaboration feature. Several changes to the budget feature that are not fully tested were made, and need coordination to get them to a working, tested state.

* **Test coverage expansion**: Increase automated test coverage for edges cases to prevent regressions as features expand.

## Diagrams

