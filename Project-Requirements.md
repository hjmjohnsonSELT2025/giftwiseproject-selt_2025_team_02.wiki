# Project Requirements
For this project, our team was presented with a list of requirements from the user for the Gift Wise app. Using these requirements, our team came up with user stories to fit each requirement. These user stories were then assigned to team members throughout the development process to ensure all requirements got implemented. Below you will find an overview of the requirements presented to our team, the user stories we created, and how they worked together to make our final product.

## Given Requirements
These are the requirements that were given to us by the user:

### A. User Authentication and Account Management  
   * Implement a login/logout and signup screen.
   * Each user must have an account with saved information about the user
who owns each account. The user’s information should include items
that would be important for an LLM to suggest appropriate gifts from this
user (I.e., account owner’s name, age, occupation, hobbies, likes,
dislikes).
   * Consider implementing features such as session management, password hashing, and profile customization.  
### B. Recipients  
  * Create persistent recipient information that includes details important
for an LLM to suggest suitable gifts to this user. (recipient’s name, age,
occupation, hobbies, likes, dislikes, etc).  
### C. Events  
  * Create events (for example, a subset or superset of name, length,
location, visibility, date, or theme)
  * Recipients may be assigned to events, and gift givers can confirm gift
purchases.
  * Hide gift ideas from recipients    
### D. Recipient/Event Items Gift Ideas & Purchase Tracking
  * Items for managing gift giving should include workflow tasks For
example, some potential ideas are:
    * For recipients, maintain a backlog of ideas (titles, notes, URLs)
    * Mark idea status (idea, backlogged, purchased, delivered, wrapped,
liked)
    * Budget guardrails  
### E. Gift Suggestions
  * Develop a method for suggesting gifts for individuals. It could be done
using generative AI.
  * Suggestions can be based on:
    *  Event context (e.g., location, time of year, significance).
    * User preferences or backgrounds.
  * Provide a certain number of suggestions
  * Cache suggestions  
### F. Notifications & Reminders
  * Email or notification system  
### G. Collaborations
  * Comment threads for events or recipient ideas
  * Visibility rules so recipients can’t see their gift  
### H. Potential Advanced Features
  * Optimal Item Pricing: Implement a system to determine the cheapest
method of purchasing a gift
  * User Communication: Implement a method of user direct messaging
  * Wish lists: Users can add items to their wish lists that are available to
view by gift givers
  * The application should be able to maintain budgets at the event and
recipient level, as well as deliver timely reminders and digests.

## User Stories
### 1. Successful Sign-up with Third-Party authentication  
As a gift giver (user),

I want to be able to sign up using Google credentials,

So that I can successfully create an account.
### 2. Sucessful Sign-In
As a returning GiftWise user,

I want sign in with my credentials,

So that I can access my personal homepage after signing in.
### 3. Unsuccessful Sign-In
As a user,

I want to see an error when I enter the wrong password,

So that I know to retry entering my password or reset it.
### 4. Profile Editing
As a GiftWise user,

I want to update my profile information (age, hobbies, likes, dislikes),

So that gift suggestions for me become more personalized.
### 5. Stay Logged In
As a GiftWise app user,

I want my logged in session to persist until I log out,

So that I don't have to repeatedly log in.
### 6. Password Hash Storage
As the GiftWise app,

I want to hash stored passwords

So that user credentials are secure.
### 7. Add Friend
As a user,

I want add a friend or gift recipient with details (name, age, likes, dislikes, etc.),

So that I can get gift suggestions and track gifts for them.
### 8. Edit Friend
As a user,

I want to update a friend's profile with preference changes,

So that gift suggestions are more accurate.
### 9. Delete Friend
As a user

I want delete a friend or gift recipient,

So that my friends list is up to date.
### 10. Assign Person to Event
As a user,

I want to assign a friend or gift recipient to an event,

So that I can plan gift buying for the event.
### 11. Hide Gifts
As a gift giver,

I want to hide gift ideas from friends and recipients,

So that they don't know the gifts they are receiving.
### 12. Create Event
As a gift giver,

I want to create an event with details,

So that I can plan gifts for the event.
### 13. Delete Event
As a gift giver,

I want to delete an event,
**And automatically remove them from my calendar or schedule,"

So that my calendar and schedule do not show events that I do not want to plan for.
### 14. Edit Event
As a user,

I want to edit event details,

So that I can better plan gifts for events.
### 15. View Events
As a gift giver,

I want to view my upcoming events for this week,

