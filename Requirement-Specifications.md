## Glossary
* User: A person who uses the application or website. Can be registered or not registered.
* Guest user: A user who uses the application or website without logging in to the system.
* Registered user: A user who is registered and uses the application or website as logged in.
* Username: A unique string that identifies the registered user.
* Password: A string that is used by the user to authenticate the system.
* Account: An instance associated with the user when a user registers to the system.
* Post: 
* Follow: A user-to-user interaction 
## 1. Functional Requirements

### 1.1 User Requirements
<details>
  <summary>1.1.1 Account Requirements</summary>

* 1.1.1.1 Users shall be able to register the system.
  * 1.1.1.1.1 Users shall provide a unique username, email, and password for registration. 
  * 1.1.1.1.2 Users should be able to provide additional personal information for their profile mentioned in 1.1.1.6. (should this be in authentication?)

* 1.1.1.2 Registered users shall be able to log in to the system.
  * 1.1.1.2.1 Registered users shall provide their username and password for authentication.

* 1.1.1.3 Registered users shall be able to reset their passwords.

* 1.1.1.4 Registered users shall be able to delete their accounts.

* 1.1.1.5 Registered users shall be able to log out from the system.

* 1.1.1.6 Registered users shall have a profile page.
  * 1.1.1.6.1 Registered users shall be able to edit their profile.
  * 1.1.1.6.2 Registered users shall be able to put up a profile picture.
  * 1.1.1.6.3 Registered users shall be able to put up a biography.
</details>

<details>
  <summary>1.1.2 Post Requirements</summary>

* 1.1.2.1 Registered users shall be able to create posts.
  * 1.1.2.1.1 The post creator shall provide a title and text to create the post.
  * 1.1.2.1.2 The post creator should be able to provide an image for the post.
  * 1.1.2.1.3 Users shall be able to see the post.
  * 1.1.2.1.4 Users shall be able to see the creator of the post.

* 1.1.2.2 Registered users shall be able to like a post.
  * 1.1.2.2.1 Users shall be able to see how many people have liked the post.
  * 1.1.2.2.2 Users shall be able to see who liked the post.

* 1.1.2.3 Registered users shall be able to comment on a post.
  * 1.1.2.3.1 Users shall be able to see the comments on the post.
  * 1.1.2.3.2 Users shall be able to see how many people have commented on the post.
  * 1.1.2.3.3 Registered users shall be able to reply to the comment.

* 1.1.2.4 Registered users shall be able to bookmark a post.
  * 1.1.2.4.1 Users shall be able to see how many people have bookmarked the post.

* 1.1.2.5 Registered users shall be able to edit their posts.
  * 1.1.2.5.1 Users shall be able to see that the post is edited.

* 1.1.2.6 Registered users shall be able to delete their posts.
  * 1.1.2.6.1 Users should not be able to see a deleted post.
</details>

<details>
  <summary> 1.1.3 User Interaction Requirements </summary>

* 1.1.3.1 User-to-User Interactions
  * 1.1.3.1.1 Registered users shall be able to follow other registered users.
    * 1.1.3.2.1.1 Users shall be able to see the followers of a registered user.
    * 1.1.3.2.1.2 Users shall be able to see how many people follow a registered user.
    * 1.1.3.2.1.3 Users shall be able to see the people whom a registered user follows.
    * 1.1.3.2.1.4 Users shall be able to see how many people a registered user follows.

  * 1.1.3.1.2 Registered users shall be able to mute other registered users.
    * 1.1.3.1.2.1 Registered users should not be able to see muted users' posts in search results.

  * 1.1.3.1.3 Registered users shall be able to block other registered users.
    * 1.1.3.1.3.1 Registered users who have been blocked by another user should not be able to see the posts whose author is the blocker.

  * 1.1.3.1.4 Registered users shall be able to unfollow a followed registered user.

* 1.1.3.2 User-to-System Interactions
  * 1.1.3.2.1 Users shall be able to search in the posts.
    * 1.1.3.2.1.1 Users shall be able to sort the results by most liked or most recent.

</details>

<details>
  <summary>1.1.4 Profile Requirements</summary>



* 1.1.4.2 The profile page shall show the followers and followings of the profile owner.


</details>


   
### 1.2 System Requirements
<details>
  <summary>1.2.1 Searching and Browsing Requirements</summary>

  * 1.2.1.1 The system shall implement semantic searching.
  * 1.2.1.2 The system should implement basic searching. (is this required?)
  * 1.2.1.3 The system shall provide browsing as a result of a search.
  * 1.2.1.4 The system should allow users to sort the results by most liked or most recent.
  * 1.2.1.5 The system should allow users to filter the results according to the posts' writers and date of posting.

</details>
<details>
  <summary>1.2.2 Feed Requirements</summary>

  * 1.2.2.1 The system should provide a feed for all users. (is feed required? since it is a browsing project)
</details>

<details>
  <summary>1.2.3 Enhancing the User Experience</summary>
  
  * 1.2.3.1 The system shall utilize Wikidata API to provide information such as metadata of a hero.
</details>

<details>
  <summary>1.2.4 Authentication Requirements</summary>

  * 1.2.4.1 The system shall store each user's username, email, and password information.
  * 1.2.4.2 The system shall only allow a username that is not used before upon registration.
  * 1.2.4.3 The system shall remove the user's information when a user deletes his account. 
  * 1.2.4.4 The system shall prevent unauthorized usage when a user logs out.
  * 1.2.4.5 The system shall hash users' password information.
</details>

