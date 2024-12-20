### Hasan Kerem Şeker

#### Responsibilities

- I implemented the Web application's front end with Ümit Can Evleksiz. 
- We divided the things that needed to be done and reviewed each other's outputs to push only high-quality code to the main branch. Therefore, I am also responsible for code reviews.

#### Main Contributions

- Created Initial forum page with mock server
- Connected Quiz Page to the backend
- Implemented initial hint functionality
- Created initial profile page
- Implemented forum pagination for the web page

#### API Contributions

- <b>/api/v1/quizzes:</b> This endpoint retrieves all quizzes in a paginated manner. I used it to display a feed of quizzes. It requires quizzes per page and the current page number to retrieve quizzes. If they are not provided, default values determined by the backend team are used.
```
curl -X 'GET' \
  'http://127.0.0.1:8000/api/v1/quizzes/?page=1&per_page=1' \
  -H 'accept: application/json'
```
Response Body
```
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 2,
      "title": "Cars Quiz",
      "description": "Test your knowledge about cars",
      "difficulty": 2,
      "author": {
        "id": 3,
        "username": "jackma",
        "email": "jackma@email.com",
        "full_name": "jackma",
        "avatar": "https://api.dicebear.com/9.x/avataaars/webp?accessories=eyepatch,kurt,prescription01&seed=David%20Bush"
      },
      "tags": [
        {
          "name": "car",
          "linked_data_id": "bn:00007309n",
          "description": "A motor vehicle with four wheels; usually propelled by an internal combustion engine"
        }
      ],
      "type": 2,
      "created_at": "2024-11-12T12:33:23Z",
      "questions": [
        {
          "id": 6,
          "question_text": "Kaput",
          "question_point": 0,
          "choices": [
            {
              "id": 21,
              "choice_text": "Hood",
              "is_correct": true
            },
            {
              "id": 22,
              "choice_text": "Fender",
              "is_correct": false
            },
            {
              "id": 23,
              "choice_text": "Bumper",
              "is_correct": false
            },
            {
              "id": 24,
              "choice_text": "Windshield",
              "is_correct": false
            }
          ],
          "hints": []
        },
      ],
      "num_taken": 3,
      "is_taken": false,
      "rating": {
        "score": 4,
        "count": 1
      },
      "is_my_quiz": false,
      "quiz_point": 0
    },
  ]
}
```
- <b>/api/v1/quizzes/{id}:</b> This endpoint retrieves the quiz with the given id. I used it to get the quiz the user was going to solve. 
```
curl -X 'GET' \
  'http://127.0.0.1:8000/api/v1/quizzes/2/' \
  -H 'accept: application/json'
```
Response Body
```
{
  "id": 2,
  "title": "Cars Quiz",
  "description": "Test your knowledge about cars",
  "difficulty": 2,
  "author": {
    "id": 3,
    "username": "jackma",
    "email": "jackma@email.com",
    "full_name": "jackma",
    "avatar": "https://api.dicebear.com/9.x/avataaars/webp?accessories=eyepatch,kurt,prescription01&seed=David%20Bush"
  },
  "tags": [
    {
      "name": "car",
      "linked_data_id": "bn:00007309n",
      "description": "A motor vehicle with four wheels; usually propelled by an internal combustion engine"
    }
  ],
  "type": 2,
  "created_at": "2024-11-12T12:33:23Z",
  "questions": [
    {
      "id": 6,
      "question_text": "Kaput",
      "question_point": 0,
      "choices": [
        {
          "id": 21,
          "choice_text": "Hood",
          "is_correct": true
        },
        {
          "id": 22,
          "choice_text": "Fender",
          "is_correct": false
        },
        {
          "id": 23,
          "choice_text": "Bumper",
          "is_correct": false
        },
        {
          "id": 24,
          "choice_text": "Windshield",
          "is_correct": false
        }
      ],
      "hints": []
    },
      ],
  ],
  "num_taken": 3,
  "is_taken": false,
  "rating": {
    "score": 4,
    "count": 1
  },
  "is_my_quiz": false,
  "quiz_point": 0
}
```
- <b>/api/v1/take-quiz/:</b> This endpoint saves users quiz results after solving it to the backend.
```
curl 'http://138.68.97.90:8000/api/v1/take-quiz/' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzMzNDkzMDU1LCJpYXQiOjE3MzI4ODgyNTUsImp0aSI6IjQ4ZjZmOTcyYjlmMDQ3YzNiZjMwMjU2Yzk3ZDRjYWQ1IiwidXNlcl9pZCI6MTN9.XiXhDA5mAAL-F72Phsxp51rktjPYPp7QNq_RwVJ0IkQ' \
  -H 'Content-Type: application/json' \
  --data-raw '{"quiz":16,"answers":[{"question":49,"answer":191,"is_hint_used":false},{"question":50,"answer":197,"is_hint_used":false}]}' 
```
Response Body
```
{
    "id": 68,
    "quiz": 16,
    "user": 13,
    "date": "2024-11-29T13:51:28.874251Z",
    "answers": [
        {
            "id": 206,
            "take_quiz": 68,
            "question": 49,
            "answer": 191,
            "is_hint_used": false
        },
        {
            "id": 207,
            "take_quiz": 68,
            "question": 50,
            "answer": 197,
            "is_hint_used": false
        }
    ],
    "score": 20,
    "correct_answer_count": 1,
    "wrong_answer_count": 1,
    "empty_answer_count": 0
}
```

