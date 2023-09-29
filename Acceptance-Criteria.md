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
    > "Given a guest I want to join a chat room that my friend created <br>
    > When I get to the login <br>
    > Then there will be a form that allows users to enter the invitation code <br>
    > When I entered the code I got my friend and clicked the `Enter Room` button <br>
    > Then the website should bring me to the chat room immediately"

# Features 3:
* Send message in chat room:
  * Scenario: User wants to send some message in the chat room
    > "Given a guest I want to say something in the chat room <br>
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
    > "Given a group member I want to create a brainstorm session in the current chat room <br>
    > When I clicked on the `Go BrainStorm` button on top of the chat room window <br>
    > Then the brainstorm will be hosted in that chat room and the time counter will show on the middle top of the chat room window"
* Generate ideas privately:
  * Scenario: Sending a private idea during brainstorm session
    > "Given a shy member I want to share my idea with an anonymous"
* Set timer:
  * Scenario: Host wants to have different time limit during brainstorm
    > "Given a host of the brainstorm session I want to have different time limits on different stages <br>
    > When I clicked on the `Setting` button on the top right corner of the brainstorm session window <br>
    > Then the website should pop up a small window that shows all the settings of the brainstorm session <br>
    > When I clicked on the `Save` button on the bottom of the setting window <br>
    > Then the brainstorm sessions should update the new changes"

# Features 5:
* Voting session:
  * Scenario: User wants to vote for the ideal idea
    > "Given a group member I want to vote for the idea I liked the most <br>
    > When I clicked on the `Like` button on the idea box <br>
    > Then the system will increase the number of likes by 1 to that specific idea"
* Add opinion:
  * Scenario: User wants to leave a comment on the idea
    > "Given a picky group member I want to say something good/bad to the idea <br>
    > When I clicked on the `Comment` button below the idea box <br>
    > Then the website will show a small pop-up window that allows me to input comment <br>
    > When I finished my input and click the `Submit` button <br>
    > Then the system should upload my comment and add the comment to the corresponding idea"
* Multiple round voting:
  * Scenario: User wants to filter out more idea
    > "Given a group leader I want to have the best idea <br>
    > When I clicked on the `Next Round` button on the top right corner of the brainstorm session <br>
    > Then the system should filter out all the ideas that do not have any like on it <br>
    > Then the next round of brainstorm session starts, and all the ideas will start from zero like"

# Features 6:
* View my chat room:
  * Scenario: User wants to know how many groups exist on the list
    > "Given a logged-in user I want to know the number of groups I'm participating <br>
    > When I clicked on the `Group List` button on the top of the friend list section <br>
    > Then the website should swap the friend list to a group list and list all the groups I'm in"
* View My brainstorm session:
  * Scenario: User wants to know the result of a specific brainstorm session
    > "Given a logged-in user I want to see the result of a brainstorm session <br>
    > When I clicked the `View Result` button on the bottom right of the brainstorm session window <br>
    > Then the website will shows up all the previous brainstorm session history along with the date of the session"