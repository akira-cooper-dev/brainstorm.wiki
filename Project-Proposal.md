## App Name: Brainstorm™

## Team Name: Dark Army 

## Team Members: Akira Cooper, Roland Fehr, Kao Yee Tsung, and Ravdeep Singh 

<br>

### Our Vision

Producing ideas to solve problems can often be difficult. The Brainstorm™ web app seeks to simplify the process of brainstorming with people in a team setting. It allows groups to seamlessly generate innovative ideas and solutions together. All users can host a chat room and invite others to join. Group members can communicate and conduct brainstorming sessions allowing them to suggest and filter their ideas through voting, targeted questions, and revision. Brainstorm™ aims to provide a platform to teams for collaboration, brainstorming, and forming a consensus on the best idea for any project. 

<br>

### Stakeholders 

The primary stakeholders of our app are students and work-related teams who need a platform to collaborate online as well as teachers wanting to make their courses more interactive. They will benefit from Brainstorm™ by streamlining the brainstorming process, allowing them to work more effectively as a team. Additionally, the ability to share ideas anonymously can be beneficial for those who aren’t comfortable sharing their ideas out loud and in person.

<br>

### Core Features 

1) User Accounts (Priority: Medium | Cost Estimate: 3 Days) 
    * Users can sign up, sign in, and sign out with their own personal accounts. 

2) Chat System (Priority: High | Cost Estimate: 10 Days) 
    * A user can host a chat room and specify a discussion agenda. Once a room is created, a private key will be generated that can be used to invite other people to the chat room. All members in the chat room can send messages in a shared chat box, and direct messages can be sent to the host. 

3) Brainstorming Session (Priority: High | Cost Estimate: 5 Days) 
    * In any chat room, users can choose to create a brainstorming session where they can generate and share ideas as a group. Users can choose to share their ideas anonymously. They can also set a timer for each round pertaining to a single brainstorming session. 

4) Idea Filtration (Priority: High | Cost Estimate: 5 Days)  
    * During a session, ideas that are provided by the group can be reviewed and/or voted on at the end of each round. Users will be able to like, dislike and share opinions on other group members' ideas to help them select the best ideas efficiently. Users can have multiple voting rounds to narrow down their preferences as a group. 

5) Chat and Session Management (Priority: Medium | Cost Estimate: 3 Days) 
    * Logged in users will be able to see all the chat rooms they have joined and be able to easily move from one room to another. Also, a history of all the brainstorming sessions for each chat room will be available for viewing. 

6) Non-functional: the ability to respond to 100 users with 1000 requests per minute concurrently 

<br>

### Technology 

We will use a 3-tier architecture: user interface, logic, and data. The user interface for our website will be comprised of React.js and Bootstrap, the logic layer (REST API) will be written in C# with ASP.NET Core, and the data layer will make use of MongoDB. The REST API will use services to communicate with the MongoDB database and send BSON back and forth. The REST endpoints will use JSON DTO’s to communicate with the user interface, except for the real-time parts which will use SignalR. Each tier will have its own docker image, so there will be 3 docker images for our testing procedure. 

<br>

### User Stories 

User Accounts (Feature 1) 
* __Create Account__: As a user, I want to be able to create my account to keep track of my conversations and brainstorming sessions. (Priority: Medium | Cost: 2 Days).
* __Sign In and Sign Out__: As a user, I need to be able to sign in and sign out from the web app. (Priority: Medium | Cost: 1 Day). 

Chat System (Feature 2) 
* __Create Chat Session__: As a user, I want to be able to create a chat session with my team to converse and share ideas. (Priority: High | Cost: 2 Days). 
* __Add Title and Description__: As a user, I want to be able to add a title and description for my chat rooms, so that chat members are aware of the purpose behind our discussions. (Priority: Medium | Cost: 1 Day). 
* __Join Chat__: As a user, I want to be able to join a chat room quickly and hassle-free. (Priority: High | Cost: 2 Days). 
* __Send Messages in Chat Room__: As a team member, I want to be able to send messages in chat rooms to discuss topics in a group. (Priority: High | Cost: 2 Days). 
* __Send Direct Messages__: As a team member, I want to be able to send direct messages directly to the chat host. (Priority: Low | Cost: 2 Days). 
* __View Chat Members__: As a team member, I want to be able to see other participating members in the chat room. (Priority: Medium | Cost: 1 Day). 

Brainstorming Sessions (Feature 3) 
* __Create a Brainstorm Session__: As a team member, I want to be able to start a brainstorming session with my team at any time within a chat room. (Priority: High | Cost Estimate: 2 Days). 
* __Create Ideas Privately__: As a team member, I want to be able to create my ideas privately during the brainstorming session. (Priority: High | Cost Estimate: 1 Day). 
* __Anonymous Idea Sharing__: As a team member, I want to be able to share my ideas anonymously, because I am more comfortable sharing ideas without social pressure. (Priority: High | Cost Estimate: 1 Day). 
* __Set Timer__: As a user I want to be able to set a timer for brainstorming sessions to maintain a steady workflow. (Priority: Medium | Cost Estimate: 1 Day). 

Idea Filtration (Feature 4) 
* __Voting Sessions__: As a team member, I want to be able to vote on my team’s ideas so that the group can filter the best ideas. (Priority: High | Cost Estimate: 2 Days).  
* __Add Opinions__: As a team member, I want other group members to share their opinions on my ideas. (Priority: Medium | Cost Estimate: 2 Days). 
* __Like/Dislike__: As a team member, I want other group members to be able to like or dislike my ideas. (Priority: Low | Cost Estimate: 1 Day). 
* __Multiple Rounds of Voting__: As a team member, I want to be able to conduct multiple rounds within a single brainstorming session, so that my group can narrow down the best ideas. (Priority: Medium | Cost Estimate: 1 Day). 

Chat and Session Management (Feature 5) 
* __View My Chatrooms__: As a team member or teacher, I want to be able to see all the chat rooms I belong to so I can easily switch between conversations. (Priority: Medium | Cost Estimate: 2 Days) 
* __View My Brainstorm Sessions__: As a student, I want to be able to see the results for all past brainstorming sessions so I can keep a record of activity for group projects. (Priority: Low | Cost Estimate: 1 Day). 
 