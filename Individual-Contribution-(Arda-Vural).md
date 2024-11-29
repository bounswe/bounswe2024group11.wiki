### Arda Vural

#### Responsibilities

- Develop of the backend
- Project Design 

#### Main Contributions

- API implementations and reviewings such as "get translation API, 
- Documentation of Standards
- Deciding design choices of the project.

#### API Contributions

- I have implemented get translation API which also makes another call inside of it besides its own features and logic. API returns responses depending on the target language and the id of the wanted word.
This API helps user to get the translation of the answer for different type of questions (mainly type 1 and type 2) and provides reliability.
Inputs : Word's Babelnet Id (id), Question Type(type)

Here is a sample call for type 2 to the endpoint from the terminal :
```bash
curl -X GET "http://138.68.97.90/api/v1/get-translation/?type=type2&id=00007381n" \
     --header "Accept: application/json"
```

An example response for type 2 question: 


```bash
{
  "translations": [
    "luggage compartment",
    "automobile trunk",
    "trunk",
    "boot",
    "trunk (car)",
    "compartment",
    "dickey",
    "dicky",
    "diggy",
    "3-way tailgate",
    "boot space",
    "car dicky",
    "car trunk",
    "deck lid",
    "decklid",
    "front boot",
    "froot (car)",
    "frunk",
    "trunk (automobile)",
    "trunk (vehicle)",
    "trunking(auto)",
    "trunking (auto)"
  ]
}
```

Here is a sample call for type 2 to the endpoint from the terminal :
```bash
curl -X GET "http://138.68.97.90/api/v1/get-translation/?type=type1&id=00026550n" \
     --header "Accept: application/json"
```
An example response for type 1 question: 

```bash
{
  "translations": [
    "özlem",
    "arzulama",
    "hasret",
    "imrenme",
    "tahassür",
    "arzu",
    "arzusu"
  ]
}
```



- Also, I have implemented get translation API's comprehensive unit tests, which ensures it working smoothly and consistently.
- I have helped Ozan in the beginning of implementing and designing forum question answer endpoint aswell which is a cruical endpoint for our Forum structure. This API provides users the functionality to answer the shared questions or posts in the forum section providing an environment for effective learning.
- I have been also implementing Viewing the Score of a User For a Quiz with Mücahit Erdoğan Ünlü, which still needs some improvements.

#### Code Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
|Implement Unit Tests for Get Translation Endpoint| | [#716](https://github.com/bounswe/bounswe2024group11/issues/716) , [PR](https://github.com/bounswe/bounswe2024group11/pull/717)
|Implement Quiz Question Translate Endpoint| I have implemented get translation endpoint for users to  | [#656](https://github.com/bounswe/bounswe2024group11/issues/656) , [PR](https://github.com/bounswe/bounswe2024group11/pull/669)
|Implement Viewing the Score of a User For a Quiz| Me and Mücahit have been implementing an endpoint functionality to view the total score of the quiz for the user to increase the gamification. This calculation will be mostly based on the correct answers of users. Even though the most parts are done, this issue is still on progress since there are still problems. | [#652](https://github.com/bounswe/bounswe2024group11/issues/652) , [PR](https://github.com/bounswe/bounswe2024group11/pull/646)
|Non-compliance to ARIA and WCAG in Forum |I have reviewed this issue, which ensures that The forums page and forum inner page contain components that comply with WCAG and WAI-ARIA guidelines. These include missing labels for Upvote and Downvote buttons, improper linking and missing descriptions for forum cards, and missing descriptions for authors.  | [#603](https://github.com/bounswe/bounswe2024group11/issues/603)
|Implement ForumAnswerUpvote and ForumAnswerDownvote Models and a ModelViewSet for them in Django REST Framework| I have reviewed the `ForumAnswerUpvote` and `ForumAnswerDownvote` models, along with their `ModelViewSet`, to efficiently manage CRUD operations using Django REST Framework. These models track which user upvoted or downvoted a specific forum answer. | [#653](https://github.com/bounswe/bounswe2024group11/issues/653)


#### Management Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|-----------|-----------|--------------------|
|Document WCAG 2.1 |I have created documentation summarizing the Web Content Accessibility Guidelines (WCAG) 2.1 standards,which is providing an overview of accessibility principles and guidelines to ensure content is perceivable, operable, understandable, and robust.| [#596](https://github.com/bounswe/bounswe2024group11/issues/596)
|Outline the Software Quality | We have detailed software quality plan with strategies for unit test coverage and integration testing to ensure reliable and functional software throughout development with Mücahit.| [#650](https://github.com/bounswe/bounswe2024group11/issues/650)
| Design the Point Structure | We have designed a point structure for our quizzes, which is a crucial part to provide gamification aswell. | [#602](https://github.com/bounswe/bounswe2024group11/issues/602)
| Document User Stories | I have reviewed document user stories and ensured that user scenarios are relevant, consistent and revealing our functionalities. | [#614](https://github.com/bounswe/bounswe2024group11/issues/614)

#### PRs

|PR | Summary |
|---|---------|
|[#12](https://github.com/bounswe/bounswe2024group11/) | The quiz card component had conflicts with the demo component Hasan Kerem had made. The conflict was resolved by only accepting my branch because it is the source of truth for code responsible for design |

#### Additional

I have also documented the following. I have been with a friend when they were developing this endpoint. I was the main responsible for managing API contracts...

---
