### User Interface / User Experience

![Screenshot from 2024-12-20 20-16-18](https://github.com/user-attachments/assets/198bf2ef-0088-445c-a49b-524c629af052)
![Screenshot from 2024-12-20 20-17-09](https://github.com/user-attachments/assets/f2d36207-03a8-4d70-820e-0d2f790d4d3a)
![Screenshot from 2024-12-20 20-18-57](https://github.com/user-attachments/assets/e7729009-1fd7-485c-bed1-372561be949f)
![Screenshot from 2024-12-20 20-19-31](https://github.com/user-attachments/assets/984155cf-63ac-48c3-badc-92dd6db8c558)
![Screenshot from 2024-12-20 20-20-06](https://github.com/user-attachments/assets/6dd6f22e-1c50-4288-a3e3-ba7c0fb7df40)
![Screenshot from 2024-12-20 20-21-44](https://github.com/user-attachments/assets/7229d545-bdd2-4fa0-b7a5-69b4170f44af)
![Screenshot from 2024-12-20 20-22-45](https://github.com/user-attachments/assets/5e62a4ad-028f-45be-89b0-219ac35f55d5)
![Screenshot from 2024-12-20 20-24-53](https://github.com/user-attachments/assets/4db122cb-67b3-4411-b455-af1b1e725a46)
![Screenshot from 2024-12-20 20-25-50](https://github.com/user-attachments/assets/e8bbc79b-828f-401d-a405-fbc8d7b85ac3)
![Screenshot from 2024-12-20 20-26-20](https://github.com/user-attachments/assets/50b47369-3a5b-4d9c-8541-87a1a1581790)
![Screenshot from 2024-12-20 20-26-50](https://github.com/user-attachments/assets/08861951-a13d-4be4-9c6f-437b7c12121e)
![Screenshot from 2024-12-20 21-38-17](https://github.com/user-attachments/assets/9cd44f7b-29fb-4817-b1ba-ed75b86cfb15)
![Screenshot from 2024-12-20 21-37-57](https://github.com/user-attachments/assets/16f132ea-6f0d-4b33-9855-641511e63ffe)
![Screenshot from 2024-12-20 21-44-23](https://github.com/user-attachments/assets/e46265a8-efd7-47e8-9621-5bca9bfc8383)
![Screenshot from 2024-12-20 20-27-30](https://github.com/user-attachments/assets/da5a145b-b763-4176-b50c-ec13c0f0b27f)
![Screenshot from 2024-12-20 20-28-21](https://github.com/user-attachments/assets/e34822ee-8232-4c3e-8bd7-7db0ccc14082)
![Screenshot from 2024-12-20 20-28-49](https://github.com/user-attachments/assets/4fb60554-c5bb-47a0-bd80-c9fed14fc2f6)
![Screenshot from 2024-12-20 20-29-36](https://github.com/user-attachments/assets/7bf9dc5b-5716-4818-9ca8-37bbc89afa8a)
![Screenshot from 2024-12-20 20-29-53](https://github.com/user-attachments/assets/8698251a-4068-4597-886a-74da09594ad0)

[Link to the code in the project repository for user interface design](https://github.com/bounswe/bounswe2024group11/tree/main/client/src/routes).
The routes folder in this link contains all page routes displayed above in the screenshots. Every file with the extension of .tsx contains user interface designs.

### Scenario

Ali Yılmaz is a university student in Turkey who is passionate about cars and improving his English skills to enhance his career prospects and travel opportunities. He has a busy schedule with classes and a part-time job, so he often studies English during short breaks between his commitments. He wants to solve quizzes. Ali has tried several language-learning apps before, but he often felt they lacked culturally relevant content and practical learning resources tailored to his needs as a Turkish speaker. So he wants to see quizzes pertinent to his interests. Since he is just learning English, he does not wish to see quizzes too hard for him but he also wants to see harder quizzes when he improves his English sufficiently. However, just having quizzes is not enough for him. He needs a competition mechanism to keep him motivated and engaged. He wants to compete against other users and be able to get achievements.
He also wants to create online quizzes about the topics he likes when he becomes more proficient. He wants to tag the quizzes with the right topic tags so that other people sharing similar interests can solve his quizzes. He believes hints can be useful in some questions because this would help others solve his quiz when they are stuck. He sorely needed hints when he got stuck while doing exercises on other platforms.
Recently, a friend mentioned Turquiz, an app designed specifically for Turkish speakers learning English, which combines interactive quizzes with community-driven forums for discussion and practice. He wants to try it out but he feels like he can be lost and not be able to get the content he wants so he would appreciate feed that is tailored to his needs.
He wants to use the forum feature of the platform in order to deeply learn about cars in English. Moreover, he wants to discover other users, that are interested in cars on the platform and follow them for further related content in English. He also wants to upvote and bookmark the posts he likes, downvote the ones he dislikes, and block the authors of those posts.

#### Features and work completed to realize this scenario

- "He wants to solve quizzes.": Turquiz allows users to solve quizzes.
- "So he wants to see quizzes pertinent to his interests.": Turquiz allows users to search quizzes semantically based on their tags.
- "he does not wish to see quizzes too hard for him": Turquiz only shows quizzes at the difficulty level of the users.
- "he also wants to see harder quizzes when he improves his English sufficiently.": Turquiz allows users to update their proficiency level on their profile
- "He wants to compete against other users and be able to get achievements": Turquiz has a leaderboard ranking users based on points and an achievement system displaying badges on the user profile and badges page showing all achievements
- "He also wants to create online quizzes about the topics he likes": Turquiz allows quiz creation 
- "He wants to tag the quizzes with the right topic tags": Turquiz allows tag addition to adding topics while creating quizzes
- "He believes hints can be useful in some questions": Turquiz allows adding hints while creating quizzes and displaying hints while solving quizzes.
- "Interactive quizzes": Quizzes provide auditory feedback upon solving each question and allow users to review their mistakes which can be done by going to the quizzes taken section of the profile page.
- "he would appreciate a feed that is tailored to his needs": Turquiz provides a homepage tailored to users' interests. The users can add and remove new interest from this page.
- "He wants to use the forum feature of the platform to deeply learn about cars in English": Turquiz provides a forum page displaying forum questions that allow semantic searching.
- "He wants to discover other users, that are interested in cars": Homepage and forum page containing forum questions and quizzes that have links to the profile of the authors' of the contents 
- "Follow them for further related content in English": The profile page contains a follow button to follow users
- "He also wants to upvote and bookmark the posts he likes, downvote the ones he dislikes": Forum questions allow users to upvote, downvote, or bookmark them.
- " and block the authors of those posts": The profile page contains a block button to block users
