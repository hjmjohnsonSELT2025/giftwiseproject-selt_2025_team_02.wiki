# Sprint 2 Summary
In Sprint 2, our group worked on getting all the basic features and models of our application implemented. Since we had already implemented our gift recipient model in Sprint 1, in this sprint we implemented the gift, event, and budget models. The application is now able to create & show user profiles, create and view events, attach recipients and gifts to those events, track budgets at the event & recipient level, and use AI to ask questions about recipients to learn their likes and dislikes.  

## Overall Summary
This sprint focused on making sure the all the basic features of the application were implemented, to make the application a true gift-giving app. We had to first begin by adding a user sign-up method. We then added a user profile section where users can view their information and an update profile section so they can edit their details. We added an `Event` model that lets users create events, view them, and add recipients to each event. We also added a `Gift` model so gifts can be associated with specific recipients instead of just being suggestions.

A big milestone we accomplished was adding AI questions to our app. The system now asks the user a series of questions about each recipient and uses those responses to determine their likes and dislikes. We also implemented an `EventRecipientBudget` model that tracks how much is budgeted and spent for each recipient at each event, tied together with the event’s total budget. Together, these features make the app feel much closer to the Giftwise vision our team was initially aiming for.

We also took a stab at implementing a system where the user can find the cheapest price for a gift. When creating a certain gift the user automatically gets a table of unique stores and prices for each gift. They can compare prices and are provided with links to buy the item. This could be improved later by adding refresh feature that will update the latest pricing every day or on command. We also hope to add a gift watch section on the home page that shows low prices for highly sought after gifts as well as email or text notifications. 

Next sprint, we plan to focus more on polishing the UI and UX and making the navigation between events, recipients, and gifts smoother. We also want to improve validation by adding more tests around the new models and controllers. We wish we could have done more styling and testing this sprint, but getting the core models and flows in place took priority.

## User Stories Accomplished
* User Sign-up (US1)
* Profile Editing (US4)
* Assign Person to Event (US10)
* Create Event (US12)
* Delete Event (US13)
* Edit Event (US14)
* View Event (US15)
* Set Event Budget (US22)
* Get AI Gift Suggestions (US28)
* AI uses Profile and Event Information (US29)
* AD Doesn't Suggest Bad Gifts (US33)
* AI Saves Previous Suggestions (US30)
* Set Personal Budget (US23)
* Add Offers for a Gift [US69](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_02/issues/69)

## Problems encountered and future action
* The user navigation for our app has become nested, we aim to refactor in next sprint to make it more centralized and user friendly
* We believe this is because we are not spending enough time talking about where certain functionality should happen in our app, and what is connected. 
* We will solve this by drawing more LoFi sketches out and planning some refactoring of the database

## Diagrams
* Giftwise Main Flow UML diagram as of Sprint 2 (click image to enlarge)
[![2025 11 24_Giftwise_Main_Flow_with_Google_Oauth](https://github.com/user-attachments/assets/b2bae980-9735-4669-9ad8-1abe20125c4e)](https://github.com/user-attachments/assets/b2bae980-9735-4669-9ad8-1abe20125c4e)

