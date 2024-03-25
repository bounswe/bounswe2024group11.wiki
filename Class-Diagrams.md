```mermaid
classDiagram

    class User{
        <<abstract>>
        +login(username: String, password: String) int
   
    }
    class GuestUser{
        +register(username: String, email: String, password: String) int
    }
    class RegisteredUser{
        -username: String
        -profile: Profile
        -password: String
        -blocked_list: List~RegisteredUser~
        -muted_list: List~RegisteredUser~
        +getProfile() Profile
        +getUsername() String
        
    }
    class Profile{
        -email: String
        -biography: String
        -profile_picture: Image    
        -registration_date: Date
        -following_list: List~RegisteredUser~ 
        -follower_list: List~RegisteredUser~ 
        +getEmail() String
        +setEmail(email: String) int
        +getBiography() String
        +setBiography(biography: String) int        
        +getProfilePicture() Image
        +setProfilePicture(image: Image) int        
    }
    class Post {
        -title: String
        -text: String
        -image: Image
        -publication_date: Date
        -edit_date: Date
        -author: RegisteredUser
        -comments: List~Comment~
        -like_count: int
        -like_list: List~RegisteredUser~
        <!--- can be username list --->
        -bookmark_count: int
        -comment_count: int
    }  
    class Comment{
        -title: String
        -text: String
        -publication_date: Date
        -author: RegisteredUser
        -comments: List~Comment~
        <!--- can be removed --->
    }
    class Feed{
        -post_list
    }
    class SearchEngine{
        +searchPostByKeyword(keyword: String) List~Post~
        +sortByDate() List~Post~
    }
    class WikidataSearch{
        
    }
    Profile "1" *-- "1" RegisteredUser
    User <|-- RegisteredUser
    User <|-- GuestUser
```