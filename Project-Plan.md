# Description 
- This page displays how it is planned to proceed throughout the development process of Zamazingo App.

- For project plan tracking, ProjectLibre is mainly used and general scheme of the project is divided into subtasks.

- Necessary charts describing the process and general partition tasks of projects are listed and explained at the bottom of this page.

- You can find the ProjectLibre file of the project plan in our repository as named Project_Plan.pod [here](https://github.com/bounswe/bounswe2024group11). 

# Project Plan Scheme (Gantt Chart & Network Chart)

## Gantt Chart 
![Project_Plan-1](https://github.com/user-attachments/assets/f99a724d-a261-4c04-baff-9c59329d4d65)

- Here general tasks and their corresponding sub-tasks are shown through the expected timeline of the project. It is important to note that there will be more detailed sub-tasks as the project is developed. There will be parts to be added and parts to be changed while implementing the app.
- In order to catch expected deadlines required by CmpE451 course schedules, non-sequential tasks shall be executed in parallel and those tasks are displayed in Gantt Chart.
- As an another important note, specified deadlines for tasks and overall project can show elastic behaviors as a result of CmpE451 Course's state of affairs throughout the semester. Therefore, deadlines for tasks include possible error margins for latencies, especially for implementation task. 

## Network Chart
![Project_Plan_other-1](https://github.com/user-attachments/assets/6284cdc8-e0a6-4fda-88b0-10e2cc3997bd)

- In Network Chart, dependencies among the general are displayed. 
- Software Design and UI/UX tasks are not linked with sequential dependency since UI/UX Design task should start to be executed while Software Design task is in process as the team planned. 
- For the implementation phase of the project, there will be three different teams for each branch and these teams will always be in contact through their development actions. Specification of the tasks these teams will perform is not displayed in the current project plan since design phase is still in progress.
- Additional to requirements, design, and implementation phases, DevOps is also a part of the project planning. It will be one of the center aspects of the project.

# Task Explanations

## **Requirements**
### 1. Requirements Elicitation
This sub-task involves engaging with customers to gather details about the project to better undestand the needs of the project. Detailed questions are asked to understand the end-users' needs, preferences, and expectations. 

[Requirements Elicitation](https://github.com/bounswe/bounswe2024group11/wiki/Elicitation-Questions)
### 2. Software Requirements Specification (SRS)
This sub-task involves creating a comprehensive document that outlines all the functional and non-functional requirements of the software. The SRS serves as a reference for designing, developing, and testing throughout the project.

[Requirements](https://github.com/bounswe/bounswe2024group11/wiki/Requirements)
### 3. Project Planning
This sub-task involves defining the overall project plan, including time and task assignments. It helps the team understand the project's scope and the sequence of activities required to complete it successfully.
### 4. Scenarios
This sub-task involves developing various scenarios to explore how the system should behave in different situations. Scenarios help in understanding user interactions and system responses under varying conditions.
### 5. Mockups
This sub-task involves creating visual representations of the application screens, providing a preliminary look at how the application will appear and function. Mockups serve as a valuable tool for visualizing the user interface and getting feedback before moving into the design and development stages.

## **Software Design**
This task covers where team creates UML Diagrams for different aspects of the project such as Use-Case, Class Diagrams, Sequence Diagrams for program behaviors. Here can be assessed as last point before the UI/UX Design.


### 1. Use-Case Diagram
This diagram models the system's functional requirements by outlining interactions between users and the system itself. It represents high-level functionalities and helps in understanding the scope of the system.


### 2. Class Diagram
The Class Diagram is a structural diagram that represents the static view of an application. It shows classes, their attributes, methods, and the relationships among the classes.


### 3. Sequence Diagram
Sequence Diagrams illustrate the order of interactions between objects and components in the system over time. They are essential for understanding how processes and communication flow in the system.


## **UI/UX Design**
This task covers the process of creation of screens according the proceeding design steps that will constitute the overall application. It is important to note that this task is conducted just after the Software Design process. This work package completes the End of the Design Phase specified by our team.

## **Implementation**
### Authentication
This task involves implementing a secure user authentication system that manages user access and permissions. It includes creating functionalities for user registration, login, logout, and password management. The authentication process ensures that only authorized users can access specific parts of the system, protecting sensitive data and maintaining the integrity of the application.
### Pages
#### Profile Pages
#### Quiz Pages
#### Forum Pages
### Semantic Search
### Gamification
### Test & Bugfixing


## **DevOps**
### Initialization of CI/CD pipeline
### First Deployment
### Last Deployment

# Milestones

## Dev Milestone 1

Date: 11/10/2024

This milestone covers the Software Requirements Specification (SRS) phase. 

Deliverables of this milestone:
* 1. Project requirements
* 2. Elicitation questions for requirements
* 3. Project Plan
* 4. Scenarios
* 5. Mockups

## Dev Milestone 2

Date: 18/10/2024

This milestone covers the design phase, which consists of software design and UI/UX design.

Deliverables of this milestone:

* 1. UML Diagrams
  * 1.1. Use Case Diagram
  * 1.2. Class Diagram
  * 1.3. Sequence Diagram
* 2. UI/UX Design

## Customer Milestone 1

Date: 22/10/2024

This milestone covers Dev Milestone 1, Dev Milestone 2, and some basic implementation from Dev Milestone 3.

Deliverables of this milestone:

* 1. Project requirements
* 2. Elicitation questions for requirements
* 3. Project Plan
* 4. Scenarios
* 5. Mockups
* 6. UML Diagrams
  * 6.1. Use Case Diagram
  * 6.2. Class Diagram
  * 6.3. Sequence Diagram
* 7. UI/UX Design
* 8. Authentication (simple login & registration)
* 9. Basic web & mobile screens with mock data

## Dev Milestone 3

Date: 28/10/2024

This milestone covers the first deployment.

Deliverables of this milestone:

* 1. Authentication (simple login & registration)
* 2. A working CI/CD pipeline
* 3. Deployed web application & ready to use Android application

## Dev Milestone 4

Date: [Tentative] 20/11/2024

This milestone covers the basic MVP-level application.

Deliverables of this milestone:

* 1. Core quiz features
* 2. Core forum features
* 3. Simple semantic search for quizzes & forum questions
* 4. Fair implementation of gamification elements
* 5. Deployed web application & ready to use Android application

## Customer Milestone 2

Date: 26/11/2024

This milestone basically covers Dev Milestone 4 and some profile features.

Deliverables of this milestone:

* 1. Core quiz features
* 2. Core forum features
* 3. Core profile features & simple user-to-user interactions
* 4. Simple semantic search for quizzes & forum questions
* 5. Fair implementation of gamification elements
* 6. Deployed web application & ready to use Android application

## Dev Milestone 5

Date: 05/12/2024

This milestone covers the implementation of the complete set of features of the application, which may have bugs.

Deliverables of this milestone:

* 1. Quiz features
* 2. Forum features
* 3. Profile features & user-to-user interactions
* 4. Semantic search for quizzes & forum questions
* 5. Gamification
* 6. Deployed web application & ready to use Android application

## Customer Milestone 3

Date: 17/12/2024

This milestone covers the complete implementation of the application, including testing & bug fixing steps.

Deliverables of this milestone:

* 1. Quiz features
* 2. Forum features
* 3. Profile features & user-to-user interactions
* 4. Semantic search for quizzes & forum questions
* 5. Gamification
* 6. Deployed web application & ready to use Android application