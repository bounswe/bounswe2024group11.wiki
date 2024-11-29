### Muhammet Emin Çiftçi

#### Responsibilities

- I have been working as a back-end team member since the beginning of our project. I am still a back-end team member.
- I have a non-official project manager title, but of course we are doing our development as a team. Like everyone, I just try to organize our over all work. 
- I have contributed to the communication between mobile and back-end teams by working with mobile team for the integration.  

#### Main Contributions

- As a back-end team member, I implemented several endpoints for our API, which are upvote/downvote endpoints for forum questions and semantic search mechanism.
- As a back-end team member, I communicated with the mobile team to help them integrate with the back-end endpoints understand the API.
- As a team member, I documented many wiki pages for our convenience and lab tasks including meeting notes, standards documentation, user stories etc.

#### API Contributions
- I have implemented the upvote and downvote endpoint in forum questions. Our forum questions have many fields that can be filled by the creator of the forum question and also by other users. The interactive features that enable other users to interact with the forum questions include upvoting and downvoting. Upvoting and downvoting are correlated to each other, meaning when one is active, the other one becomes deactivated. One user only upvotes or downvotes any forum post(question). Also, users can take back their upvote or downvote and become neutral to that forum post. These two endpoints are separated from each other so that in our database, they are easy to fetch. 
- **Model** implementation for the upvote and downvote endpoints:
```
class ForumAnswerUpvote(models.Model):
    user = models.ForeignKey(CustomUser, on_delete=models.CASCADE)
    forum_answer = models.ForeignKey(ForumAnswer, on_delete=models.CASCADE, related_name='upvotes')
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = ("user", "forum_answer")
        ordering = ["-created_at"]

    def save(self, *args, **kwargs):
        ForumAnswerDownvote.objects.filter(user=self.user, forum_answer=self.forum_answer).delete()
        super().save(*args, **kwargs)

    def __str__(self):
        return f"{self.user} upvoted {self.forum_answer}"
    
class ForumAnswerDownvote(models.Model):
    user = models.ForeignKey(CustomUser, on_delete=models.CASCADE)
    forum_answer = models.ForeignKey(ForumAnswer, on_delete=models.CASCADE, related_name='downvotes')
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = ("user", "forum_answer")
        ordering = ["-created_at"]

    def save(self, *args, **kwargs):
        ForumAnswerUpvote.objects.filter(user=self.user, forum_answer=self.forum_answer).delete()
        super().save(*args, **kwargs)

    def __str__(self):
        return f"{self.user} downvoted {self.forum_answer}"
```

- **Model ViewSet** implementation of upvote and downvote endpoints:
```
class ForumUpvoteViewSet(viewsets.ModelViewSet):
    queryset = ForumUpvote.objects.all()
    serializer_class = ForumUpvoteSerializer
    permission_classes = [permissions.IsAuthenticated]

    def perform_create(self, serializer):
        serializer.save(user=self.request.user)

    def get_queryset(self):
        # Allow users to see only their own upvotes
        return self.queryset.filter(user=self.request.user)
    
class ForumDownvoteViewSet(viewsets.ModelViewSet):
    queryset = ForumDownvote.objects.all()
    serializer_class = ForumDownvoteSerializer
    permission_classes = [permissions.IsAuthenticated]

    def perform_create(self, serializer):
        serializer.save(user=self.request.user)

    def get_queryset(self):
        # Allow users to see only their own downvotes
        return self.queryset.filter(user=self.request.user)
```

