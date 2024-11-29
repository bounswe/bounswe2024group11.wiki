### Individual Contributions of Ozan Oytun Karakaya

#### Responsibilities

- I am a member of Backend development team. In this milestone, I have focused on question/quiz point mechanism & forum answers.
- I am also responsible for Devops processes of the project with Muhammed Emin Arayıcı.

#### Main Contributions

- Forum Answer Endpoint Implementation
- Question Difficulty Endpoint Implementation
- Auto Point Assignment Mechanism Implementation for Questions/Quizzes
- Migration of the Turquiz Application to DigitalOcean Servers (for upscaling the host machine) & Bug-Fixes

#### API Contributions

- I have implemented the endpoint for answering to forum questions with nested URL enabling to access to the endpoint with the schema:

  `/api/v1/forum-question/<forum_question_id>/answer`. With this endpoint, forum answer objects are created when `POST` requests are sent to 
  this endpoint and linked with related forum question. Also related Unit Tests for this feature iare implemented with Mucahit Erdogan Unlu.
- I have implemented the endpoint which enables us to get a difficulty point in the scale of 
**{(10,20,30):(beginner, intermediate, advanced)}** for a linked keyword. It is accessible without permission under `/api/v1/get-difficulty/` 
endpoint. Related documentation for this endpoint is linked under this page. Again, integration process for this endpoint is completed with 
Mucahit Erdogan Unlu.
- I have implemented the point field for Question and Quiz models. It expected from client/mobile side to use the API mentioned in the previous item and get the difficulty point for each question when creating a quiz. `/api/v1/quizzes/` endpoint is modified so that it can accept the sent difficulty points for questions, calculate the level of the quiz and return it in the response.
- `/api/v1/take-quiz/` is modified with Mucahit Erdogan Unlu for returning the points earned by the user when taking a quiz.
- I have worked with Ceyda and made some contributions for the implementation of `/api/v1/profile/` endpoint. Please note that it is not merged yet to the main, you can access it with the branch `backend/profile`.

#### Code Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
|Schema Validation | Developed schemas and tested the API responses with them | [#23](https://github.com/bounswe/bounswe2024group11/) [#24](https://github.com/bounswe/bounswe2024group11/)

#### Management Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
|Schema Validation | Developed schemas and tested the API responses with them | [#23](https://github.com/bounswe/bounswe2024group11/) [#24](https://github.com/bounswe/bounswe2024group11/)

#### PRs

|PR | Summary |
|---|---------|
|[#12](https://github.com/bounswe/bounswe2024group11/) | The quiz card component had conflicts with the demo component Hasan Kerem had made. The conflict was resolved by only accepting my branch because it is the source of truth for code responsible for design |

#### Additional

I have also documented the following. I have been with a friend when they were developing this endpoint. I was the main responsible for managing API contracts...

---