<details>
  <summary>1.2.5 Post Requirements</summary>

  * 1.2.5.1 The system shall remove the post if a user deletes his post.
  * 1.2.5.2 The system should remove the author's username from the post if a user disassociates himself from his post.
  * 1.2.5.3 The system should update the post if a user edits his post.
  
</details>

<details>
  <summary>1.2.6 Web and Mobile API</summary>

  * 1.2.6.1 The system shall provide an API that will be used by Web clients. 
  * 1.2.6.2 The system shall provide an API that will be used by Mobile clients.  
  
</details>



## 2. Non-functional Requirements
<!--- we can ask for further info about how to decide limitations (i.e. Is this okay?: The system shall return the search result under 1 sec --->
### 2.1 Performance Requirements

  
  
<details>
  <summary>2.1.1 Response Time</summary>

 * 2.1.1.1 The system should have a maximum amount of time for the operations. 
   * 2.1.1.1.2 The system should have a maximum amount of time to load and render completely in the user's browser.
   * 2.1.1.1.3 The system should have a maximum amount of time for searching queries.

</details>
<details>
  <summary>2.1.2 Resource Utilization</summary>

 * 2.1.2.1 The system should have a threshold level for CPU Utilization, ensuring that CPU resources are efficiently utilized.
 * 2.1.2.2 The system should have a threshold level for memory Utilization, ensuring that memory resources are efficiently utilized.

</details>

### 2.2 Scalability Requirements

  
<details>
  <summary>2.2.1 Horizontal Scalability</summary>

 * 2.2.1.1 The system should scale out by adding additional servers, instances, or nodes to accommodate increasing user loads while maintaining performance.

</details>

<details>
  <summary>2.2.2 Vertical Scalability</summary>

 * 2.2.2.1 The system should allow individual components or resources to be upgraded or enhanced as needed to accommodate growing demands.

</details>

### 2.3 Reliability Requirements

<details>
  <summary>2.3.1 Availability</summary>

 * 2.3.1.1 The system should have a specified level of availability, including uptime targets and acceptable downtime for maintenance and upgrades.

</details>

<details>
  <summary>2.3.2 Fault Tolerance</summary>

 * 2.3.2.1 The system should have measures to remain operational in the event of hardware failures, software errors, or network disruptions.
</details>

<details>
  <summary>2.3.3 Disaster Recovery</summary>

 * 2.3.3.1 The system should have a plan for recovering the system and data in the event of catastrophic failures, including backup and restore procedures, failover mechanisms, and data replication strategies.
</details>

### 2.4 Security Requirements

<details>
  <summary>2.4.1 Authentication</summary>

 * 2.4.1.1 The system should implement secure authentication mechanisms, such as password-based authentication, multi-factor authentication (MFA), or single sign-on (SSO), to verify the identities of users accessing the system.

</details>

<details>
  <summary>2.4.2 Authorization</summary>

 * 2.4.2.1 The system should have control policies and permissions to restrict users' actions and data access based on their roles, privileges, and responsibilities.

</details>

<details>
  <summary>2.4.3 Secure Communications</summary>

 * 2.4.3.1 The system should have secured communication channels between system components, including HTTPS for web communications, SSH for secure shell access, and VPN for remote access.(bu maddeyi çıkarabiliriz çok gerekli olduğundan emin değilim)

</details>


<details>
  <summary>2.4.4 User Privacy</summary>

 * 2.4.4.1 The system should protect user privacy and personal data, including compliance with data protection regulations such as GDPR, HIPAA, or CCPA.
</details>

### 2.5 Compatibility Requirements

<details>
  <summary>2.5.1 Platform Compatibility</summary>

 * 2.5.1.1 The system should have compatibility with various operating systems. 
</details>

<details>
  <summary>2.5.2 Browser Compatibility</summary>

 * 2.5.2.1 The system should have compatibility with multiple web browsers. 
</details>

<details>
  <summary>2.5.3 Mobile Compatibility</summary>

 * 2.5.3.1 The system should have compatibility with different mobile devices. 
</details>




### 2.6 Documentation Requirements (bu bölüm çıkarılabilir)

<details>
  <summary>2.6.1 User Documentation</summary>

 * 2.6.1.1 The system should have a user manual that shows how to use the system effectively.
   * 2.6.1.1.1 User manual should have instructions.
   * 2.6.1.1.2 User manual should have screenshots.
   * 2.6.1.1.3 User manual should have examples.
</details>

<details>
  <summary>2.6.2 Technical Documentation</summary>

 * 2.6.2.1 The system should have a technical manual that explains its architecture.
   * 2.6.2.1.1 Technical manual should have design decisions.
   * 2.6.2.1.2 Technical manual should have components.
   * 2.6.2.1.3 Technical manual should have dependencies.
</details>

<details>
  <summary>2.6.3 Maintenance Documentation</summary>

 * 2.6.3.1 The system should have a maintenance manual to guide developers.
   * 2.6.3.1.1 The maintenance manual should have maintenance procedures.
   * 2.6.3.1.2 The maintenance manual should have support contact information.
</details>

<details>
  <summary>2.6.4 Release Notes</summary>

 * 2.6.4.1 The system should have release notes to guide users.
   * 2.6.4.1.1 Release notes should have new features.
   * 2.6.4.1.2 Release notes should have bug fixes.
   * 2.6.4.1.3 Release notes should have version numbers.
   * 2.6.4.1.4 Release notes should have release dates.
</details>



<!--- 3. Additional notes for future (will be deleted) --->
<!--- tüm non-functional maddelere should koydum default olarak önerilere göre shall yapabiliriz --->