So that I can prioritize which events to get gifts for sooner.
### 16. Add Gift
As a gift giver,

I want to assign a gift idea and details specific to a friend or recipient

So that I can compare ideas and purchase gifts for that person.
### 17. Rank Gifts
As a gift giver,

I want to rank gift ideas specific to a particular recipient,

So that I can compare gift ideas.
### 18. View Gift History
As a gift giver,

I want see what gifts I've already gotten a friend or recipient,

So that I don't get them the same gift again.
### 19. Identify Bad Gift Ideas
As a gift giver,

I want to mark bad gift ideas as bad,
And not be suggested bad gift ideas again,

So that I get better ideas of how to give my gifts.
### 20. Add Event Collaborators
As a gift giver,

I want invite other GiftWise users to collab on an event,

So that we can coordinate gift giving.
### 21. Event Reminder
As a gift giver,

I want to receive an event reminder at least a week before the event,

So that I can get gifts in time before the event.
### 22. Set Event Budget
### 23. Set Personal Budget
### 24. Over Budget Warning
### 25. Budget Deduction
### 26. Purchase Confirmation
### 27. Anonymous Gift Giving
### 28. Get AI Suggestions
### 29. AI Uses Profile & Event Info
### 30. AI Doesn't Suggest Duplicates
### 31. Home Page: Show Calendar
### 32. Home Page: Budget Overview
### 33. AI Doesn't Suggest Bad Gifts
### 34. Gift Status
### 35. Unwish a Gift
### 36. Log Out Safely
### 37. Homepage Landing
### 38. Success & Error Messages for Log-In


## Requirement Traceability Matrix

| Requirement ID | Requirement | User Story ID | User Story | Test ID | Test |
|---|---|---|---|---|---|
| A   | User Authentication & Account Management | ? | ? | ? | ? |
| A.a | Implement a login/logout signup screen | ? | ? | ? | ? |
| A.b | Each user must have an account with saved information about the user who owns each account | ? | ? | ? | ? |
| A.c | Implement features such as session management, password hashing, and profile customization | ? | ? | ? | ? |
| B   | Recipients | ? | ? | ? | ? |
| B.a | Create persistent recipient information including details needed for gift suggestions (name, age, occupation, hobbies, likes, dislikes, etc.) | ? | ? | ? | ? |
| C   | Events | ? | ? | ? | ? |
| C.a | Create events (e.g., name, length, location, visibility, date, theme) | ? | ? | ? | ? |
| C.b | Allow recipients to be assigned to events and gift givers to confirm gift purchases | ? | ? | ? | ? |
| C.c | Hide gift ideas from recipients | ? | ? | ? | ? |
| D   | Recipient/Event Gift Ideas & Purchase Tracking | ? | ? | ? | ? |
| D.a | Provide items/workflow tasks for managing gift giving | ? | ? | ? | ? |
| D.b | For recipients, maintain a backlog of ideas (titles, notes, URLs) | ? | ? | ? | ? |
| D.c | Mark idea status (idea, backlogged, purchased, delivered, wrapped, liked) | ? | ? | ? | ? |
| D.d | Support budget guardrails | ? | ? | ? | ? |
| E   | Gift Suggestions | ? | ? | ? | ? |
| E.a | Develop a method for suggesting gifts for individuals (e.g., using generative AI) | ? | ? | ? | ? |
| E.b | Base suggestions on event context (location, time of year, significance) and user preferences/backgrounds | ? | ? | ? | ? |
| E.c | Provide a certain number of suggestions per request | ? | ? | ? | ? |
| E.d | Cache gift suggestions | ? | ? | ? | ? |
| F   | Notifications & Reminders | ? | ? | ? | ? |
| F.a | Implement an email or notification system | ? | ? | ? | ? |
| G   | Collaborations | ? | ? | ? | ? |
| G.a | Support comment threads for events or recipient ideas | ? | ? | ? | ? |
| G.b | Enforce visibility rules so recipients can’t see their own gifts | ? | ? | ? | ? |
| H   | Potential Advanced Features | ? | ? | ? | ? |
| H.a | Optimal item pricing: determine the cheapest method of purchasing a gift | ? | ? | ? | ? |
| H.b | User communication: implement direct messaging between users | ? | ? | ? | ? |
| H.c | Wish lists: users can add items to wish lists that are viewable by gift givers | ? | ? | ? | ? |
| H.d | Maintain budgets at event and recipient level and deliver timely reminders and digests | ? | ? | ? | ? |
