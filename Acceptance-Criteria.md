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
    > "Given a guest and I want to join a chat room that my friend created <br>
    > When I get to the login <br>
    > Then there will be a form that allows users to enter the invitation code <br>
    > When I entered the code I got my friend and clicked the `Enter Room` button <br>
    > Then the website should bring me to the chat room immediately"

# Features 3:
* Send message in chat room:
  * Scenario: User wants to send some message in the chat room
    > "Given a guest and I want to say something in the chat room <br>
    > When I entered the chat room and clicked on the input section at the bottom of the chat room <br>
    > When I have entered the message I want to say and I clicked the `Send` button <br>
    > Then my message should show on the website and all the other group members should receive my message too"
* Send direct message:
  * Scenario: User wants to send a message to a specific user
    > "Given a logged-in user and wanna send a private message to a specific friend <br>
    > When I selected my friend from the friend list <br>
    > Then the website should bring up a window that contains the conversation I had with this specific friend <br>
    > When I typed my message in the input section at the bottom of the window and clicked the `Send` button <br>
    > Then the website should show my message on the window and my friend should also received the same message"

# Features 4:
* Create a brainstorm session:
  * Scenario: Group member wants to create a brainstorm session
    > "Given a group member and I want to create a brainstorm session in the current chat room <br>
    > When I clicked on the `Go BrainStorm` button on top of the chat room window <br>
    > Then the brainstorm will be hosted in that chat room and the time counter will show on the middle top of the chat room window"
* Generate ideas privately:
  * Scenario: Sending a private idea during brainstorm session
    > "Given a shy member and I want to share my idea with anonymous"
* Set timer:
  * Scenario: Host wants to have different time limit during brainstorm
    > "Given a host of the brainstorm session I want to have different time limits on different stages <br>
    > When I clicked on the `Setting` button on the top right corner of the brainstorm session window <br>
    > Then the website should pop up a small window that shows all the settings of the brainstorm session <br>
    > When I clicked on the `Save` button on the bottom of the setting window <br>
    > Then the brainstorm sessions should update the new changes"

# Features 5:
* Voting session:
  * Scenario: 