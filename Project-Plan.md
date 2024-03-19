# Description 
- This page displays how it is planned to proceed throughout the development process of Zenith App.

- For project plan tracking, ProjectLibre and GitHub Projects feature together where general scheme and sub-tasks are displayed on ProjectLibre and issues related to sub-tasks are displayed at GitHub Projects.

- Necessary charts describing the process and general partition tasks of projects are listed and explained below.

- You can find the ProjectLibre file of the project plan [here](https://drive.google.com/file/d/1xleMHeXdIUpA67wxehXns0ixfnptn3kM/view?usp=drive_link). 

# Project Plan Scheme (Gantt Chart & Network Chart)

## Gantt Chart
<img width="2160" alt="Screenshot 2024-03-19 at 21 34 00" src="https://github.com/bounswe/bounswe2024group11/assets/72305188/fc37428f-6d55-4feb-9363-1bb8ad26f0b0">

- Here general tasks are shown through the expected timeline of the project. It is important to note that partition of sub-tasks are not completed since details of those are not yet discussed and specified yet at the time of last editing period of this documentation. 
- In order to catch expected deadlines required by CmpE352 course schedules, non-sequential tasks shall be executed in parallel and those tasks are displayed in Gantt Chart.
- As an another important note, specified deadlines for tasks and overall project can show elastic behaviors as a result of CmpE352 Course's state of affairs throughout the semester. Therefore, deadlines for tasks include possible error margins for latencies, especially for implementation task.  

## Network Chart

<img width="1194" alt="Screenshot 2024-03-19 at 21 37 53" src="https://github.com/bounswe/bounswe2024group11/assets/72305188/392511f4-272a-4ecd-94ae-c556b0f709c9">

---

<img width="1517" alt="Screenshot 2024-03-19 at 21 37 09" src="https://github.com/bounswe/bounswe2024group11/assets/72305188/168795c1-df1b-44d5-be53-8ac704bac22b">

- In Network Chart, dependencies among the general are displayed. 
- There are two review tasks associated with Requirement Specification task and Software Design task. Since reviews can be executed parallel with succeeding tasks, they don't create any sequential dependencies after completion dates.
- Software Design and UI/UX tasks are not linked with sequential dependency since UI/UX Design task should start to be executed while Software Design task is in process as the team planned. 

# Tasks
## Requirement Specification
* All project artifacts shall be documented on the repository. 
* Artifacts will consist of scenarios, mockups, elicitation related questions, and overall requirements.
### Review of Requirement Specification
* All requirement specifications that are determined before will be reviewed and further actions will be taken if necessary. (e.g. going back to the requirement specification step)
## Software Design
* "What" part of the software design shall be decided and structure of the software that will be used to implement the project shall be made clear.
### Review of Requirement Specification
* All requirement specifications that are determined before this step shall be reviewed and further actions will be taken if necessary. (e.g. going back to the requirement specification step)
## UI/UX Design
* "What" part of the user interface(UI) and user experience(UX) design shall be decided.
## Implementation
 * Implementation of the design that we decide to do in Software and UI/UX Design step shall be done in the end of this process. 
* ### User Requirements Implementation
  * Accounts requirements consisting of register system, log-in/log-out system, password delete system and account delete system shall be implemented in this process.
  * Post requirements consisting of creating, liking, bookmarking, editing, deleting a post and commenting on a post shall be implemented in this process.
  * User interaction requirements consisting of User-to-User and User-to-System interactions shall be implemented in this process.
  * Smaller subtasks such as login implementation should be added to ProjectLibre when the design process ends and we get closer to implementation process.
* ### System Requirements Implementation
  * Authentication requirements and Feed requirements shall be implemented sequentially in that process.
  * Searching and browsing requirements consisting of semantic searching, sorting, filtering and providing additional metadata information shall be implemented in that process.
  * Smaller subtasks should be added to ProjectLibre when the design process ends and we get closer to implementation process.
 
* User Requirements and System Requirements shall be implemented parallelly and information exchange should be done.
## Tests & Bug Fix
 * After the implementation process, the code and other materials shall be tested and the bugs that we encounter shall be fixed and reviewed in order to prevent other potential problems.
* ### Security Related Work
  * Password-based authentication should be provided.
  * Prevention of unauthorized access to accounts should be provided.
  * Encryption and security by HTTPS protocol should be provided.
  * The terms of use and privacy policy should be provided for users to accept upon registration.
* ### Performance Related Work
  * Response time of the system to user should be improved to the point that it is at most 5 seconds.
  * Response time of the network to system should be improved to the point that it is at most 10 seconds.
  * At most 30% of CPU for CPU Utilization should be provided.
  * At most 30% of memory for memory Utilization should be provided.
* ### Compatibility Related Work
  * Support for Chrome version 124.0.6356.6 or later should be provided.
  * Support for Android version 14 or later should be provided.

* Non-functional requirements, which are security, performance and compatibility related work, should be implemented in parallel with each other. They should also be initialized before the end of implementation phase, but have the possibility to end at the end of the deployment phase.

## Deployment
 * Potential security issues shall be tested and fixed.
 * Performance related problems shall be found and if necessary, improvements should be done.

# Milestones
## Milestone 1 - 18.03.2024
* After Requirement Specification and Reviews, the first milestone shall be done and delivered at 18.03.2024 because the requirements and details of the project will be decided and boundaries will be known after Requirement Specification.

## Milestone 2 - 05.04.2024
* After Software Design and Reviews, the second milestone shall be reached at 05.04.2024 and design part of the software that will be used in the implementation of Zenith App shall be concluded.

## Milestone 3 - 29.05.2024
* After the Deployment of Zenith App, the project shall be successfully completed and the final milestone shall be reached. 
  

