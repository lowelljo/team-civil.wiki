# Global Civil Map -> [Google Doc](https://docs.google.com/document/d/1LjzcysXL1eCbhJEJYbSawPYCzmooP056BUW8yxl5s5o/edit?usp=sharing)
![](https://github.com/lowelljo/team-civil/blob/master/wiki_assets/feasibility/map.svg)
Josh Lowell<br>
Carson Uecker-Herman<br>
Olivia Vitali

## Overview
Our project is to create a user-friendly website to display information about free speech and journalism practices around the world.  We will showcase how countries compare to one another and provide a database with links to news articles.  Our client, Professor Lowenstein on behalf of GVSU's Communication department, will work with us through the semester.  Professor Lowenstein, his students and our team will work in tandem to showcase their findings.

## Languages
The civil map will primarily be written using JavaScript. We will be using CSS to apply styling to our application.  Our databases will be created using NoSQL and queried with the same.

## Frameworks/libraries/APIs
### [React](https://reactjs.org/)
Will be used to create the frontend portion of the application. React will allow our application to be easily scalable which is important for long term. 
### [React-Simple-Maps](https://www.react-simple-maps.io/)
We are going to use React Simple Maps to create the interactive maps that will show the categorical data. This framework will make it easier to create custom maps to tailor the data that we want to show.
### [ExpressJS](https://expressjs.com/)
Will be used for the backend portion of the application. Express will allow us to create routing and create MongoDB schemas to set up our database.
### [Mongoose](https://mongoosejs.com/)
A library that will simplify working with MongoDB such as database validation and business logic. Mongooses approach is creating schemas to model data.
### [Jest](https://jestjs.io/)
JavaScript testing tool
### [Cypress](https://www.cypress.io/)
End to end automation testing framework that will test frontend components
### [Free Speech Map Project Google Document] (https://docs.google.com/document/d/1rlVz0qA3Y5uA1M2NE4VMaA7Qjmle89PnH6Xma4aDp_g/edit/)
To keep centralize our data, our team has elected to use Google Documents along with Google Drive to store non-technical project information.  This technology works well with our team and our client as a reference for our work.  Google's spreadsheet management system will be used to collect data for our database.  We choose it because some information was already stored in that format.  Students from the other class may add data to our database with the same technology.
## Code Organization
### Website Layout
Initial Website structure shown below.  Our Home Page will be our landing page and an About Us page will explain the project and give some background.  A database (compiled largely by hand with help from Professor Lowenstein's students) shall provide information about countries.

![](https://github.com/lowelljo/team-civil/blob/master/wiki_assets/feasibility/website_layout.png)

Desired but not required features of site included below.  If possible, we'd like to add another webpage with more maps to narrow the focus of the clients' research.  Until our client has more information on what the project will focus on, we will table this idea.  Additionally, creating a user interface to search through our Database on a separate page would be a nice feature.  If time permits, we will include this.

![](https://github.com/lowelljo/team-civil/blob/master/wiki_assets/feasibility/website_layout2.png)

### Version Control
Our GitHub repository will contain 6 different branches

![](https://github.com/lowelljo/team-civil/blob/master/wiki_assets/feasibility/git.png)

#### <ins>High-level Branches</ins>
- **gh_pages:** Deployed version of code (live).  Heroku pulls from this branch.
- **Master:** Most up to date and stable code.  Is not live.  Can submit pull request to GH Page 
- **Test:** Identical to master but receives local repo pull requests. This will make it easier to merge code between local branches
#### <ins>Low-level Branches (local)</ins>
- Carson
- Josh
- Olivia

Developers may submit pull requests from their local branch to the github test branch.  Once each commit has been verified by a different group member, a pull request is submitted to the master branch.  A peer review of code is required to push from the test branch to the master branch.  Live code is stored on GH-Pages.  Unless GH-Pages requires recovery, code only moves from master branch to GH-Pages.
### ZenHub
We will be using ZenHub to help plan our sprints and for project management 
![](https://github.com/lowelljo/team-civil/blob/master/wiki_assets/feasibility/zenhub.png)
#### <ins>New Issues</ins>
Issues that are created but no part of the current milestone
#### <ins>Icebox</ins>
Issues will be moved here when they are deemed lower priority over more pressing issues
#### <ins>Backlog</ins>
Issues that need to be addressed during the current sprint but are not being worked on right now
#### <ins>In Progress</ins>
Issues that the team is working on right now and are due for the current sprint
#### <ins>Review/QA</ins>
Issues that need to be tested and approved by team members before being classified as done
#### <ins>Done</ins>
Issues that have been tested and are error/bug-free for the current sprint
#### <ins>Closed</ins>
Issues that are completed, error, and bug-free that are from previous sprints
## Database

![](https://github.com/lowelljo/team-civil/blob/master/wiki_assets/feasibility/db.png)

We will be using MongoDB because it works seamlessly with Heroku. It was chosen because the NoSQL will offer a lot of flexibility for integrating with React and data coercion. MongoDB has a free tier that we will comfortably fall within, but as data grows in the future upgrading to a paid tier is an option.  We anticipate low traffic for our target audience. Heroku account will be a dummy account that can be passed to the next capstone group.  Recovery email linked is Professor Lowenstein's professional account.  If the login information is lost and cannot be recovered via recovery email, another Heroku account can be created and connected to a clone 
of the repository.
## System Organization
Our web application will be hosted using Heroku and is linked to our GitHub repository for continuous development. The live site will be updated when we push to the GH Page branch. Heroku will use add-ons to link our database to our site. The information that will be displayed on the site will be stored using MongoDB. We will then use ExpressJS for internal routing and Mongoose to communicate with MongoDB. Mongoose will integrate with ExpressJS to pull and push data from our database. ExpressJS will route the data via an API request to React to be displayed. The front end pages will use the React Simple Maps library to render the map, and we will use modals to display extra information pertaining to the country selected. There isn’t much for the user to do other than gain information. The map will have interactivity by displaying information depending on a selected year and will have information for each country. 
## Development 
We will be developing on our own local branches and push to the test branch after each feature is completed. After each feature has been tested and verified by group members, it will be pushed to master and deployed to GH Pages. For each milestone sprint, we will deploy a production-ready instance of our application to Heroku. 
## Environment
We will be using different OS and different IDE’s, but will try to remain as consistent with how we code by testing each other's work. Since the code is going to be written in JS, NoSQL, and CSS, we will be able to write and test code given the differences in our environments.  As our product is a website, different browsers will be tested.
## Non-Trivial Requirements
**Problem:** Transfer of code to the next group
**Solution:** Will create a project-specific email address and connect it to a GitHub account.  The login information will be passed to the professor and the next team.  Our company contact's email will be listed as a recovery email.

**Problem:** Displaying information
**Solution:**  Models on a geographical map will list key information pulled from the database.  Text box below map will update based on what user selects for easier reading.

**Problem:** Flexibility of Database with search
**Solution:** Manually tag the article for relevant topics.  Provide different sorting methods to search with the database (for example, based on country).  

**Problem: **Testing
**Solution:** As code is written, it shall be tested in the same sprint or the next sprint.  Code shall be initially tested by its creator.  Code must be tested by a different developer for quality assurance.  A record of testing shall be logged.

**Problem:** Accessibility
**Solution:** Research and conform to ADA requirements for persons with disabilities.  Provide easy navigation tools.  If time permits, include a text-to-speech reader.

**Problem**: Map Scaling
**Solution**: Break the geographical map into smaller sections and display only that portion of the map.  Another option is to offer a text list-version so a user can search by country name instead of location.


### Division of Labor
Tasks shall be created and distributed during the first meeting in a sprint .  As no one person specializes in any one topic and the project does not require many different technologies, we have elected that every developer works in every area as needed.  Duplication of skills aids in testing.
    All code must be tested by another team member as well as given pre-emptive tests by the developer.  Both front and back end code must be tested.  Tests must be documented.


## Sprint Plan
### Sprint 1
- Create initial React application
- Create initial map
- Setup ExpressJS Server
- Create MongoDB
- Create Heroku Account
### Sprint 2
- Integrate MongoDB with ExpressJS via Mongoose
- Insert data into database
- Freedom of Speech Map
- Test Code from Previous week
### Sprint 3
- Reporter without Borders Chart
- Reporter without Borders Map
- Fake news laws with external articles
- Test Code from Previous week
### Sprint 4
- Testing with Jest
- Testing with Cypress
- Test Code from Previous week
### Sprint 5
- Finalize documentation
- Test Code from Previous week
### Sprint 6
- Presentation

## Team Work Policies 
Sprints shall last 2 weeks.  Once per sprint, our team will communicate with Professor Lowenstein about our progress and plan on a less technical level.  Feedback and corrections can be added at this time.  We will host weekly meetings for just Team Civil members, once at the start of the sprint and once mid-sprint.  

Division of work will be decided during our start-of-sprint meeting.  Primary communication will happen over Slack (with Discord for voice calls).

Mid-sprint meetings will discuss workload balance among team members and readjustments made if needed. Technical questions can be addressed at this time.

Slack-primary text channel
Zoom-meeting with Professor Lowenstein
Discord-primary voice call for team meetings
Email-primary text method for contact with Professor Lowenstein







