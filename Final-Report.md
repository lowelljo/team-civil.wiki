# Abstract
***
Our project is a web application that embodies an interactive map to showcase the current civil discourse rank of each country. The application focuses on the following civil factors: freedom of speech, news laws, internet access, millennium declaration inclusion, misinformation, and the general quality of information among different countries. Those factors are computed together into a score that we call the civil discourse rating. This score is used to compare countries on a global scale. An intuitive user interface shows a world map, search features, and models for each country. The way of combining all the key information into one easily digestible rank is unique to our project and the world. Currently, there is no other project like ours. Our goal is to create a foundation that will be expanded upon in subsequent semesters. After this semester, the application and related database will pass to a new semester's capstone group.

# Introduction
***
Throughout the semester, our team met with our coordinator, Professor Kelly Lowenstein to discuss the scope of the project as well as changes needed during the project's development.  We defined the needs based on work done on a bi-weekly basis.  An agile method of production was adopted to better accommodate this.

During the project life cycle we narrowed our scope to creating just one map that would display the civil discourse rank. As opposed to creating a separate map for each individual category. The civil discourse score was designed by the IDS 350 class and Professor Kelly Lowenstein. This method was preferred as it was much easier to categorize the countries in terms of how well they contribute to civil discourses.

# Civil Discourse Map
***
## Map
The map is a combination of packages that tie the whole thing together. The package Leaflet allows us to display target information on each clickable country. This gives a less specific amount of information, but gives the most valuable information on each country. The package MapBox uses OpenStreetMap to give us a very detailed map that looks very professional. 