- **Serializer** implementation of upvote and downvote endpoints:
```
class ForumUpvoteSerializer(serializers.ModelSerializer):
    class Meta:
        model = ForumUpvote
        fields = ("id", "user", "forum_question", "created_at")
        read_only_fields = ("id", "user", "created_at")

    def validate(self, attrs):
        user = self.context["request"].user
        forum_question = attrs["forum_question"]

        if ForumUpvote.objects.filter(user=user, forum_question=forum_question).exists():
            raise serializers.ValidationError("You have already upvoted this forum question.")

        return attrs
    

class ForumDownvoteSerializer(serializers.ModelSerializer):
    class Meta:
        model = ForumDownvote
        fields = ("id", "user", "forum_question", "created_at")
        read_only_fields = ("id", "user", "created_at")

    def validate(self, attrs):
        user = self.context["request"].user
        forum_question = attrs["forum_question"]

        if ForumDownvote.objects.filter(user=user, forum_question=forum_question).exists():
            raise serializers.ValidationError("You have already downvoted this forum question.")

        return attrs
```
- **Unit Test** implementation of upvote and downvote endpoints:
```
class ForumUpvoteAPITest(ForumSetup):

    def test_create_forum_upvote(self):
        question_response = self.client.get(reverse("forum-question-detail", args=[self.forum_question.id]))
        upvotes_count = question_response.data['upvotes_count']
        """Test creating a forum vote"""
        # Send POST request to create a new vote
        response = self.client.post(reverse('forum-upvote-list'), self.data, format='json')
        # Assertions
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertTrue(ForumUpvote.objects.filter(user=self.user, forum_question=self.forum_question).exists())
        self.assertIn("id", response.data)
        self.assertIn("user", response.data)
        self.assertIn("forum_question", response.data)
        response = self.client.get(reverse("forum-question-detail", args=[self.forum_question.id]))
        self.assertEqual(upvotes_count + 1, response.data['upvotes_count'])

    def test_delete_forum_upvote(self):
        """Test deleting a forum vote"""
        # Create a vote to delete
        self.client.post(reverse('forum-upvote-list'), self.data, format='json')
        response = self.client.get(reverse("forum-question-detail", args=[self.forum_question.id]))
        upvotes_count = response.data['upvotes_count']
        forum_vote = ForumUpvote.objects.get(user=self.user, forum_question=self.forum_question)

        # Send DELETE request to remove the vote
        response = self.client.delete(reverse('forum-upvote-detail', args=[forum_vote.id]))

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_204_NO_CONTENT)
        self.assertFalse(ForumUpvote.objects.filter(id=forum_vote.id).exists())

        response = self.client.get(reverse("forum-question-detail", args=[self.forum_question.id]))
        self.assertEqual(response.data['upvotes_count'], upvotes_count - 1)


    def test_cannot_upvote_same_forum_question_twice(self):
        """Test that the same forum question cannot be voted twice"""
        # Create the first vote
        self.client.post(reverse('forum-upvote-list'), self.data, format='json')

        # Attempt to create a duplicate vote
        response = self.client.post(reverse('forum-upvote-list'), self.data, format='json')

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
        self.assertEqual(
            ForumUpvote.objects.filter(user=self.user, forum_question=self.forum_question).count(),
            1  # Ensure only one vote exists
        )

    def test_cannot_delete_other_users_upvote(self):
        """Test that a user cannot delete another user's vote"""
        # Create another user and their vote
        other_user = User.objects.create_user(
            username="otheruser",
            password="otherpassword",
            email="otheruser@example.com",
            full_name="Other User"
        )
        other_vote = ForumUpvote.objects.create(user=other_user, forum_question=self.forum_question)

        # Attempt to delete the other user's vote
        response = self.client.delete(reverse('forum-upvote-detail', args=[other_vote.id]))

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_404_NOT_FOUND)
        self.assertTrue(ForumUpvote.objects.filter(id=other_vote.id).exists())

    def test_get_list_upvote_pagination(self):
        """Test that the upvotes are paginated"""
        # Create 15 upvotes
        # for _ in range(15):
        ForumUpvote.objects.create(user=self.user, forum_question=self.forum_question)

        # Send GET request to retrieve the upvotes
        response = self.client.get(reverse('forum-upvote-list'))

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertIn("count", response.data)
        self.assertIn("next", response.data)
        self.assertIn("previous", response.data)
        self.assertIn("results", response.data)
        self.assertIn("id", response.data['results'][0])
        self.assertIn("user", response.data['results'][0])
        self.assertIn("forum_question", response.data['results'][0])
        self.assertIn("created_at", response.data['results'][0])


class ForumDownvoteAPITest(ForumSetup):

    def test_create_forum_downvote(self):
        """Test creating a forum downvote"""
        # Send POST request to create a new downvote
        response = self.client.post(reverse('forum-downvote-list'), self.data, format='json')

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertTrue(ForumDownvote.objects.filter(user=self.user, forum_question=self.forum_question).exists())
        self.assertIn("id", response.data)
        self.assertIn("user", response.data)
        self.assertIn("forum_question", response.data)

    def test_delete_forum_downvote(self):
        """Test deleting a forum downvote"""
        # Create a downvote to delete
        self.client.post(reverse('forum-downvote-list'), self.data, format='json')
        forum_vote = ForumDownvote.objects.get(user=self.user, forum_question=self.forum_question)

        # Send DELETE request to remove the downvote
        response = self.client.delete(reverse('forum-downvote-detail', args=[forum_vote.id]))

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_204_NO_CONTENT)
        self.assertFalse(ForumDownvote.objects.filter(id=forum_vote.id).exists())

    def test_cannot_downvote_same_forum_question_twice(self):
        """Test that the same forum question cannot be downvoted twice"""
        # Create the first downvote
        self.client.post(reverse('forum-downvote-list'), self.data, format='json')

        # Attempt to create a duplicate downvote
        response = self.client.post(reverse('forum-downvote-list'), self.data, format='json')

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
        self.assertEqual(
            ForumDownvote.objects.filter(user=self.user, forum_question=self.forum_question).count(),
            1  # Ensure only one downvote exists
        )

    def test_cannot_delete_other_users_downvote(self):
        """Test that a user cannot delete another user's vote"""
        # Create another user and their vote
        other_user = User.objects.create_user(
            username="otheruser",
            password="otherpassword",
            email="otheruser@example.com",
            full_name="Other User"
        )
        other_vote = ForumDownvote.objects.create(user=other_user, forum_question=self.forum_question)

        # Attempt to delete the other user's vote
        response = self.client.delete(reverse('forum-downvote-detail', args=[other_vote.id]))

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_404_NOT_FOUND)
        self.assertTrue(ForumDownvote.objects.filter(id=other_vote.id).exists())

    def test_get_list_downvote_pagination(self):
        """Test that the upvotes are paginated"""
        # Create 15 upvotes
        # for _ in range(15):
        ForumDownvote.objects.create(user=self.user, forum_question=self.forum_question)

        # Send GET request to retrieve the upvotes
        response = self.client.get(reverse('forum-downvote-list'))

        # Assertions
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertIn("count", response.data)
        self.assertIn("next", response.data)
        self.assertIn("previous", response.data)
        self.assertIn("results", response.data)
        self.assertIn("id", response.data['results'][0])
        self.assertIn("user", response.data['results'][0])
        self.assertIn("forum_question", response.data['results'][0])
        self.assertIn("created_at", response.data['results'][0])
```

