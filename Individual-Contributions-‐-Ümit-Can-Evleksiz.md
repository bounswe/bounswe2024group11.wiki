### Ümit Can Evleksiz

#### Responsibilities

- FE feature development: Authentication,  Quiz, Forum, Leaderboard
- Deployment of FE application
- Ensuring Code Quality and Best Practices on FE: Schema Validation, Correct type usage, API contract, state management
- API Contract Development (Request - Response Schemas)
- FE App User Experience & User Interface Design
- Enforcement of WCAG, WAI-ARIA and SVG Standards on the FE app.

#### Main Contributions

- Defining and describing the boundaries of the standards we will adhere to implement frontend code.
- API Contract for Quiz and Forum Domains.
- Refactoring & Refining Auth logic on FE.
- Quiz Feature FE implementation.
- Forum Feature FE implementation.
- Describing Schema Validation and Data Fetching Standards for FE.
- Deployment (Dockerfile) for FE code. 
- Quiz - Forum Connection (Relevant Quiz and Relevant Quiz Option) FE and BE implementation.

#### API Contributions

Created initial quiz and forum schemas. Upon the implementation of backend, refined them over time as we added new features.

- Quiz Schema

>Forum.schema.ts

```ts
const quizTagSchema = object({
    name: string(),
    linked_data_id: string(),
    description: string(),
});

export type QuizTag = InferInput<typeof quizTagSchema>;

const ratingSchema = object({
    score: nullable(number()),
    count: number(),
});

export const quizQuestionSchema = object({
    id: number(),
    question_text: string(),
    choices: array(
        object({
            id: number(),
            is_correct: boolean(),
            choice_text: string(),
        }),
    ),
    hints: nullable(
        array(
            object({
                id: number(),
                text: string(),
                type: string(),
            }),
        ),
    ),
});

export type QuizQuestion = InferInput<typeof quizQuestionSchema>;

export const questionsSchema = array(quizQuestionSchema);
export const quizOverviewSchema = object({
    id: number(),
    title: string(),
    description: string(),
    author: object({
        full_name: string(),
        username: string(),
        avatar: string(),
        id: number(),
        email: string(),
    }),
    created_at: string(),
    tags: array(quizTagSchema),
    type: number(),
    num_taken: number(),
    is_my_quiz: boolean(),
    is_taken: boolean(),
    questions: questionsSchema,
    //question_count: nullable(number()),
    rating: ratingSchema,
    difficulty: number(),
});

export const quizAnswerSchema = object({
    question: number(),
    answer: number(),
    is_hint_used: boolean(),
});

export const quizAnswersSchema = array(quizAnswerSchema);

export type QuizAnswer = InferInput<typeof quizAnswerSchema>;

export const completedQuizSchema = object({
    quiz: number(),
    answers: quizAnswersSchema,
});

export const quizDetailsSchema = object({
    ...quizOverviewSchema.entries,
    questions: questionsSchema,
});

export type Quiz = InferInput<typeof quizSchema>;

export const quizSchema = object({
    id: number(),
    title: string(),
    description: string(),
    author: object({
        full_name: string(),
        username: string(),
        avatar: string(),
        id: number(),
        email: string(),
    }),
    created_at: string(),
    tags: array(
        object({
            name: string(),
            linked_data_id: string(),
            description: string(),
        }),
    ),
    type: number(),
    num_taken: number(),
    is_my_quiz: boolean(),
    is_taken: boolean(),
    questions: array(
        object({
            id: number(),
            question_text: string(),
            choices: array(
                object({
                    id: number(),
                    is_correct: boolean(),
                    choice_text: string(),
                }),
            ),
            hints: optional(
                array(
                    object({
                        id: number(),
                        type: string(),
                        text: string(),
                    }),
                ),
            ),
        }),
    ),
    //question_count: nullable(number()),
    difficulty: number(),
    rating: object({
        score: nullable(number()),
        count: number(),
    }),
});

export type CompletedQuiz = InferInput<typeof completedQuizSchema>;
export type QuizOverview = InferInput<typeof quizOverviewSchema>;
export type QuizDetails = InferInput<typeof quizDetailsSchema>;

```

- Forum Schema

>Forum.schema.ts

