# Github Process
Below are some general guidelines our team followed when using github. 
## Main Goals
* Keep repository clean of unnecessary files
* Keep main branch always working and deployable
* Use clear and consistent commit messages
* Always create pull requests, never directly push to main
## Branches
The main branch of the repository should always contain a working application for team members to develop off of. If a team member wants to begin working on the application, they should create a new branch to do so.  
Branch naming should be as follows:
* feature/feature-name
* test/test-name
* fix/fix-name
* extra/extra-task-name
## Commit Messages
Team members should practice making commits often when parts of the code are changed, so they are able to revert changes if needed. Team members should also make sure commit messages are clean and simple and explain what was changed.  
Commit messages should be as follows:  
**type(scope): short summary**
* type: (what kind of change) 
   * feature, test, bugfix, style, refactor
* scope: (where was the change made)
   * application.rb, user_controller.rb, etc.

