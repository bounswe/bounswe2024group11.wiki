# Description 
- This page displays how it is planned to proceed throughout the development process of Zenith App.

- For project plan tracking, ProjectLibre is mainly used and general scheme of the project is divided into subtasks.

- Necessary charts describing the process and general partition tasks of projects are listed and explained at the bottom of this page.

- You can find the ProjectLibre file of the project plan in our repository as named Zenith_Project_Plan.pod [here](https://github.com/bounswe/bounswe2024group11). 

# Task Explanations

## **Milestone 1**
This task mostly covers **Requirement Specification** and creation of **Scenarios** and **Mock-Ups**.

## **Software Design**
This task covers where team creates UML Diagrams for different aspects of the project such as *Use-Case*, *Class Diagrams*, *Sequence Diagrams* for program behaviors. Here can be assessed as last point before the **UI/UX Design**.

1. [Use-Case Diagrams](https://github.com/bounswe/bounswe2024group11/wiki/Use-Case-Diagrams)
2. [Class Diagrams](https://github.com/bounswe/bounswe2024group11/wiki/Class-Diagrams)
3. [Sequence Diagrams](https://github.com/bounswe/bounswe2024group11/wiki/Sequence-Diagrams)

## **UI/UX Design**
This task covers the process of creation of screens according the proceeding design steps that will constitute the overall application. It is important to note that this task is conducted just after the **Software Design** process. This work package completes the **End of the Design Phase** specified by our team.

UI/UX Design part is very much related to mockups and it can be checked out [here](https://github.com/bounswe/bounswe2024group11/wiki/Mockup-Screens).

## **End of the Design Phase** 
As it is stated above, we want to place a milestone before starting any development related task, where we can evaluate our progression and take necessary actions if needed.

## **Implementation** 
This task covers the main implementation part of the project that are designed at proceeding steps. It is splited into seven work packages.

### 1. User Management
 - This package lays the foundation for user interaction with our application by implementing core functionalities that enable users to register and log in. These features are pivotal for personalizing the user experience and ensuring secure access to user-specific functionalities.

#### 1.1 Registration
 - Allows new users to create an account by providing essential information, ensuring that they can securely and effectively engage with the application.

#### 1.2 Log-in
 - Enables returning users to securely access their accounts, marking the entry point for personalized user experiences.

### 2. Post Management
Focused on the creation and interaction with content, this package is central to the social aspect of our application. It includes:

#### 2.1 Posting
 - Users can share content, a fundamental feature for any social platform.

#### 2.2 Liking
 - Allows users to express appreciation for content.

#### 2.3 Bookmarking
 - Users can save content for later, enhancing the content engagement experience.

#### 2.4 Commenting
 - Enables discussions and user engagement with content.

### 3. User-to-User Interactions
This package aims to enhance the social networking aspect by facilitating user interactions beyond content, including:

#### 3.1 Follow
 - Users can follow others to receive updates, fostering community building.

#### 3.2 Mute
 - Allows users to hide content from specific sources without unfollowing.

#### 3.3 Block
 - Users can prevent specific other users from interacting with them, ensuring a safer user environment.

### 4. Feed
A dynamic, personalized feed of content based on user interests, followings, and interactions. This feature is critical for user retention and engagement, showcasing the most relevant and engaging content to each user.

### 5. Search
Enables users to find content, users, or topics of interest within the application, a key feature for navigating the wealth of content and profiles within the platform.

### 6. Wikidata Integration
This package integrates external content and functionalities from Wikidata, enhancing the richness of content and search capabilities:

#### 6.1 Post Integration
 - Enriches posts with structured data from Wikidata.

#### 6.2 Search Integration
 - Leverages Wikidata to enhance search functionality, providing more comprehensive and relevant search results.

### 7. Profile Page Management
Centers on personalizing the user profile page, allowing users to present themselves and their interactions within the community:

#### 7.1 Profile Overview
 - Displays user information and content, offering a snapshot of user activity and interests.

#### 7.2 Interaction Stats
 - Showcases statistics related to a user’s interactions within the app, such as followers, likes received, and content shared.
        
### **Non-Functional Requirements Implementation**
While implementing functional requirements such as implementation and tests & bugfixing, our team works on this part in parallel. Since this task is done at the background, this part is not added specifically to the plan. This task covers the main three sub-tasks defined by our team as Non-Functional Requirements, which are:

#### 1. Security Requirements Implementation

#### 2. Performance Requirements Implementation
#### 3. Compatibility Requirements Implementation

Whole process starting from **Implementation** until the end of the **Deployment** includes necessary *Security* related actions to be taken, thus it is provided with more time than other two sub-tasks.

**Performance Requirements Implementation** and **Compatibility Requirements Implementation** sub-tasks are assessed more relevant with the **Tests & Bug Fixes** and **Deployment** tasks, thus they are conducted parallel with those main tasks.

## **Tests & Bug Fixes**
After the completion of implementation, unit tests and compatibility related works should be handled in this period while also handling the deployment of the app. As team, we have decided to allocate two weeks after **Implementation** for this task together with deployment.

## **Deployment**
This task covers the work where the deployment process will take place while conducting **Tests & Bug Fixes**. Here can be thought as the part where the team will be focusing the *Security*, *Performance* and *Compatibility* related issues before releasing the application.

## **Milestone 3** 
After completion of all development and releasing process, we have our deliverable as application where we wanted to place another milestone.

# Milestones
## Milestone 1 - 18.03.2024
* After Requirement Specification and Reviews, the first milestone shall be done and delivered at 18.03.2024 because the requirements and details of the project will be decided and boundaries will be known after Requirement Specification.

## Milestone 2 - 05.04.2024
* After Software Design and Reviews, the second milestone shall be reached at 05.04.2024 and design part of the software that will be used in the implementation of Zenith App shall be concluded.

## Milestone 3 - 14.05.2024
* After the Deployment of Zenith App, the project shall be successfully completed and the final milestone shall be reached. 
  
# Project Plan Scheme (Gantt Chart & Network Chart)

## Gantt Chart

![gantt](https://github.com/bounswe/bounswe2024group11/assets/115792721/642454f6-1c83-4651-b240-459345fafaa6)

- Here general tasks are shown through the expected timeline of the project. It is important to note that partition of sub-tasks are not completed since details of those are not yet discussed and specified yet at the time of last editing period of this documentation. 
- In order to catch expected deadlines required by CmpE352 course schedules, non-sequential tasks shall be executed in parallel and those tasks are displayed in Gantt Chart.
- As an another important note, specified deadlines for tasks and overall project can show elastic behaviors as a result of CmpE352 Course's state of affairs throughout the semester. Therefore, deadlines for tasks include possible error margins for latencies, especially for implementation task.  

## Network Chart

![network](https://github.com/bounswe/bounswe2024group11/assets/115792721/ea22ca33-321f-4a57-a160-c87318c71dde)

- In Network Chart, dependencies among the general are displayed. 
- There are two review tasks associated with Requirement Specification task and Software Design task. Since reviews can be executed parallel with succeeding tasks, they don't create any sequential dependencies after completion dates.
- Software Design and UI/UX tasks are not linked with sequential dependency since UI/UX Design task should start to be executed while Software Design task is in process as the team planned. 



