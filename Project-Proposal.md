# Project Proposal: Brainstorm™ Web App 

## Team Name: Dark Army 

## Group Members: Akira Cooper, Roland Fehr, Kao Yee Tsung, Ravdeep Singh 

<br>

### Vision 

Coming up with ideas as a group can be difficult. The Brainstorm™ web app seeks to simplify the process of brainstorming with multiple people in a team setting. It allows groups to seamlessly generate new ideas and solutions together. All users can host a chat room and invite others to join. From then on, group members can communicate with one another and conduct brainstorming sessions whenever they see fit, allowing them to suggest ideas and then filter these ideas through voting, targeted questions, and revision. The goal of Brainstorm™ is to provide a platform that enables groups to easily collaborate and come to a consensus on what they think is the best idea for any given project. 

<br>

### Stakeholders 

The primary stakeholders for this app are students working in a group environment. Students can benefit from the use of Brainstorm™ by streamlining the process of brainstorming to save time and work more effectively as a team. Also, the app’s brainstorming sessions are inherently anonymous, ensuring that students who struggle to express their ideas out loud can contribute to the brainstorming procedure in a more comfortable fashion. The secondary stakeholders are teachers, who can easily facilitate the use of this app for their students to help them get the ball rolling in terms of idea generation, discussion, and participation within class activities. 

<br>

### Core Features 

1) Create an account (Priority: Medium | Cost Estimate: 2 Days) 
    * Users will be able to register an account and login. Users must be logged in if they want to keep track of all the chat rooms they belong to as well as all the brainstorming sessions they have been a part of in the past. 

2) Create a chat room (Priority: High | Cost Estimate: 3 Days) 
    * Users will be able to create a chat room (with a title and description) and act as the host. Once a room is created, a numeric code will appear that can be used by other users to join the chat room. 

3) Join a chat room (Priority: High | Cost Estimate: 2 Days) 
    * Joining a room requires a user to visit the website and enter a numeric code which the host must provide to them. Once they have joined, users will be able to see the title and description of the room and a list of all the members within it. 

4) Communicate in a chat room (Priority: High | Cost Estimate: 3 Days) 
    * All users within a room will be provided with a chat box in which they can submit text to communicate with other members in the room.  

5) Create a brainstorming session (Priority: High | Cost Estimate: 5 Days) 
    * In a chat room, any user can choose to create a brainstorming session where they can generate new ideas and share them anonymously with the rest of the group. Sessions don't require time limits and can be run for as many rounds as the group desires.  

6) Filter ideas within a brainstorming session (Priority: High | Cost Estimate: 5 Days)  
    * During a session, ideas that are provided by the group can be reviewed (e.g.: list the pros and cons for each idea) and/or voted on at the end of each round. If the group decides to advance to the next round, ideas that have zero votes will be discarded. 

7) View all chatrooms and past brainstorming sessions (Priority: Medium | Cost Estimate: 3 Days) 
    * Users that are logged in will be able to see all the chat rooms they have joined and be able to easily move from one room to another. Also, a history of all the brainstorming sessions for each chat room will be available for viewing. 

8) Non-functional: the ability to respond to 100 users with 1000 requests per minute concurrently 

<br>

### Technologies 

Our team will use the following 3-tier architecture: user interface, logic, and data. The user interface for our website will be comprised of Next.js, React.js and Bootstrap, the logic layer (REST API) will be written in C# with ASP.NET Core, and the data layer will make use of MongoDB. The REST API will use services to communicate with the MongoDB database. The REST endpoints will use JSON DTO’s to communicate with the user interface, except for the real-time parts which will use SignalR. Each tier will have its own docker image, so there will be a total of 3 docker images for our testing procedure. 

<br>

### User Stories 

Feature 1: Create an account (Priority: Medium | Cost Estimate: 2 Days) 
- As a teacher or student, I want to be able to create my own account so that I can keep track of all the conversations and brainstorming sessions that I am involved in (Priority: Medium | Cost Estimate: 2 Days). 

Feature 2: Create a chat room (Priority: High | Cost Estimate: 3 Days) 
- As a teacher or student, I want to be able to create a chat room, so that I can invite others to converse and share their ideas (Priority: High | Cost Estimate: 2 Days). 
- As teacher or student, I want to be able to add a title and description for the chat rooms I create, so that chat members are aware of the purpose behind our discussions (Priority: Medium | Cost Estimate: 1 Day). 

Feature 3: Join a chat room (Priority: High | Cost Estimate: 2 Days) 
- As a student, I want to be able to join a chat room quickly and without hassle so that I have more time to work with my group (Priority: High | Cost Estimate: 2 Days). 

Feature 4: Communicate in a chat room (Priority: High | Cost Estimate: 3 Days) 
- As a student, I want to be able to send text messages to other students in a chat room so that we can discuss topics as a group (Priority: High | Cost Estimate: 2 Days). 
- As a student, I want to be able to see all the members in a chat room to ensure that my entire group is present for discussion (Priority: Medium | Cost Estimate: 1 Day). 

Feature 5: Create a brainstorming session (Priority: High | Cost Estimate: 5 Days) 
- As a teacher or student, I want to be able to start a brainstorming session at any time within a chat room (Priority: High | Cost Estimate: 2 Days).
- As a student, I want to be able to write down my ideas privately during the brainstorming session, so that I don’t distract others and others don’t distract me (Priority: High | Cost Estimate: 1 Day). 
- As a student, I want to be able to share my ideas anonymously, because I’m more comfortable sharing ideas without social pressure (Priority: High | Cost Estimate: 1 Day). 
- As a teacher or student, I want to be able to set a timer for brainstorming sessions to maintain a steady workflow (Priority: Medium | Cost Estimate: 1 Day). 

Feature 6: Filter ideas within a brainstorming session (Priority: High | Cost Estimate: 5 Days) 
- As a teacher or student, I want to be able to run a vote after group members are done brainstorming, so that the group can decide on what ideas they prefer over others (Priority: High | Cost Estimate: 2 Days).  
- As a teacher or student, I want to allow group members to share what they think are the pros and cons for each idea generated, so that they are better equipped to decide when it comes time to vote (Priority: Medium | Cost Estimate: 2 Days). 
- As a student or teacher, I want to be able to conduct multiple rounds within a single brainstorming session, so that my group can keep narrowing down what they think is best (Priority: Medium | Cost Estimate: 1 Day). 

Feature 7: View all chatrooms and past brainstorming sessions (Priority: Medium | Cost Estimate: 3 Days) 
- As a student or teacher, I want to be able to see all the chatrooms I belong to so I can switch between conversations easily (Priority: Medium | Cost Estimate: 2 Days) 
- As a student, I want to be able to see the results for all past brainstorming sessions so I can keep a record of activity for group projects (Priority: Low | Cost Estimate: 1 Day). 

 