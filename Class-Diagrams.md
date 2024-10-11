# Description

```mermaid
classDiagram
    class Model{
        
    }
    
    class ModelSerializer{
        
    }
    class ModelViewset{
        
    }
    class User{
        -userController: UserController
        -username: String
        -password: String
    }
    
    %% write all controller functions
    class UserController{
        +create() User
        +all(): List(User)
    }
    User "M" o-- "1" UserController : controls
    
    class UserAuthenticationSerializer{
        model: User
        fields: all
    }
    class UserInfoSerializer{
        model: User
        exclude: password
    }
    User "1" *-- "1" UserInfoSerializer : serializes
    User "1" *-- "1" UserAuthenticationSerializer : serializes
    
    class UserAuthenticationViewset{
        queryset: List(User)
        serializer_class: UserInfoSerializer
    }
    class UserInfoViewset{
        queryset: List(User)
        serializer_class: UserAuthenticationSerializer
    }
    UserInfoSerializer "1" o-- "1" UserInfoViewset : uses
    UserAuthenticationSerializer "1" o-- "1" UserAuthenticationViewset : uses
    
    
    class Quiz{
        quiz_id: String
        creator_id: String
        title: String
        question_list: List(question_id)
        quiz_tag_id: String
        quiz_tag_name: String
    }
    %% write all controller functions
    class QuizController{
        +create() Quiz
        +all(): List(Quiz)
    }
    Quiz "M" o-- "1" QuizController : controls

    class QuizSerializer{
        model: Quiz
        fields: all
    }
    Quiz "1" *-- "1" QuizSerializer : serializes
    
    class QuizViewset{
        queryset: List(Quiz)
        serializer_class: QuizSerializer
    }
    QuizSerializer "1" o-- "1" QuizViewset : uses
    
    class QuizQuestion{
        question_id: String
        question: String    
        answer: String
        choices: List(String)
    }
    class QuizQuestionController{
        +create() QuizQuestion
        +all(): List(QuizQuestion)
    }
    QuizQuestion "M" o-- "1" QuizQuestionController : controls
    QuizQuestion "M" *-- "1" Quiz : has
    
    class QuizQuestionSerializer{
        model: QuizQuestion
        fields: all
    }
    QuizQuestion "1" *-- "1" QuizQuestionSerializer : serializes
    
    class QuizQuestionViewset{
        queryset: List(QuizQuestion)
        serializer_class: QuizQuestionSerializer
    }
    QuizQuestionSerializer "1" o-- "1" QuizQuestionViewset : uses

    

    
        
    class ForumQuestion{
        forumQuestion_id: String
        user_id: String
        content: String
        upVoteNumber: Integer
        downVoteNumber: Integer
        answer_list:List(forumAnswer_id)
    }
    class ForumQuestionController{
        +create() ForumQuestion
        +all(): List(ForumQuestion)
    }
    
     ForumQuestion "M" o-- "1" ForumQuestionController : controls
    
    class ForumAnswer{
        forumAnswer_id: String
        user_id: String
        upVoteNumber: Integer
        downVoteNumber: Integer
    }
    class ForumAnswerController{
        +create() ForumAnswer
        +all(): List(ForumAnswer)
    }
        
    ForumAnswer "M" o-- "1" ForumAnswerController : controls
    ForumQuestion "M" *-- "0" ForumAnswer : has
        
    class UserBookmarkedPosts {
        user_id : String
        forumQuestion_id : String
    }
    class UserBookmarkedPostsController{
        +create() UserBookmarkedPosts
        +all(): List(UserBookmarkedPosts)
    }
        UserBookmarkedPosts "M" o-- "1" UserBookmarkedPostsController : controls
    User "1" *-- "M" UserBookmarkedPosts : has
    ForumQuestion  "1" *-- "M" UserBookmarkedPosts : has

    

```

