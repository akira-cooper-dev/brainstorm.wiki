# SPRINT 1

#### Sept 12, 2023 at 12:30 pm
Attendance: All

Discussion
- Self introductions; discuss our strengths and weaknesses in regards to programming and software engineering
- Set up discord server and ensure all members are in it
- Discuss available times during the week for future meetings
- Decided we will likely use Django framework

To-Do
- Narrow down ideas for project
- Finalize decision on framework
- Organize discord (new channels, post resources, etc.)
---
#### Sept 14, 2023 at 12:20 pm
Attendance: All

Discussion
- Came up with ideas for project: budget planner, personal goal setter, finding housing for international students, and brainstorm ideas as a group
- Discussed what we like and do not like about project ideas
- Confirmed we will use Django framework moving forward
- Finalization of project idea will be decided next week

To-Do
- Choose the most preferred project idea out of the ones we suggested today
- Create GitHub repo
---
#### Sept 19, 2023 at 12:20 pm
Attendance: All

Discussion
- Decided our project will focus on creating a web app for brainstorming as a group (much like Mentimeter, where people can write text and vote on what they prefer)
- Created GitHub repo and invited all members
- Rough draft created for project proposal

To-Do
- Finish project proposal
- Come up with possible features and user stories
---
#### Sept 20, 2023 at 8 pm
Attendance: 3/4

