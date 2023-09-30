# Feature 1:
* Create account:
  * Scenario: User creates an account by email
    > "Given that I'm a new user and I want to create an account <br>
    > When I click on the `Create Account` button <br>
    > Then the login section will swap to the register form <br>
    > When I filled in all my personal information and click on the `Submit` button <br>
    > Then the website should show a message stating that _Account created_ <br>
    > And the website will jump back to the home page"
* Sign-in and Sign-out:
  * Scenario: User wants to sign in to their account
    > "Given that I'm a registered user and I want to sign in to my account <br>
    > When I enter my email and password and click on the `Sign in` button <br>
    > Then the website should verify my email and password, and direct me to the main user page"

# Feature 2:
* Create chat room:
  * Scenario: User wants to create a chat room
    > "Given that I'm a logged-in user who wants to create a chat room <br>
    > When I click on the `Create Room` button in the bottom right of the friend list section <br>
    > Then the website will generate a chat room and add it to my conversations list"
* Add title and description:
  * Scenario: User wants to add information for a chat room
    > "Given that I'm a host of the chat room and I want to add information to the chat room <br>
    > When I click on the `Setting` button in the top right corner of the group chat room window <br>
    > Then the website should pop up a small window that allows me to add/modify the chat room title and the description <br>
    > When I click on the `Confirm` button <br>
    > Then the website should display the chat room name and description correctly on the chat room window"
* Join chat room:
  * Scenario: User wants to join a specific chat room
    > "Given that I'm a guest and I want to join a chat room that my friend created <br>
    > When I get to the home page (or if I'm already signed in) <br>
    > Then there will be a text field that allows users to enter the invitation code <br>
    > When I enter the code and click the `Enter Room` button <br>
    > Then the website should bring me to the chat room immediately"

# Feature 3:
* Send a message in chat room:
  * Scenario: User wants to send a message in the chat room
    > "Given that I'm a guest and I want to say something in a chat room <br>
    > When I enter the chat room and click on the text box at the bottom of the chat room <br>
    > And when I have entered the message I want to send and I click the `Send` button <br>
    > Then my message should show up in the chat room and all the other group members should be able to read it"
* Send a direct message:
  * Scenario: User wants to send a direct message to a friend in a chat room
    > "Given that I'm a logged-in user and I want to send a private message to my friend <br>
    > When I select my friend from the chat members list <br>
    > Then a small drop-down window should appear that shows the option `Send Direct Message` <br>
    > When I click on this option, a new chat box should appear in the `Direct Messages` tab <br>
    > And when I enter and submit my message in the chat box, my friend should be able to see it"
* View chat room members
  * Scenario: User wants to see the list of members in a chat room
    > "Given that I'm a user in a chat room and I want to see all the members in the chat room <br>
    > When I look to the right hand side of the chat room window <br>
    > I should see a column that contains a vertical list of all the members"

# Feature 4:
* Create a brainstorm session:
  * Scenario: Group member wants to create a brainstorm session
    > "Given that I'm a group member I want to create a brainstorm session in the current chat room <br>
    > When I clicked on the `Create BrainStorm Session` button on the top right corner of the chat room window <br>
    > Then the brainstorm session will be begin in a new window that appears in the middle of my screen"
* Generate ideas privately:
  * Scenario: Group member begins to generate ideas in a brainstorming session
    > "Given that I'm a group member in a brainstorming session and the session has just started <br>
    > When I type my ideas in the text box and submit them <br>
    > I should only be able to see my list of ideas until the timer runs out or the host chooses to end the round"
* Anonymous idea sharing:
  * Scenario: Group member doesn't want their name to appear for their ideas in a brainstorming session
    > "Given that I'm a shy group member in a brainstorming session <br>
    > Before a session round begins, there should be a checkbox that says `Stay Anonymous` on the bottom right corner of the session window <br>
    > And when I click on the checkbox, all my ideas that I submit will have the author name `Anonymous` attached to them at the end of each round"
* Set timer:
  * Scenario: Host wants to have different time limit during a brainstorming session
    > "Given that I'm a host of the brainstorm session and I want to have different time limits for each round <br>
    > When I click on the `Set Timer` button at the top-right corner of the session window <br>
    > Then a small section should appear underneath it where I can type in a number <br>
    > And when I click on the 'Start' option for this section <br>
    > Then the timer should appear at the top-right corner and update every second it goes down"

# Feature 5:
* Voting session:
  * Scenario: User wants to vote for the best idea
    > "Given that I'm a group member and I want to vote for the ideas I like the most <br>
    > When I click on the `Like` button on the idea box <br>
    > Then the system will increase the number of likes by 1 for that specific idea"
* Add opinion:
  * Scenario: User wants to leave a comment on an idea
    > "Given that I'm a group member and I want to provide criticism for an idea put forth by someone else <br>
    > When I click on the `Comment` button below the idea box <br>
    > Then the website will show a small pop-up window that allows me to input a comment <br>
    > When I finish typing my comment in and click the `Submit` button <br>
    > Then the system should upload my comment and add the comment to the corresponding idea for everyone else to see"
* Multiple rounds of voting:
  * Scenario: User wants to conduct multiple rounds to get only a handful of ideas
    > "Given that I'm a group leader and I want to narrow down the list of ideas to only a few <br>
    > When I click on the `Next Round` button on the top right corner of the brainstorm session window <br>
    > Then the system should filter out all the ideas that do not have any likes <br>
    > And when the next round starts, all the ideas with likes from the previous round will remain, but now with zero likes"

# Feature 6:
* View my chat rooms:
  * Scenario: User wants to switch from one chat room to another
    > "Given that I'm a logged-in user and I want to move from one chat room to another <br>
    > When I look at the `All Chatrooms` section at the left hand side of the screen <br>
    > Then there should be a vertical list of all the chat rooms I belong to, each with a bubble icon <br>
    > And when I click on a bubble icon, the chat room box in the middle of the screen should show all the messages for that chat room"
* View my brainstorm sessions:
  * Scenario: User wants to know the result of a previous brainstorm session
    > "Given that I'm a logged-in user and I want to see the result of a brainstorm session <br>
    > When I clicked the `View Brainstorm Results` tab on the left side of the screen <br>
    > Then there should be a vertical list of all my past brainstorming session results, ordered from newest to oldest"