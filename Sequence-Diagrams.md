## Viewset To Database
This is a generic sequence. Other models follows this.
```mermaid
sequenceDiagram
    Viewset->>+Controller: create(RequestObject)
    Controller->>+Serializer: create(RequestObject)
    Serializer->>+Model: create(SerialObject)
    Model->>+Database: create(ModelObject)
    alt saving is successful
    Database-->>Model: success
    Model-->>Serializer: success
    Serializer-->>Controller: success
    Controller-->>Viewset: success
    else
    Database-->>Model: failure
    Model-->>Serializer: failure
    Serializer-->>Viewset: failure
    Controller-->>Viewset: failure
    end
```

## Create Quiz

```mermaid
sequenceDiagram
    loop For each Quiz Question
    loop For question word for each question choice
    Registered User->>+BabelNetClient: fetch_synsets(keyword)
    BabelNetClient->>+BabelNetAPI:get_synsets(keyword, api_key)
    BabelNetAPI-->>BabelNetClient: translation list
    BabelNetClient-->>Registered User: translation list
    end
    end
    Registered User->>+QuizViewset: create(QuizQuestion)
    alt saving is successful
    QuizViewset-->>Registered User: success
    else
    QuizViewset-->>Registered User: failure
    end
```
## Create Forum Question
```mermaid
sequenceDiagram
    Registered User->>+BabelNetClient: fetch_synsets(keyword)
    BabelNetClient->>+BabelNetAPI:get_synsets(keyword, api_key)
    BabelNetAPI-->>BabelNetClient: entity list
    BabelNetClient-->>Registered User: entity list
    Registered User->>+ForumQuestionViewset: create(ForumQuestion)
    alt 
    ForumQuestionViewset-->>Registered User: success
    else
    ForumQuestionViewset-->>Registered User: failure
    end
```
## Semantic Search for Forum
```mermaid
sequenceDiagram

    Registered User->>+BabelNetClient: fetch_synsets(keyword)
    BabelNetClient->>+BabelNetAPI:get_synsets(keyword, api_key)
    BabelNetAPI-->>BabelNetClient: entity list
    BabelNetClient-->>Registered User: entity list
    Registered User->>+ForumQuestionFeedViewset: get(entityId)
    
    alt 
    ForumQuestionFeedViewset-->>Registered User: success
    else
    ForumQuestionFeedViewset-->>Registered User: failure
    end
```

## Semantic Search for Quiz
```mermaid
sequenceDiagram

    Registered User->>+BabelNetClient: fetch_synsets(keyword)
    BabelNetClient->>+BabelNetAPI:get_synsets(keyword, api_key)
    BabelNetAPI-->>BabelNetClient: entity list
    BabelNetClient-->>Registered User: entity list
    Registered User->>+QuizFeedViewset: get(entityId)
    
    alt 
    QuizFeedViewset-->>Registered User: success
    else
    QuizFeedViewset-->>Registered User: failure
    end
```







----------------------------------------------------------------------------
----------------------------------------------------------------------------
----------------------------------------------------------------------------
----------------------------------------------------------------------------
----------------------------------------------------------------------------
----------------------------------------------------------------------------
# OLD DIAGRAMS



## Search Post

```mermaid
sequenceDiagram
    participant RegisteredUser
    participant SearchEngine
    participant WikiData
    participant ContentController
    participant Database

    Activate RegisteredUser

    RegisteredUser ->> SearchEngine : search keyword, createFilter()
    Activate SearchEngine

    SearchEngine ->> WikiData : query(keyword)
    Activate WikiData

    WikiData -->> SearchEngine : return List<WikiData_Entity>
    Deactivate WikiData

    SearchEngine ->> RegisteredUser : ask for WikiData_Entity selection

    RegisteredUser -->> SearchEngine : selected WikiData_Entity

    SearchEngine ->> WikiData : get_keywords(WikiData_Entity)
    Activate WikiData

    WikiData ->> SearchEngine : return new_keyword_list<keyword>
    Deactivate WikiData

    SearchEngine ->> ContentController : find(new_keyword_list)
    Activate ContentController
    ContentController->> Database: get matching content
    Activate Database
    Database -->> ContentController : return List<Post>
    Deactivate Database
    ContentController -->> SearchEngine : return List<Post>
    Deactivate ContentController


    SearchEngine ->> RegisteredUser : filter(post_list, filter)
    Deactivate SearchEngine
    Deactivate RegisteredUser

```