Discussion
- Decided to switch our framework: Visual Studio (C# and ASP.NET Core 7) for the backend, React for the frontend, and PostgreSQL for database
- Rough sketches made for architecture diagram
- Appointed Akira as liaison for TA contact and meetings
- Created shareable docs for project proposal and architecture diagram
- Reviewed Sprint 1 rubric and created to-do list in Discord

To-Do
- Set meeting with TA
- Project proposal
- Project power point slides for presentation
- Architecture diagram
- New branch for repo w/ visual studio packages
- User stories as issues on GitHub
---
#### Sept 22, 2023 at 3:30 pm
Attendance: All

Discussion
- Decided that our project foundation will be to build a chat room with brainstorming capabilities
- New framework setup: Next.js and React for frontend, C# and ASP.NET for REST API, and MongoDB for database
- Changes need to be made to project proposal and issues on GitHub to reflect changes in project foundation and framework
- Overview of what core features we want to include, and how user stories should be written

To-Do
- Follow this schedule to complete work before deadlines next week:
    - Sunday -> project proposal
    - Monday -> architecture diagram
    - Tuesday -> presentation slides
    - Wednesday -> everything on GitHub (issues, README, etc.)
---
#### Sept 26, 2023 at 7 pm
Attendance: All

Discussion
- Decided to use only React.js for frontend framework
- Reviewed features and user stories
- Decided to break down "chat system" feature into two distinct features
- Outlined changes needed for user stories
- Organized and assigned workload for Powerpoint presentation
- Reviewed prototypes for our app, made by Ravdeep

To-Do
- Update project proposal and powerpoint slides
- Write up acceptance criteria
- Create issues on GitHub for features, user stories, and dev tasks
- Update GitHub wiki
---
#### Sept 28, 2023 at 7 pm
Attendance: All

Discussion
- Reviewed user stories and dev tasks on GitHub
- Got rid of duplicate issues
- Define what we want for acceptance criteria
- Roland screen shared on Discord to show us how to use Visual Studio

To-Do
- Finish acceptance criteria
- Submit powerpoint presentation slides
- Push project folders to main branch (ui, logic, database)
---
#### Sept 30, 2023 at 7 pm
Attendance: All

Discussion
- Outlined coding style and conventions we want to use for our project
- Reviewed pull requests
- DTOs for user login/register will have username, no email

To-Do
- Work on dev tasks
---

# SPRINT 2

#### Oct 3, 2023 at 8:30 pm
Attendance: All

Discussion
- Reviewed pull requests
- Decided the UI for the main page
- Learned and added Dockerfile to react project

To-Do
- Work on the sequence diagram
---
#### Oct 6, 2023 at 8 pm
Attendance: All

Discussion
- Outlined the types of unit tests we require for API and Database
- Reviewed sequence diagrams and added notes
- Went over rubric for Sprint 2
- Reviewed structure for DTOs so UI and Logic can work cohesively

To-Do
- Work on unit tests for Logic layer
- Work on sequence diagrams (may need more?)
- Set up meeting with TA for evaluation of Sprint 1
---
#### Oct 9, 2023 at 6 pm
Attendance: All

Discussion
- Went over rubric
- Details for testing plan document
- Details for UI color scheme and display

To-Do
- Create shareable document for testing plan
- Enable GitHub actions
- Keep track of time on GitHub issues
---
#### Oct 13, 2023 at 6 pm
Attendance: All

Discussion
- Setup GitHub actions together
- Proposed minor fixes for UI to API communication
- Reviewed techniques for testing and debugging on Visual Studio
- Reviewed docker files and need for Docker Hub later on

To-Do
- Finish unit tests
- Finish testing plan
- Ensure database works correctly
---
#### Oct 16, 2023 at 6 pm
Attendance: All

Discussion
- Need to simplify database to use connection string as a constant, instead of reading a config file (creates problems)
- Need to clean up non-useful database logic files
- Went over semi-completed sequence diagrams (looking good!)

To-Do
- Hardcode connection string for MongoDB connection
- Provide skeleton for testing plan
---
#### Oct 17, 2023 at 8 pm
Attendance: All

Discussion
- Review of sequence diagrams
- Review of testing plan (are descriptions sufficient?)
- May need to change cluster for MongoDB since requests (i.e.: login) take awhile to process
- Went over documentation for .yaml files and docker files

To-Do
- Finish testing plan
- Finish setting up CI pipeline
- Go over sequence diagrams to find missing info
---
#### Oct 18, 2023 at 7 pm
Attendance: All

Discussion
- Best way to test CI pipeline (may just have to merge with main and attempt build?)
- Consider changing MongoDB cluster location from Toronto to Iowa (less distance)
- Create a container for local MongoDB for load balance testing in the future

To-Do
- Finalize sequence diagrams and upload to GitHub
- Document bugs as issues on GitHub
- Test UI and API on all our machines
---

# SPRINT 3

#### Oct 23, 2023 at 6 pm
Attendance: All

Discussion
- Review of documentation for creating workflows on github with .yaml files for CD pipeline
- Went over types of integration tests we need to write
- Data flow for our last feature (brainstorm session); what is being sent back and forth, in what order?

To-Do
- Setup GitHub secrets for CD pipeline
- Write a .yaml file for CD pipeline
- Fix direct messaging issue (duplicate messages sent to sender causing a rendering error)
---
#### Oct 27, 2023 at 2:30 pm
Attendance: All

Discussion
- Problems we are facing with .yaml file (file location issues)
- How to restructure SignalR on the backend to handle direct messaging, to avoid duplicate message distribution
- Reassigning tasks (Roland will work on CD pipeline, Jackson will work on rendering in UI, Akira will work on local MongoDB, and Rav will assist Jackson with UI)

To-Do
- Refactor the backend to solve CD pipeline issue
- Convert JavaScript to TypeScript for UI
- Assess callbacks used in UI to see if this is causing duplicate message issue
---
#### Oct 30, 2023 at 5 pm
Attendance: All

Discussion
- Will likely need 3 Docker containers: UI, Backend, and Database (static local MongoDB)
- What types of libraries we can use for acceptance testing on UI
- Went over integration tests and ensure adequate test coverage on backend

To-Do
- Create .yaml file for CD pipeline for UI
- Create static container for local MongoDB and push to DockerHub
- Go over documentation for nightmare.js, cucumber.js, and webdriverIO for acceptance testing
---
#### Nov 1, 2023 at 6:30 pm
Attendance: 3/4

Discussion
- Types of services, data models, DTOs, etc we will need for backend to handle brainstorming session feature
- Agreed upon structure for DTOs to be used by UI

To-Do
- Finish integration tests
- Create appropriate brainstorm feature-related classes to backend
- Create callback functions in UI for brainstorm feature
- Fix .yaml file for CD pipeline for UI (what type of deployment for React; use 'npm preview'?)
---
#### Nov 6, 2023 at 7:30 pm
Attendance: 2/4

Discussion
- How to implement 'join chat room as guest' option in main page
- Change structure of SignalR hub OR create new controller for guest join?
- Data model for brainstorm result and when and how it should be stored in database

To-Do
- Reconvene tomorrow to implement join as guest feature
- Write integration tests for database CRUD operations (test methods in MongoRepository.cs)
---
#### Nov 8, 2023 at 6 pm
Attendance: All

Discussion
- Review and assign current bugs (database MongoDB errors, guest does not appear in chat member list, SignalR disconnect errors in console)
- Updates needed for diagrams
- Data flow for brainstorm feature (what's being sent from layer to layer, and in what order?)

To-Do
- Roland will work on DTOs and services for brainstorm feature, and SignalR tests (backend)
- Jackson working on primary implementation of brainstorm feature (frontend)
- Rav is working on component structure for brainstorm feature (frontend)
- Akira will fix MongoDB errors, finish integration tests for MongoDB on backend, and look into writing acceptance testing for UI (backend + frontend)

---

#### Nov 13, 2023 at 4:30 pm
Attendance: All

Discussion
- Decided to use cypress framework for e2e testing via frontend
- Try to figure out how to use a new library on frontend for simplifying rendering and context
- Review design changes (color scheme, font, etc) that we want for the frontend

To-Do
- Roland and Rav will look into using new library for rendering and context
- Jackson still fixing bugs on frontend (build errors due to some problem in BrainstormPage.tsx file)
- Akira must complete e2e testing for UI

---

#### Nov 15, 2023 at 6:30 pm
Attendance: All

Discussion
- Outline any changes regarding name of HTML elements for UI (Akira needs to know this for e2e testing w/ cypress)
- Ensure quality of code is in line with rubric requirement
- Need to start pushing changes into dev branch to prepare for end of Sprint 3

To-Do
- Akira must finish e2e testing
- Jackson must clean up code on frontend and ensure UI can be built properly
- Rav must review the diagrams to ensure they match changes in our project code
- Roland must complete docker compose file to be used for this sprint
- Everyone must document their bugs on GitHub
- Add meeting minutes, create user guide wiki page, and update README instructions before this Friday

---

# SPRINT 4

#### Nov 20, 2023 at 7 pm
Attendance: All

Discussion
- Types of load tests we should have for this sprint
- UI changes
- Option to delete messages (a user can only delete their own messages?)
- Change button layout for brainstorming session
- Adding comments to code

To-Do
- Akira and Roland will look into using JMeter for load testing
- Rav will work on adding comments to code
- Jackson will play around with UI changes and present to the rest of team before merging these changes

---

#### Nov 23, 2023 at 8:30 pm
Attendance: All

Discussion
- Need to meet with TA before end of sprint
- Akira is having trouble with JMeter; have Roland assist
- How to integrate SonarCloud scanning into our project
- Color palettes that we like for the UI

To-Do
- Set up meeting with TA for next week
- Create account on SonarCloud, set up GitHub action, and link the project for security scanning
- Decide on a good color palette for UI
- Look into necessary plug-ins for JMeter to test our app's instant messaging features

---

#### Nov 27, 2023 at 7 pm
Attendance: All

Discussion
- Granted extension for sprint 4 due date; make the most out of the extra time!
- Questions to ask the TA for evaluation this week
- Progress for each team member (need help?)

To-Do
- Review GitHub actions (security scanning is failing on main branch) and issues
- Integrate delete message sub-feature into the app
- Start on slides for presentation next week

---

#### Nov 30, 2023 at 8 pm
Attendance: All

Discussion
- Minor changes we want for UI
- Enough testing?
- We need to change E2E test cases since the name of some web elements have changed

To-Do
- Clear database due to schema changes
- Generate HTML report from JMeter tests
- Prep app for presentation to TA tomorrow
- Edit cypress tests for E2E
- Integrate SonarCloud for security scanning (need to make account and then link GitHub project)

---

#### Dec 4, 2023 at 6 pm
Attendance: All

Discussion
- Need unit tests? (none for front-end)
- Edit JMeter tests so they run successfully
- Types of topics we want for presentation on Thursday

To-Do
- Finish presentation slides and assign slides to team members
- Quickly review release document for next week
- Make account for each team member for live demo

---

#### Dec 8, 2023 at 8 pm
Attendance: All

Discussion
- Discuss what we need for final deliverable
- Discuss what we need for release document

To-Do
- Add more tests?
- Create template for release document
- Final touches to UI (spelling errors, color schemes, recycle bin?)

---

#### Dec 10, 2023 at 7 pm
Attendance: All