```ts


const tagSchema = object({
    name: string(),
    linked_data_id: string(),
    description: string(),
});

export const answerSchema = object({
    id: number(),
    answer: string(),
    author: authorSchema,
    created_at: string(),
    is_upvoted: nullable(number()),
    is_downvoted: nullable(number()),
    upvotes_count: nullable(number()),
    downvotes_count: nullable(number()),
    forum_question: nullable(number()),
});

export const forumQuestionSchema = object({
    id: number(),
    title: string(),
    question: string(),
    tags: array(tagSchema),
    author: authorSchema,
    created_at: string(),
    answers_count: number(),
    is_bookmarked: nullable(number()),
    is_upvoted: nullable(number()),
    is_downvoted: nullable(number()),
    upvotes_count: number(),
    downvotes_count: number(),
    answers: array(answerSchema),
    is_my_forum_question: boolean(),
    quiz_question: nullable(quizQuestionSchema),
    quiz_question_type: nullable(number()),
});

export const forumSchema = object({
    count: number(),
    next: nullable(string()),
    previous: nullable(string()),
    results: array(forumQuestionSchema),
});

export const forumBookmarkSchema = object({
    id: number(),
    user: number(),
    forum_question: number(),
    created_at: string(), // ISO date string
});

export const forumUpvoteSchema = object({
    id: number(),
    user: number(),
    forum_question: number(),
    created_at: string(), // ISO date string
});

export const forumDownvoteSchema = object({
    id: number(),
    user: number(),
    forum_question: number(),
    created_at: string(), // ISO date string
});

export const forumAnswerSchema = object({
    answer: string(),
});

export const forumAnswerUpvoteSchema = object({
    id: number(),
    user: number(),
    forum_answer: number(),
    created_at: string(), // ISO date string
});

export const forumAnswerDownvoteSchema = object({
    id: number(),
    user: number(),
    forum_answer: number(),
    created_at: string(), // ISO date string
});

const wordSchema = object({
    id: string(),
    description: string(),
});

export const dictionarySchema = object({
    NOUN: undefinedable(array(wordSchema)),
    VERB: undefinedable(array(wordSchema)),
    ADJ: undefinedable(array(wordSchema)),
    ADV: undefinedable(array(wordSchema)),
});

```

#### Code Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|:-----------|:-----------|:--------------------|
|Schema Validation | Developed schemas and tested the API responses with them | [#23](https://github.com/bounswe/bounswe2024group11/) [#24](https://github.com/bounswe/bounswe2024group11/)

#### Management Related Significant Issues

|Issue Title|Description|Issue and/or PR Link|
|:-----------|:-----------|:--------------------|
|Schema Validation | Developed schemas and tested the API responses with them | [#23](https://github.com/bounswe/bounswe2024group11/) [#24](https://github.com/bounswe/bounswe2024group11/)

#### PRs

|PR | Summary |
|---|---------|
|[#12](https://github.com/bounswe/bounswe2024group11/) | The quiz card component had conflicts with the demo component Hasan Kerem had made. The conflict was resolved by only accepting my branch because it is the source of truth for code responsible for design |

#### Additional

- I expanded my responsibilities to include server-side development, particularly focusing on designing and implementing request-response schemas for specific endpoints. Recognizing the inefficiencies of strictly separating client and server roles, I adopted an end-to-end ownership approach for the Forum and Quiz features. This involved working across the entire stack, ensuring seamless integration and functionality. My work encompassed:

  - Client-side development: Building and refining components and application logic.
  - Server-side enhancements: Adjusting and optimizing backend logic and schemas to align with frontend needs.
  - System integrity: Testing and debugging across both domains to ensure a smooth, cohesive user experience.

- I prioritized the enforcement of W3C standards, including WCAG, WAI-ARIA, and SVG accessibility guidelines, to ensure inclusive and user-friendly interfaces. I conducted comprehensive reviews of code written by Hasan Kerem, focusing on:

  - Accessibility: Ensuring adherence to WCAG and ARIA standards for improved usability.
  - Visual Design: Enhancing aesthetic appeal without compromising usability.
  - Best Practices: Aligning with modern accessibility standards and design principles for robust, future-proof solutions.

---
