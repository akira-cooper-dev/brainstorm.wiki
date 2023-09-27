# Features 1:
* Create account:
  * Scenario: User creates an account by email
    > "Given that I'm a new user and I want to create an account <br>
    > When I click on the **Create Account** button <br>
    > Then the login section will swap to the register section <br>
    > When I filled in all my personal information and click on the **Submit** button <br>
    > Then the website should show a message stating that _Account created_ <br>
    > And the website will jump to the main page"
* Sign-in and Sign-out:
  * Scenario: User wants to sign in to their account
    > "Given that I'm a registered user and I want to sign in to my account <br>
    > When I entered my email and password and clicked on the **Sign in** button <br>
    > Then the website should verify my email and password, and direct me to the main page"

# Features 2:
* Create chat room:
  * Scenario: User wants to create a chat room
    > "Given a logged-in user who wants to create a chat room <br>
    > When I clicked on the **Create Room** button in the bottom right of the friend list section <br>
    > Then the website will then generate a chat room and add it to my group list"
* Add title and description:
  * Scenario: