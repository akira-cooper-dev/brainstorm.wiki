# App Name: Brainstorm™
## Team Name: Dark Army 
## Team Members: Akira Cooper, Roland Fehr, Kao Yee Tsung, and Ravdeep Singh 

<br>

### Our Vision 
Producing ideas to solve problems can often be difficult. The Brainstorm™ web app seeks to simplify the process of brainstorming with others in a team setting. It allows groups to seamlessly generate innovative ideas and solutions together. All users can host a chat room and invite others to join. Group members can communicate and conduct brainstorming sessions, allowing them to suggest and filter their ideas through voting, critique, and revision. Brainstorm™ aims to provide a platform to teams for collaboration, brainstorming, and forming a consensus on the best idea for any project. 

<br>

### Stakeholders 
The primary stakeholders for our app are students who are looking to work with others on a team project and facilitate group discussions. Brainstorm™ provides utility for students because it streamlines the brainstorming process, encouraging participation and allowing them to work more effectively in a team setting. Additionally, the ability to share ideas anonymously can be beneficial for those who aren’t comfortable sharing their ideas out loud and in person. 

<br>

### Core Features 

1) User Accounts (Priority: Medium | Cost Estimate: 3 Days) 
    - Users can sign up, sign in, and sign out with their own personal accounts. 

2) Create Chat Room (Priority: High | Cost Estimate: 5 Days) 
    - A user can host a chat room and specify a discussion agenda. Once a room is created, a numeric code will be generated that can be used to invite other people to the chat room. 

3) Real-Time Communication (Priority: High | Cost Estimate: 5 Days) 
    - All users in a chat room will be able to send messages to one another in real-time through a shared chat box. Direct messages can be sent to a chat member to maintain discretion. 

4) Brainstorming Session (Priority: High | Cost Estimate: 5 Days) 
    - In any chat room, users can choose to create a brainstorming session where they can generate and share ideas as a group. Users can choose to share their ideas anonymously. They can also set a timer for each round pertaining to a single brainstorming session. 

5) Idea Filtration (Priority: High | Cost Estimate: 5 Days)  
    - During a session, ideas that are provided by the group can be reviewed and/or voted on at the end of each round. Users can share their opinions (such as providing a pros and cons list for each idea) on other group members' ideas to help them select the best ideas efficiently. Users can have multiple voting rounds to further narrow down their preferences as a group. 

6) Chat and Session Management (Priority: Medium | Cost Estimate: 3 Days) 
    - Logged in users will be able to see all the chat rooms they have joined and be able to easily move from one room to another. Also, a history of all the brainstorming sessions for each chat room will be available for viewing. 

7) Non-functional: the ability to respond to 20 users with 200 requests per user per minute (4000 total concurrent requests per minute)

<br>

### Technology 
We will use a 3-tier architecture: user interface, logic, and data. The user interface for our website will be comprised of React.js, the logic layer (REST API) will be written in C# with ASP.NET Core, and the data layer will make use of MongoDB. The REST API will use services to communicate with the MongoDB database through BSON data. The REST endpoints will use JSON DTO’s to communicate with the user interface, except for the real-time parts which will use SignalR. Each tier will have its own docker image, so there will be a total of 3 docker images for our testing procedure. 

<br>

### User Stories 

User Accounts (Feature 1) 
* __Create Account__: As a user, I want to be able to create an account to keep track of my conversations and brainstorming sessions. (Priority: Medium | Cost: 2 Days). 
* __Sign In and Sign Out__: As a user, I need to be able to sign in and sign out from the web app. (Priority: Medium | Cost: 1 Day). 

Create Chat Room (Feature 2) 
* __Create Chat Room__: As a student, I want to be able to create a chat room to converse and share ideas with my group. (Priority: High | Cost: 2 Days). 
* __Add Title and Description__: As a student, I want to be able to add a title and description for my chat rooms, so that group members that join are aware of the purpose behind our discussions. (Priority: Medium | Cost: 1 Day). 
* __Join Chat__: As a user, I want to be able to join a chat room quickly and hassle-free. (Priority: High | Cost: 2 Days). 

Real-time Communication (Feature 3) 
* __Send Messages in Chat Room__: As a student, I want to be able to send messages in chat rooms to discuss topics with group members. (Priority: High | Cost: 2 Days). 
* __Send Direct Messages__: As a student, I want to be able to send direct messages to any group member, so that I can discuss things with them privately. (Priority: Low | Cost: 2 Days). 
* __View Online Members__: As a student, I want to be able to see the names of group members in a chat room. (Priority: Medium | Cost: 1 Day). 

Brainstorming Sessions (Feature 4) 
* __Create a Brainstorm Session__: As a student, I want to be able to start a brainstorming session with my group at any time within a chat room. (Priority: High | Cost Estimate: 2 Days). 
* __Generate Ideas Privately__: As a student, I want to be able to generate ideas privately during the brainstorming session to avoid distractions. (Priority: High | Cost Estimate: 1 Day). 
* __Anonymous Idea Sharing__: As a student, I want to be able to share my ideas anonymously, because I am more comfortable sharing ideas without social pressure. (Priority: High| Cost Estimate: 1 Day). 
* __Set Timer__: As a student, I want to be able to set a timer for brainstorming sessions to maintain a steady workflow within my group. (Priority: Medium | Cost Estimate: 1 Day). 

Idea Filtration (Feature 5) 
* __Voting Sessions__: As a student, I want to be able to vote on ideas, so that I can contribute to preserving the best ideas. (Priority: High | Cost Estimate: 2 Days).  
* __Add Opinions__: As a student, I want other group members to be able to share their opinions on my ideas. (Priority: Medium | Cost Estimate: 2 Days). 
* __Multiple Rounds of Voting__: As a student, I want to be able to conduct multiple rounds within a single brainstorming session, so that my group can further narrow down the best ideas. (Priority: Medium | Cost Estimate: 1 Day). 

Chat and Session Management (Feature 6) 
* __View My Chatrooms__: As a user, I want to be able to see all the chat rooms I belong to, so I can easily switch between conversations. (Priority: Medium | Cost Estimate: 2 Days) 
* __View My Brainstorm Sessions__: As a student, I want to be able to see the results for all past brainstorming sessions, so I can keep a record of activity for group projects. (Priority: Medium | Cost Estimate: 1 Day).

<br>

### Acceptance Criteria
To view the acceptance criteria, click [here](https://github.com/nagaokakid/brainstorm/wiki/Acceptance-Criteria).