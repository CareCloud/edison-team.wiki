# New Feature / Bug Fix
A new feature or bug fix will be presented to the team. A Epic will be created for the bug fix or feature to be worked on. The team will spike into what is needed to fix the bug or implement the feature.

Features and bug fixes will be split between the backend and front end teams. If an api is to be worked on the front end and backend teams will work together.

The engineering team should have a design page and present it to the entire team. The design page should be on confluence. The design should include the workflow from beginning to end and cover what code will be updated or added via sudo code. Once the engineers design is approved by the entire team we will create jiras based off the design.

# Jira Tickets
Each jira ticket should be broken down into small enough chunks to be completed in 3 days or less. The jira ticket will have a description of the work to be done, and the acceptance criteria for completing the work. Most of the time the acceptance criteria will be tests to prove the work done in the description works as intended.

# Jira assignment
Will be done based off engineering capacity, and assigned during sprint planning. 

# Creating a branch
A engineer will clone a project, and create a branch named after the jira ticket and a brief descriptive words.` Example GE-1968-RefactorBussinessClient`. Push the branch to origin and begin the jira task.

# Create a PR
After the work has been completed and the last commit is pushed to a task branch open a PR to the develop branch. When opening a PR be sure to fill out the description. The description should include what was changed, why it was changed, and the purpose of the change. Example. `Updating Edison to support claim status response. Our consumers need the ability to get a status response on a claim by the claims ID. Added a new route to the Edison api that takes in a claims id, fetch the claim from the db and pass it to Edison core to retrieve the claims status.  `

Tests should be written and passing to confirm the change is working. If the project fails to compile or tests are not passing a PR should never be approved. If everything compiles, tests pass and two reviewers have approved the code the branch should be squashed merged to the develop branch and the personal branch deleted. 