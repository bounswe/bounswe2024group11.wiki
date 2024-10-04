## 📗 Glossary
<!--- at the end, alphabetically sort --->
* __Question__: These can be posted on the forum by the registered users and the other registered users can post answers to them.
* __Answer__: These can be posted to respond the questions by the registered users.

## 🧱 1. Functional Requirements

### 1.1 User Requirements

<details>
  <summary>1.1.1 Account Requirements</summary>

* 1.1.1.1 Users shall be able to register the system.
* 1.1.1.2 Registered users shall be able to log in to the system.
* 1.1.1.3 Registered users should be able to reset their passwords. <!-- kalkabilir -->
* 1.1.1.4 Registered users should be able to delete their accounts. <!-- kalkabilir -->
* 1.1.1.5 Registered users shall be able to log out from the system.
* 1.1.1.6 Registered users should have a profile page.
* 1.1.1.7 Registered users should be able to edit their profile.
* 1.1.1.8 Registered users should be able to choose and change their proficiency level in English.
* 1.1.1.9 Registered users should be able to put up a profile picture. <!-- kalkabilir -->
* 1.1.1.10 Registered users should be able to put up a biography. <!-- kalkabilir -->

BY PROVIDING:
- registration: a username, an email, their proficiency level in English, a password
- login: a username, a password

</details>

<details>
  <summary>1.1.2 Quiz Requirements</summary>

* 1.1.2.1 Registered users shall be able to create quizzes.
* 1.1.2.2 Registered users shall be able to create quiz questions.
* 1.1.2.3 Registered users should be able to duplicate a quiz previously created in order to edit it.
* 1.1.2.4 Registered users shall be able to delete quizzes created by themselves.
* 1.1.2.6 Users shall be able to view any quizzes.
* 1.1.2.7 Registered users shall be able to take quizzes at their difficulty levels.
* 1.1.2.8 Users should be able to search quizzes semantically.
* 1.1.2.9 Registered users should be able to rate the quizzes they took.
* 1.1.2.10 Registered users shall be able to get points from the quizzes they take. ???
* 1.1.2.11 Registered users shall be able to view a quiz feed.


NOTE:
- Users should be able to see the creator of the quiz.
BY PROVIDING:
- quiz: title, tags, description, difficulty level, question format
- question: a question word, and the options?
- 1.1.2.5 Registered users shall not be able to edit quizzes. ??? (Varligi soru isareti, sorulari editlemeyip metadata editleyebilir mi?) (shall not'lar req'in parçası değil ancak bir notun parçası olabilir. çünkü burada ne yapabileceğini yazıyoruz)


</details>

<details>
  <summary>1.1.3 Forum Requirements</summary>

* 1.1.3.1 Registered users shall be able to create forum questions.
* 1.1.3.2 Registered users shall be able to answer forum questions.
* 1.1.3.3 Users shall be able to view any forum questions.
* 1.1.3.4 Users shall be able to search forum questions semantically.
* 1.1.3.5 Registered users should be able to upvote and downvote any forum questions and their answers.
* 1.1.3.6 Users should be able to view the number of upvotes and downvotes of forum questions and their answers.
* 1.1.3.7 Registered users should be able to bookmark forum questions.
* 1.1.3.8 Registered users should be able to unbookmark forum questions that they currently bookmark.
* 1.1.3.9 Registered users shall be able to view a forum feed.


NOTE:
- Users should be able to see the author of the question.
- Registered users shall be able to link their questions utilizing Linked Data.
BY PROVIDING:
- forum question: a title, a text, hashtags
- answer: a text

</details>

<details>
  <summary>1.1.4 User-to-User Interactions</summary>

* 1.1.4.1 Registered users shall be able to follow other registered users.
* 1.1.4.2 Registered users shall be able to unfollow users they currently follow.
* 1.1.4.3 Registered users should be able to block other registered users.
* 1.1.4.4 Registered users should be able to unblock users they currently block.

</details>

   
### 1.2 System Requirements

<details>
  <summary>1.2.1 Gamification Requirements</summary>

* 1.2.1.1 The system should give users badges.
* ...

#### Gamification
- Badge system (XP, Follow/Follower, Quiz number, wrong questions, forum asks/answers, quiz/question/answer upvotes)
- Leaderboard
- League system
- Friend streak
- Daily quest
- Level system
- Duel/Trivia

</details>

<details>
  <summary>1.2.2 Other Requirements</summary>

* 1.2.2.1 Babelnet
* 1.2.2.2 Notifications?

</details>

## ✨ 2. Non-functional Requirements

* 2.1 W3C
* 2.2 GDPR
* 2.3 Compatibility

<!--- 3. Additional notes for future (will be deleted) --->
