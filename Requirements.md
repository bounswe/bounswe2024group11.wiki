* This is the updated version of the [Requirements Milestone 1 Version](https://github.com/bounswe/bounswe2024group11/wiki/Requirements-Milestone-1-Version) according to the feedback from the assistant.

## 📗 Glossary
<!--- at the end, alphabetically sort --->
* __User:__ A person who uses the application or website. Can be registered or unregistered.
* __Guest user:__ A user who uses the application or website without logging in to the system.
* __Registered user:__ A user who is registered and uses the application or website as logged in.
* __Username:__ A unique string that identifies the registered user.
* __Password:__ A string that is used by the user to authenticate the system.
* __Account:__ An instance associated with the user when a user registers to the system.
* __Post:__ An instance that has a title, a text, an image (optionally), a publication and an edit date, an author, a comment section, 
like counter, a list of people that liked the post. 
* __Author:__ A registered user and the creator of a post.
* __Profile:__ The page where a registered user's username, biography, profile picture, registration date, following list, and follower list are presented.
* __Mute:__ When a registered user mutes another registered user, he will no longer see posts of the muted user.
* __Block:__ When a registered user blocks another registered user, the blocked user will no longer see posts of the blocker.
* __Feed:__ A list of posts presented to a user.
* __Metadata Information:__ Information about a topic, a character, etc. that is available on Wikidata.
* __Semantic Searching:__ A simple search key taken from user is used to query simple text searching of posts and to query Wikidata API as well. Values obtained from the property fields of the Wikidata structure are used to query for additional posts. Thus, semantic search is achieved. Example: If user types "spider man", first, posts that include this keyword are returned. Second, posts that include his name "Peter Parker" are also returned. Additionally, posts that include his spouse Mary Jane Watson are returned etc.

## 🧱 1. Functional Requirements

### 1.1 User Requirements
<details>
  <summary>1.1.1 Account Requirements</summary>

* 1.1.1.1 Users shall be able to register the system by providing a username, email, and password.

* 1.1.1.2 Registered users shall be able to log in to the system by providing username and password.

* 1.1.1.3 Registered users shall be able to reset their passwords.
  * 1.1.1.3.1 Registered users shall receive email when they reset their passwords.

* 1.1.1.4 Registered users shall be able to delete their accounts.
  * 1.1.1.4.1 Registered users shall receive email when they delete their accounts.
* 1.1.1.5 Registered users shall be able to log out from the system.

* 1.1.1.6 Registered users should have a profile page.
  * 1.1.1.6.1 Registered users should be able to edit their profile.
  * 1.1.1.6.2 Registered users should be able to put up a profile picture.
  * 1.1.1.6.3 Registered users should be able to put up a biography.
</details>

<details>
  <summary>1.1.2 Post Requirements</summary>

* 1.1.2.1 Create
  * 1.1.2.1.1 Registered users shall be able to create posts by providing a title and text.
  * 1.1.2.1.2 The post author should be able to provide an image for the post.
  * 1.1.2.1.3 Users shall be able to see the author of the post.

* 1.1.2.2 Like
  * 1.1.2.2.1 Users shall be able to see how many people have liked the post.
  * 1.1.2.2.2 Users shall be able to see who liked the post.
  * 1.1.2.2.3 Registered users shall be able to like a post.
  * 1.1.2.2.4 Registered users shall be able to unlike a post.

* 1.1.2.3 Comment
  * 1.1.2.3.1 Users should be able to see the comments on the post.
  * 1.1.2.3.2 Users should be able to see how many comments are there on the post.
  * 1.1.2.3.3 Registered users should be able to reply to the comment.
  * 1.1.2.3.4 Registered users should be able to comment on a post.

* 1.1.2.4 Bookmark
  * 1.1.2.4.1 Users should be able to see how many people have bookmarked the post.
  * 1.1.2.4.2 Registered users shall be able to bookmark a post.
  * 1.1.2.4.3 Registered users shall be able to unbookmark a post.

* 1.1.2.5 Edit
  * 1.1.2.5.1 Users should be able to see that the post is edited.
  * 1.1.2.5.2 Registered users should be able to edit their own posts.

* 1.1.2.6 Delete
  * 1.1.2.6.1 Users should not be able to see a deleted post.
  * 1.1.2.6.2 Registered users should be able to delete their posts.

* 1.1.2.7 Disassociation
  * 1.1.2.7.1 Users should not be able to see a disassociated post's author.
  * 1.1.2.7.2 Registered users should be able to disassociate themselves from their posts.


</details>

<details>
  <summary>1.1.3 User Interaction Requirements </summary>

* 1.1.3.1 User-to-User Interactions
  * 1.1.3.1.1 Registered users shall be able to follow other registered users.
    * 1.1.3.1.1.1 Users shall be able to see the followers of a registered user.
    * 1.1.3.1.1.2 Users shall be able to see how many people follow a registered user.
    * 1.1.3.1.1.3 Users shall be able to see the people whom a registered user follows.
    * 1.1.3.1.1.4 Users shall be able to see how many people a registered user follows.

  * 1.1.3.1.2 Registered users should be able to mute other registered users.
    * 1.1.3.1.2.1 Registered users should not be able to see muted users' posts in search results.

  * 1.1.3.1.3 Registered users should be able to block other registered users.
    * 1.1.3.1.3.1 Registered users who have been blocked by another user should not be able to see the posts whose author is the blocker.

  * 1.1.3.1.4 Registered users shall be able to unfollow a followed registered user.

* 1.1.3.2 User-to-System Interactions
  * 1.1.3.2.1 Users shall be able to search for posts.
    * 1.1.3.2.1.1 Users should be able to sort the results by most liked or most recent.
    * 1.1.3.2.1.2 Users should be able to filter the results according to the posts' authors and date of posting.

</details>
<details>
  <summary>1.1.4 Searching and Browsing Requirements</summary>

  * 1.1.4.1 Users shall be able to search for posts by semantic searching.
  * 1.1.4.2 Users shall be able to see metadata information about his search obtained from Wikidata API.
  * 1.1.4.3 Users should be able to sort the results by most liked or most recent.
  * 1.1.4.4 Users should be able to filter the results according to authors and publication date.

</details>

   
### 1.2 System Requirements

<details>
  <summary>1.2.2 Feed Requirements</summary>

  * 1.2.2.1 The system should provide a feed for users.
    * 1.2.2.1.1 The system should show recently published posts to guest users.
    * 1.2.2.1.2 The system should show the registered user's followings' recently published posts to the registered user.

</details>


<details>
  <summary>1.2.3 Authentication Requirements</summary>

  * 1.2.3.1 The system shall only allow a username and an email address that is not used before upon registration.
  * 1.2.3.2 The system shall remove the user's information when a user deletes his account. 
  * 1.2.3.3 The system shall hash users' authentication information.
</details>

## ✨ 2. Non-functional Requirements
### 2.1 Performance Requirements
  
<details>
  <summary>2.1.1 Response Time</summary>

 * 2.1.1.1 The system-user interaction should respond in an acceptable time.
 * 2.1.1.2 The system-network interaction should result in an acceptable time.

</details>
<details>
  <summary>2.1.2 Resource Utilization</summary>

 * 2.1.2.1 The system should use CPU in an efficient manner. 
 * 2.1.2.2 The system should use memory in an efficient manner.

</details>

### 2.2 Security Requirements

<details>
  <summary>2.2.1 Authentication</summary>

 * 2.2.1.1 The system should implement password-based authentication.

</details>

<details>
  <summary>2.2.2 Authorization</summary>

 * 2.2.2.1 The system should prevent unauthorized access to accounts.

</details>

<details>
  <summary>2.2.3 Secure Communications</summary>

 * 2.2.3.1 The system should be encrypted and secured by HTTPS protocol.

</details>


<details>
  <summary>2.2.4 User Privacy</summary>

 * 2.2.4.1 The users should accept the terms of use and privacy policy upon registration.
 * 2.2.4.2 The system must follow the rules of [KVKK](https://tr.wikipedia.org/wiki/Ki%C5%9Fisel_Verileri_Koruma_Kurumu) and [GDPR](https://tr.wikipedia.org/wiki/Genel_Veri_Koruma_Y%C3%B6netmeli%C4%9Fi).
</details>

### 2.3 Compatibility Requirements

<details>
  <summary>2.3.1 Browser Compatibility</summary>

 * 2.3.1.1 The system should support Chrome version 124.0.6356.6 or later.
</details>

<details>
  <summary>2.3.2 Mobile Compatibility</summary>

 * 2.3.2.1 The system should support Android version 14 or later. 
</details>

<!--- 3. Additional notes for future (will be deleted) --->