## View Post

```mermaid
sequenceDiagram
Registered User->>ContentController: getPost(post)
ContentController->>+Database: retrieve post from database
Database-->>ContentController: post
alt success
    ContentController->>Wikidata: getInfoBox(qid: String)
    Wikidata-->>ContentController: success
    ContentController-->>Registered User: success
else failure
    Database-->>-ContentController: failure
    ContentController-->>Registered User: failure
end
```

## Bookmark Post

```mermaid
sequenceDiagram
    Registered User->>+ContentController: getPost(post_id)
    ContentController->>+ Database: get post
    Activate Registered User
    alt saving is successful
        Database-->>ContentController: Post
        ContentController-->>Registered User: Post
        Registered User->>ContentController: bookmarkPost(post)
        ContentController->>+ Database: save bookmark action into database
        Database-->>ContentController: success
        ContentController-->>Registered User: success
    else failure
        Database-->>-ContentController: failure
        ContentController-->>-Registered User: failure
    end
    Deactivate Registered User
```

## Block User

```mermaid
sequenceDiagram
    Registered User->>+ UserController: getUser(username)
    Activate Registered User
    UserController->>+ Database: get user profile
    alt user blocking is successful
        Database-->>UserController: profile
        UserController -->> Registered User: profile
        Registered User->> UserController: blockUser(username)
        UserController->> Database: save the block action
        Database-->>UserController: success
        UserController -->> Registered User: success

    else failure
        Database-->>-UserController: failure
        UserController-->>-Registered User: failure
    end    
    Deactivate Registered User

```



## Reset Password 

```mermaid
sequenceDiagram
    Registered User->>+ UserController: login(username: String, password: String) 
    Activate Registered User
    UserController->>+ Database: verify credentials
    alt reset password is successful
        Database-->>UserController: success
        UserController -->> Registered User: success
        Registered User->> UserController: update(password)
        UserController->> Database: save the reset action
        Database-->>UserController: success
        UserController -->> Registered User: success

    else failure
        Database-->>-UserController: failure
        UserController-->>-Registered User: failure
    end    
    Deactivate Registered User

```

## Like Post

```mermaid
sequenceDiagram
    Registered User->>+ContentController: getPost(post_id)
    ContentController->>+ Database: get post
    Activate Registered User
    alt saving is successful
        Database-->>ContentController: Post
        ContentController-->>Registered User: Post
        Registered User->>ContentController: likePost(post)
        ContentController->>+ Database: save like action into database
        Database-->>ContentController: success
        ContentController-->>Registered User: success
    else failure
        Database-->>-ContentController: failure
        ContentController-->>-Registered User: failure
    end
    Deactivate Registered User
```

## Follow User

```mermaid
sequenceDiagram
    Registered User->>+ ProfileController: getProfile(username)
    ProfileController->>+ Database: get profile
    Activate Registered User
    alt user followed successfully
        Database-->>ProfileController: Profile
        ProfileController -->> Registered User: Profile
        Registered User->> ProfileController: followUser(profile)
        ProfileController->>+ Database: save the follow action

        Database-->>ProfileController: success
        ProfileController -->> Registered User: success
    else failure
        Database-->>-ProfileController: failure
        ProfileController-->>-Registered User: failure
    end

    Deactivate Registered User

```

## Update Profile

```mermaid
sequenceDiagram
    Registered User->>+ ProfileController: getProfile(username)
    ProfileController->>+ Database: get profile
    Activate Registered User
    alt profile updated successfully
        Database-->>ProfileController: Profile
        ProfileController -->> Registered User: Profile
        Registered User->> ProfileController: update(profile)
        ProfileController->>+ Database: save the new profile action

        Database-->>ProfileController: success
        ProfileController -->> Registered User: success
    else failure
        Database-->>-ProfileController: failure
        ProfileController-->>-Registered User: failure
    end

    Deactivate Registered User

```
