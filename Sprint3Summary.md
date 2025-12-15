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

* **Collaboration feature**: Because we were designing the app exclusively around a single user, the switch to a collaborative app was very challenging; We had to rethink what events truly were. Events were no longer lists of recipients that users owned, but a copy of that recipient snapshotted into the event. This would be so that collaborators added to events are not able to modify other users' recipient maliciously or accidentally. This complicated things since much of our infrastructure was centered on operating on recipients instead of event recipients.

## Future iterations


* **Test coverage expansion**: Increase automated test coverage for edges cases to prevent regressions as features expand.

* **Editing Event Recipients**: Collaborators and Users should be able to edit the event user profiles on an event. Note that this would be modifying the copy of some recipient, not the source recipient (that a user owns).

* **AI Suggestions for Specific Gift Lists**: We started with AI suggestions being in the recipient page, but during this sprint we realized they should be part of gift lists, so that they can access all the context related to the things that are associated with that gift list: event, recipient profile, etc.

* **Approving or Rejecting AI Suggestions**: Eventually we would like to be able to have the user check a box next to each AI suggestion, so that it would automatically be dropped into the ideas status of a gift into a giftlist. Currently, the user has to enter in gift suggestions manually.

* **Save-back for event recipients**: We wanted, once you were able to edit an event recipient, an easy way to save the changes to that copy of the upstream recipient (think merging a fork in git). This was partially implemented in the backend, but since the event recipients were effectively immutable (could not edit) the feature was never given an interface in the UI

## Diagrams

