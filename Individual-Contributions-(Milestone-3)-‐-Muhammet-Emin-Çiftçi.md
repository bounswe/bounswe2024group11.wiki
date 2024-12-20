### Member: *Muhammet Emin Çiftçi*, *Backend* 

### Responsibilities 
- Backend Application Development
- Code Review of Other Team Members
- Backend Frontend Integration in Some Parts

### Main Contributions  
- 


#### Code Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |


#### Management-Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |
| Title | Description |[#31](link) [#62](link) |


#### PRs

|PR Title |Description |PR Link|
|---|---------|------|
| Sorting Algorithm for Forum and Quiz | I implemented the sorting algorithm for forum main page and quiz main page in our application for backend. The endpoints that were effected by this addition were ``GET /forum-questions/`` and ``GET /quizzes/``. Before the implementation, users were only able to see the quiz and forum pages sorted by ``-created_at`` field, meaning sorted by creation date and time. After the implementation users were able to sort the main pages of quiz and forum by newest, oldest, most popular, and most liked.|[#864](https://github.com/bounswe/bounswe2024group11/pull/864)|
| Feed for Application Users | I implemented the feed algorithm for home page of our users. A new endpoint named ``GET /feed/`` was introduced after the implementation. The endpoint returned several fields related to the signed up user. It returns forum questions and quizzes according to users followings and interests. It also returns tags that could interest the user. For an attractive application that keeps the user on app, this implementation was very critical. |[#793](https://github.com/bounswe/bounswe2024group11/pull/793)|
| Forum Question Suggestions | I implemented suggestion on each forum questions in our application so that when a user clicks on a forum questions, he or she could keep go another forum questions inside the forum question page. This attribute is mainly about user experience. Users should experience an easy access to forum questions that attracts them. Therefore, I also gave semantically related forum questions with the currently requested one. |[#770](https://github.com/bounswe/bounswe2024group11/pull/770)|
| Semantic Search for Everything| I implemented a semantic search algorithm that receives BabelNet id as an input and gives all the related forum questions or quizzes. There were several endpoint that used this algorithm, including ``GET /semantic-search-forum/``, ``GET /semantic-search-quiz/``, and ``GET /forum-questions/{id}/``. Semantically linked means that having semantically linked tags. Therefore, when a user searched for a word in our application, he or she would not only get the posts that have that tag but also get the ones related to that word. Note: This endpoint had already implemented for milestone two, however its integration was done after milestone 2, so it was added to milestone 3's milestone too.|[#696](https://github.com/bounswe/bounswe2024group11/pull/696) |
