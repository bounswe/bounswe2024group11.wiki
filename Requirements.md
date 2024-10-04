# Description
This is a Software Requirements Specification document for CMPE451 class. The previous year's requirements document is moved to [previous requirements](https://github.com/bounswe/bounswe2024group11/wiki/%5BOLD%5DRequirements)

## 📗 Glossary
<!--- at the end, alphabetically sort --->
* __Forum:__ It is where registered users post and answer questions about English. 
* __Forum Question__: Forum questions have a title, a text, and tag(s). The questions may or may not be related to quizzes.
* __Forum Answer__: Forum answers are for the forum questions. The answers have only a text.
* __Quiz:__ Quizzes have one type of quiz question, a proficiency level, and tag(s).
* __Quiz Questions:__ Quiz questions have a question word and multiple answers. Only one answer is true.
* __Quiz Question Types:__ There are 3 question types: 1) matching an English word with its Turkish counterpart, 2) vice versa, 3) matching an English word with a sense out of choices
* __Semantic Search:__ Semantic search is used while searching for forum questions and quizzes. Semantic search utilizes Linked Data (such as Lexvo) using their tag(s) to link them semantically.
* __Tag:__ A tag is one or multiple words with a unique Linked Data ID. 
* __User:__ A user is anyone regardless of being registered.
* __Registered User:__ A registered user is anyone who has an account with a unique username. They register with a username and a password. They log in with their username and password.
* __Profile:__ A profile is where users can see each others' biographies, badges, proficiency levels, followers, followings, the quizzes that they created, and the forum questions or answers that they posted. Registered users can also see their own duels and bookmarked forum questions and quizzes. (profile'ın bu kadar ayrıntılı olmasına gerek yok)
* __Badge:__ A badge is a reward that is given to registered users when they achieve a milestone.
* __Proficiency Level:__ Proficiency levels show users' and quizzes difficulty level as beginner (A), intermediate (B), and advanced (C). They are used to match users with their level of quizzes.
* __Forum Feed:__ A forum feed is where users see newly posted forum questions. There are 2 types of forum feeds: 1) users see newly posted questions, 2) Registered users see questions of their following users and following tags.
* __Quiz Feed:__ A quiz feed is where users see newly posted quizzes. There are 2 types of quiz feeds: 1) users see newly posted quizzes, 2) Registered users see quizzes of their following users and following tags.
* __Duel:__ A registered user can challenge another registered user to solve the same quiz and declare the winner with the highest point.
* __Leaderboard:__ Registered users can see their global ranking at their proficiency level.
* __Daily Quest Streak:__ Registered users have a counter for the consequent days that they solved at least one quiz.


NOTE:
Glossary'de bazı yerler ayrıntılı olmuş olabilir. Sadeleşmeye gidilebilir.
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
* 1.1.1.8 Registered users should be able to set their proficiency level in English.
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
* 1.1.3.5 Registered users should be able to upvote forum questions.
* 1.1.3.6 Registered users should be able to downvote forum questions.
* 1.1.3.5 Registered users should be able to upvote forum answers.
* 1.1.3.5 Registered users should be able to downvote forum answers.
* 1.1.3.7 Users should be able to view the number of upvotes and downvotes of forum questions and their answers.
* 1.1.3.8 Registered users should be able to bookmark forum questions.
* 1.1.3.9 Registered users should be able to unbookmark forum questions that they currently bookmark.
* 1.1.3.10 Registered users shall be able to view a forum feed.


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