The main attraction of the map is the colored nature of the countries. This is based on a color scheme that the IDS 350 class picked out, and used the Civil Discourse Ranking that the class created to base the coloring. The legend in the bottom shows the color scheme in terms of the country ranking. Overall the map shows where each country stands on the civil discourse scale. 
![Image of Map](https://github.com/lowelljo/team-civil/blob/master/images/map.png?raw=true)
_Figure 1. Image of Map_

## Search
The search allows for users to quickly find the country they are looking for. All of the countries have been added into the search bar and automatically suggests countries that fit the input from the user. This search bar is our navigation to the country page that holds more specific data.
![Image of Search](https://github.com/lowelljo/team-civil/blob/master/images/search.png?raw=true)
_Figure 2. Image of Search_

## Country Page
The country page holds all of the current country data currently available. This includes the population, Reporters without Borders ranking and rating, internet access percent and ranking, online censorship level and ranking, millennium declaration, and finally the Civil Discourse ranking and rating. These draw from the database and show based on previously requested styling.
![Image of Country Page](https://github.com/lowelljo/team-civil/blob/master/images/country.png?raw=true)
_Figure 3. Image of Country Page_

## Admin
The admin dashboard allows developers and other authorized users to easily add, edit, delete country information. The dashboard is secured and requires an authorized login. Within the admin portal there are several actions you can perform.

The dashboard shows information at a high level. This includes how many countries are in the database as well how many authorized users there are. There is a placeholder section for analytics about the application that will be implemented during the next semester project. 
![Image of Admin Dashboard](https://github.com/lowelljo/team-civil/blob/master/images/dashboard.png?raw=true)
_Figure 4. Image of Admin Dashboard_

The country table shows all the information in the database. Each categorical section is colored coded for easy viewing. The table supports scrolling up and down, as well as side to side. On each row you can edit the information for a particular country. 
![Image of Admin Database](https://github.com/lowelljo/team-civil/blob/master/images/database.png?raw=true)
_Figure 5. Image of Admin Database]

The form allows a user to add or edit an individual country in the database. There is preliminary code for adding a csv directly to the database to streamline the importing process. 
![Image of Adding Country](https://github.com/lowelljo/team-civil/blob/master/images/add.png?raw=true)
_Figure 6. Image of Adding Country_

## MongoDB
All of the data for each country is stored and hosted in a MongoDB. MongoDB is very flexible and allows us to store different types of data on the fly. One of the reasons for choosing Mongo was the flexibility and ease of use especially for the long term. We connect Mongo to the backend of our application and store information locally when the application loads. The local copy is used for performance to reduce the number of network calls.


## Areas of Technical Growth
***

### Carson
At the beginning of the semester I wanted to grow in the areas of using ExpressJS and node as the backend, as well as combining the backend server to the frontend React application. As this project is coming to a close I have learned a lot about how ExpressJS, Node, and React all work together. I enjoyed working with these technologies and frameworks. It has been exciting to see how the project has developed over the course of this semester.

### Josh

Learning from reading documentation and having Carson take me through project steps, I have learned a lot more about the back end of web applications. I previously had no experience working with a database, and working with MongoDB and mongoose has greatly helped my knowledge. Having full stack development experience will help my future success.

Working together as a team has been a good experience, learning how SAFe functions and having to write the reports ourselves has been helpful to learn the processes behind the Agile way of programming. I am thankful to have learned new processes from my teammates and have worked together to finish a great, full stack project.

### Olivia
Transitioning from no web development experience to some web development has been a tremendous challenge.  While grateful for the experience, it has confirmed my intentions to focus on backend development.  Translating our coordinator's vision into actionable code was a new experience for me.  I believe that a more conservative approach is necessary for estimating my abilities.  There is much to do and much to learn.  Moving forward, I want to find a place in the professional world that will challenge me as directly as this project.  I enjoyed learning the unknowns of the coding universe and the connections between software and real world problems.

# Software Engineering Code of Ethics and Professional Practice

In the project prospectus, we followed the [ACM Code of Ethics and Professional Conduct](https://www.acm.org/code-of-ethics)
## Principle 1: GENERAL ETHICAL PRINCIPLES

_1.1 Contribute to society and to human well-being, acknowledging that all people are stakeholders in computing._

This project is driven by discourse, and by creating this map, we are making this informational accessible to all.

_1.3 Be honest and trustworthy._

We have been open and honest as teammates, as well as being open and honest to our sponsor.

_1.5 Respect the work required to produce new ideas, inventions, creative works, and computing artifacts._

With this project being a long term idea, the new ideas from the sponsor were very tame and the amount of work required was always the main concern.

## Principle 2: PROFESSIONAL RESPONSIBILITIES

_2.1 Strive to achieve high quality in both the processes and products of professional work._

As a group, we put our best work forward and tried our best to give the sponsor a high quality product.

_2.2 Maintain high standards of professional competence, conduct, and ethical practice._

We did not lower our standards in order to create this project, we remained true and ethical.

## Principle 3: PROFESSIONAL LEADERSHIP PRINCIPLES

_3.2 Articulate, encourage acceptance of, and evaluate fulfillment of social responsibilities by members of the organization or group._

Our project will reach a wide audience, so we remained responsible in how our project ended up.

_3.5 Create opportunities for members of the organization or group to grow as professionals._

The process as a whole allowed for each of us to grow as professionals in the sense of programming languages and professional processes.

_3.7 Recognize and take special care of systems that become integrated into the infrastructure of society._

This map is unique and may end up reaching a very wide audience, so the framework created was strong and well defined.

# Teamwork Reflection
***
### Carson
I am proud of the work our team has accomplished this semester. Our communication as whole has always been consistent. Each member was always willing to meet to discuss the project details and to join the Civil Discourse Class to learn more about the data we worked with. Any issues that arose were easily solved over slack or discord. I also agree with Josh, that as a group we could have benefited from meeting on a more regular basis.  Maybe setting up a weekly session at the same time each week.

### Josh
I think that our teamwork throughout this project never faltered. We all would remain available to help if asked and would meet when we ran into issues. I do think that meeting more often would have helped, but the turnout of the project was high quality, thanks to the ability to work together. I am very thankful to have had these teammates on this project, they made it easy to work and learn together.

### Olivia
Thank you to all my team members for your efforts, support, and patience.  The project has not been easy and knowing there were peers ready and willing to help made all the difference. Weekly meetings could be used to improve the communication between members during the sprints as well as a centralization of information.  Instead of relying on a google document, we could have centered our project in github. If the project had a longer life cycle, reworking communication would be feasible.  Overall, I am satisfied with our end result.

# Conclusion
***
Our time working on the Civil Discourse Map tested our skills, knowledge, and fortitude.  Unexpected challenges arose but were managed with the support of team members and those in the community invested in the project's success.  

### Challenges
One of the major challenges that we faced was having incomplete data from the Civil Discourse class until the near end of the project. As the semester progressed more data became available to us. The civil discourse class created a civil discourse rating that consisted of several variables. Some of those variables were not available for every country, that ultimately led to some countries not being entered into our database. Another challenge was the map framework we chose did not have a lot of documentation for the latest release or for implementing it within React. This led to a lot of research, time, and trial-and-error on our part.

### Future
Our application is just the beginning to something that will continue to expand and grow. We have created a good foundation of usable data that is displayed nicely. Future groups will be able to take our data and expand it to fit other needs and categories. One thing that has been discussed with Professor Kelly-Lowenstein is adding a web scraper to collect relevant fake-news articles for countries. The web scraper would be able to skim and categorize articles worldwide and display them along with the country ranking. The possibilities for expanding this project is endless, as the information is not static. 

Code does not exist in isolation.  Integrating code within the framework of a larger project created a sense of community, importance, and tangibility sometimes lacking from the isolated field of computer science.  Without this experience, we may never have engaged in civil discourse on a professional level.  The final product is not only beautiful but a good launching point for future groups.  

The Computer Science curriculum at Grand Valley does not include how to deploy applications or how to make your applications production ready. This is something that is important to know as we begin publishing our works and preparing to enter the workforce. Incorporating this knowledge into one of the undergraduate computer science courses will be beneficial for all students. 