#### Code Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
| Add Photo Upload to Forum Creation | Implemented image upload in the creation Forum Questions on the Frontend |[#739](https://github.com/bounswe/bounswe2024group11/issues/739) [#779](https://github.com/bounswe/bounswe2024group11/pull/779) |
| [Implemented Explicit Voiceover and Component Pronounication on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/752) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/786)| Implementation(Client)  |  |
| [Wrote Unit Tests For Snake Case to Title Case Utility Function](https://github.com/bounswe/bounswe2024group11/issues/757) [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/834/commits/d583c7d6aaac24bbfa712d9d21ef2d444254f25d)| Test(Client) |  | 
|[Implemented View Switching on Forum Images on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/768) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/779)| Implementation(Client) |  |
| [Implement block, unblock, follow, unfollow features on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/771) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/819)| Implementation(Client) |  |
| [Implemented Toast Message on Forum Actions on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/773) [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/834/commits/513417e2399e0f233828410c6c2229d6db484c10)| Implementation(Client) |  |
| [Implemented Viewing Semantically Related Forum Questions on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/774) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/781)| Implementation(Client) |  |
| [Implemented View Solved Quizzes on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/813) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/819)| Implementation(Client) |  |
| Helped Backend Implementing Image Upload [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/779/commits/1a3ea3c9cee9a9e72f8f023eb8c0f21764375be5)| Implementation(Backend) |  |
| Fix not showing tags on Forum Questions on the Backend [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/779/commits/4289e04d33e4b8052c81fafee65607988a71f08a)| Fix(Backend) | |
|[Enhanced Ask Community Default Text](https://github.com/bounswe/bounswe2024group11/issues/792) [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/834/commits/9639549cc179cd1b143169ebe46dfedc58ed0115)| Implementation(Client) |  |
| [Fixed Quiz Author Profile Redirection Bug](https://github.com/bounswe/bounswe2024group11/issues/802)| Bug Fix(Client) | |
|[Implemented Fallback Image on Uploaded Photos](https://github.com/bounswe/bounswe2024group11/issues/803) [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/819/commits/53990a24e2cbec90ea5e70d01591e7ca58c0fd1e) and later overhauled by Ümit Can [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/830)| Implementation(Client) |  |
| [Removed N/A from unrated Quizzes on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/822) [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/834/commits/327dfa8c50e299ba80e38ef5d2e6d8882955837d)| Improvement(Client) |  |
| [Implemented Client Side Pagination & Load More Button for Profile Items on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/824) [Commit Link](https://github.com/bounswe/bounswe2024group11/pull/834/commits/655ed561ee28356ddb8573b2c1a0e6314c6b1151) | Implementation(Client) | |
| [Implement block, unblock, follow, unfollow toast notification on the Frontend](https://github.com/bounswe/bounswe2024group11/issues/771) [Pr Link](https://github.com/bounswe/bounswe2024group11/issues/867)| Implementation(Client) |  |
| [Connected Leaderboard Page on the Frontend to the Backend](https://github.com/bounswe/bounswe2024group11/issues/841) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/839)| Implementation(Client) |  |
| [Implement semantic search on the Forum Page of the Frontend](https://github.com/bounswe/bounswe2024group11/issues/815) and [Refined the Page](https://github.com/bounswe/bounswe2024group11/issues/831) [Pr Link](https://github.com/bounswe/bounswe2024group11/pull/863)| Implementation(Client) |  |
| [Moved Create New Quiz Button to a better place on the Frontend](https://github.com/bounswe/bounswe2024group11/pull/863/commits/2c2cbb4c85cb924b7b6a13fccef1d7dbb4947d72)| Implementation(Client) |  |
| [Implemented Displaying Blocked users on the Profile Page of the Frontend](https://github.com/bounswe/bounswe2024group11/pull/863/commits/4b8cbe8d7b81598011b57a23cb12f155ece3d705)| Implementation(Client) | |


#### Management-Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
|Move Forum Question Creation to a New Page | Assigned Ümit Can to move forum question creation to the new page | [#687](https://github.com/bounswe/bounswe2024group11/issues/687) |
|Forum Question Tagging on Client | Assigned Ümit Can to allow tagging while creating forum question | [#683](https://github.com/bounswe/bounswe2024group11/issues/683) |
|Use cookie instead of localStorage | Assigned Ümit Can to use cookies instead of localStorage | [#674](https://github.com/bounswe/bounswe2024group11/issues/674) |
|Forum Question Search Based On Tag | Assigned Ümit Can to allow search question based on tags | [#684](https://github.com/bounswe/bounswe2024group11/issues/684) |
|Use Axios on the Client Side | Assigned Ümit Can to use Axios on the Web Application | [#673](https://github.com/bounswe/bounswe2024group11/issues/673) |

#### PRs

|PR | Summary |
|---|---------|
|[#680](https://github.com/bounswe/bounswe2024group11/pull/680) | fix(client): can load quiz page |
|[#695](https://github.com/bounswe/bounswe2024group11/pull/695) | feat(client): implement view hint |
|[#707](https://github.com/bounswe/bounswe2024group11/pull/707) | feat(client): create initial profile page |
|[#613](https://github.com/bounswe/bounswe2024group11/pull/613) | lab(client): lab6 work  |
|[#646](https://github.com/bounswe/bounswe2024group11/pull/646) | lab: work done for lab7 & forum integration  |

---
