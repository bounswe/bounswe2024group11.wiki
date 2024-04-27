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

    SearchEngine ->> SearchEngine : updateSearchHistory(WikiData_Entity)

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

    SearchEngine ->> SearchEngine : weight(post_list, weights)

    SearchEngine ->> RegisteredUser : filter(post_list, filter)
    Deactivate SearchEngine
    Deactivate RegisteredUser

```

## Bookmark Post

```mermaid
sequenceDiagram
    Registered User->>+ContentController: bookmarkPost(user)
    Activate Registered User
    ContentController->>+ Database: save bookmark action into database
    alt saving is successful
        Database-->>ContentController: success
        ContentController-->>Registered User: success
    else 
        Database-->>-ContentController: failure
        ContentController-->>-Registered User: failure
    end
    Deactivate Registered User
```

## Block User

```mermaid
sequenceDiagram
    Registered User->>+ UserController: blockUser(username)
    Activate Registered User
    UserController->>+ Database: save the block action
    alt user blocked successfully
        Database-->>UserController: success
        UserController -->> Registered User: success
        Database-->>-UserController: failure
        UserController-->>-Registered User: failure
    end

    Deactivate Registered User

```



## Comment 

```mermaid
sequenceDiagram
    Registered User->>+ContentController: addComment(comment: String,post_id: int, username: String)
    ContentController->>+ Database: save comment into database
    alt saving is successful
        Database-->>ContentController: success
        ContentController-->>Registered User: success
    else 
        Database-->>-ContentController: failure
        ContentController-->>-Registered User: failure
    end
```

## Like Post

```mermaid
sequenceDiagram
    Registered User->>+ContentController: likePost(user)
    Activate Registered User
    ContentController->>+ Database: save like action into database
    alt saving is successful
        Database-->>ContentController: success
        ContentController-->>Registered User: success
    else 
        Database-->>-ContentController: failure
        ContentController-->>-Registered User: failure
    end
    Deactivate Registered User
```

## Follow User

```mermaid
sequenceDiagram
    Registered User->>+ UserController: followUser(username)
    Activate Registered User
    UserController->>+ Database: save the follow action
    alt user followed successfully
        Database-->>UserController: success
        UserController -->> Registered User: success
        Database-->>-UserController: failure
        UserController-->>-Registered User: failure
    end

    Deactivate Registered User

```

## Create Post

```mermaid
sequenceDiagram
    Registered User->>+ContentController: create(text: String, author: RegisteredUser, title: String, image: Image)
    Activate Registered User
    ContentController->>+ Database: save create action into database
    alt saving is successful
        Database-->>ContentController: success
        ContentController-->>Registered User: success
    else 
        Database-->>-ContentController: failure
        ContentController-->>-Registered User: failure
    end
    Deactivate Registered User
```

## Update Profile

```mermaid
sequenceDiagram
    Registered User->>+ ProfileController: update(profile)
    Activate Registered User
    ProfileController->>+ Database: save the new profile action
    alt profile updated successfully
        Database-->>ProfileController: success
        ProfileController -->> Registered User: success
        Database-->>-ProfileController: failure
        ProfileController-->>-Registered User: failure
    end

    Deactivate Registered User

```