- I have implemented the semantic search mechanism for forum and quiz search.
- Implementation of the **Logic** of semantic search:
```
def get_ids(word_id):
    return_array = [word_id]

    url = 'https://babelnet.io/v9/getOutgoingEdges'
    params = {
        'id': word_id,
        'key': api_key,
    }
    response = requests.get(url, params=params)
    if response.status_code != 200:
        raise Exception(f"Error fetching from BabelNet API. Status code: {response.status_code}")
    
    data = response.json()
    for value in data:
        if value.get("language") == "EN" or value.get("language") == "TR":
            # if value.get("pointer").get("shortName") != "related":
            #     return_array.append(value.get("target"))
            return_array.append(value.get("target"))    
    
    return return_array
```
- **Model ViewSet** implementation of semantic search for forum:
```
class ForumSemanticSearchView(ListAPIView):
    queryset = ForumQuestion.objects.all().order_by('-created_at')
    serializer_class = ForumQuestionSerializer
    pagination_class = ForumQuestionPagination
    
    def get_queryset(self):
        word_id = self.request.query_params.get('id')
        if not word_id:
            raise ValueError('Parameter "id" is required.')
        linked_data_ids = get_ids(word_id)  # Make sure this function exists
        return self.queryset.filter(tags__linked_data_id__in=linked_data_ids)

    def handle_exception(self, exc):
        if isinstance(exc, ValueError):
            return Response({'error': str(exc)}, status=status.HTTP_400_BAD_REQUEST)
        return super().handle_exception(exc)
```
- **Model ViewSet** implementation of semantic search for quiz:
```
class QuizSemanticSearchView(ListAPIView):
    queryset = Quiz.objects.all().order_by('-created_at')
    serializer_class = QuizSerializer
    pagination_class = QuizPagination

    def get_queryset(self):
        word_id = self.request.query_params.get('id')
        if not word_id:
            raise ValueError('Parameter "id" is required.')
        linked_data_ids = get_ids(word_id)  # Make sure this function exists
        return self.queryset.filter(tags__linked_data_id__in=linked_data_ids)

    def handle_exception(self, exc):
        if isinstance(exc, ValueError):
            return Response({'error': str(exc)}, status=status.HTTP_400_BAD_REQUEST)
        return super().handle_exception(exc)
```

