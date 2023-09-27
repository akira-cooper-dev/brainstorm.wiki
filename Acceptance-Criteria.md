# Features 1:
* Create account:
  * Scenario: User creates an account by email
    > "Given that I'm a new user and I want to create an account <br>
    > When I click on the `Create Account` button <br>
    > Then the login section will swap to the register section <br>
    > When I filled in all my personal information and click on the `Submit` button <br>
    > Then the website should show a message stating that _Account created_ <br>
    > And the website will jump to the main page"
* Sign-in and Sign-out:
  * Scenario: User wants to sign in to their account
    > "Given that I'm a registered user and I want to sign in to my account <br>
    > When I entered my email and password and clicked on the `Sign in` button <br>
    > Then the website should verify my email and password, and direct me to the main page"

# Features 2:
* Create chat room:
  * Scenario: User wants to create a chat room
    > "Given a logged-in user who wants to create a chat room <br>
    > When I clicked on the `Create Room` button in the bottom right of the friend list section <br>
    > Then the website will then generate a chat room and add it to my group list"
* Add title and description:
  * Scenario: User wants to add information to the chat room
    > "Given a host of the group room and I want to add information to the group room <br>
    > When I clicked on the `Setting` button in the top right corner of the group chat room window <br>
    > Then the website should pop up a small window that allows me to add/modify the chat room title and the description <br>
    > When I clicked on the `Confirm` button <br>
    > Then the website should display the chat room name and description correctly on the chat room window"
* Join chat room:
  * Scenario: User wants to join a specific chat room
    > "Given" 