- Example Call for Upvote Endpoint: 
- Example Call for Semantic Search Endpoint:

#### Code Related Significant Issues

| Issue Title | Description | Issue and/or PR Link |
|-----------|-----------|--------------------|
| Implement Upvote and Downvote Functionalities | Implemented Model and Viewset for upvote and downvote forum questions. | [issue](https://github.com/bounswe/bounswe2024group11/issues/640) [PR](https://github.com/bounswe/bounswe2024group11/pull/641) |
| Implement Semantic Search | Implemented semantic search mechanism for forum and quiz search. | [issue](https://github.com/bounswe/bounswe2024group11/issues/657) [PR](https://github.com/bounswe/bounswe2024group11/pull/696) |

#### Management Related Significant Issues

| Issue Title | Description | Issue and/or PR Link |
|-----------|-----------|--------------------|
| Document SVG 2 Standards | Created documentation that summarizes the Scalable Vector Graphics (SVG) 2 standards | [issue](https://github.com/bounswe/bounswe2024group11/issues/600) [wiki](https://github.com/bounswe/bounswe2024group11/wiki/Standards:-SVG-2-Accessibility-Standards)|
| Create a Plan for the Milestone 2 Demo | Created the plan for the Milestone 2 demo, including data population strategy, scenario, etc. | [issue](https://github.com/bounswe/bounswe2024group11/issues/647) [wiki](https://github.com/bounswe/bounswe2024group11/wiki/Milestone-2-Demo-Plan)|
| Document User Stories | Created two user stories | [issue](https://github.com/bounswe/bounswe2024group11/issues/614) [wiki](https://github.com/bounswe/bounswe2024group11/wiki/User-Stories)|

#### PRs

| PR | Summary |
|---|---------|
|[#641](https://github.com/bounswe/bounswe2024group11/pull/641) | API endpoints of forum question upvote and downvote are implemented. Forum question API endpoint has already implemented, therefore this endpoint will be connected to it. The rows that hold the information for upvote and downvote are stored in two different tables in back-end: upvote table and downvote table. Throughout the implementation of these endpoints, there were different suggestions to implement them. In the end, using two different tables was decided on.|
|[#696](https://github.com/bounswe/bounswe2024group11/pull/696) |  API endpoint of semantic search that will be used in forum and quiz is implemented. Forum questions hold tags that will help users to find semantically searched  forum question. Similarly, quizzes also have tags that will direct the users that search for any keyword that semantically related to that tag. This endpoint has not yet integrated into our application, but it is a feature we will provide in the next milestone.|
|[#595](https://github.com/bounswe/bounswe2024group11/pull/595) | The standards we decided on to use on our application are documented in the wiki. The standards includes the followings: WCAG 2.1 Standards, WAI-ARIA 1.2 Standards for Accessibility Compliance, and Scalable Vector Graphics (SVG) 2 standards. This was our lab task. |
|[#635](https://github.com/bounswe/bounswe2024group11/pull/635) | API endpoint for taking a quiz is implemented. Already present quizzes on our database are fetched and users are able to solve them. This was our one of the primary features we promised to provide for our platform's users. |
|[#624](https://github.com/bounswe/bounswe2024group11/pull/624) | API endpoints for quiz and rating a quiz are implemented. Front-end is now able to reach the model defined by the back-end to enable users to create quizzes. This endpoint is strongly co-related to the endpoint mentioned in the previous pull request.|

#### Additional

I have also documented the meeting notes of several meetings we hold, which helped me and my team to track the things we have done and are planning to do. I have also took a part in the integration of our back-end to the mobile part. It made me realize how important is to keep in contact with the other sub-teams. 

---
