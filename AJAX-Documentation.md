We make AJAX calls to our backend for any CRUD operations that are needed to support this application. We use the Axios library (fetch wrapper) to make the API calls to return data from the backend that we can manipulate in the frontend and send back to save to our database.

The [ApiUtils.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js) file is the main file that holds all our AJAX calls with some other calls sprinkled throughout our application if they are only used for one specific use case. The functions in this file is called throughout our app so that we can reuse these calls and save them all in one centralized location.

From top to bottom in the file, 
- [Get User By ID](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L14)
- [Get the current user](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L29)
- [Check if Author B is following Author A](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L44)
- [Check if a local author is following a remote author](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L71)
- [Send friend/follow request by B to A](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L104)
- [Get all followers given user ID](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L133)
- [Unfollow user A by B](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L150)
- [Get Inbox Posts](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L180)
- [Get all friends for given author ID](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L198)
- [Get a specific author post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L215)
- [Delete a post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L229)
- [Get all local and remote authors](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L246)
- [Like a comment](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L260)
- [Like a post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L290)
- [Get comments](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L325)
- [Create a comment](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L373)
- [Get liked by given author ID](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L435)
- [Get likes for post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L477)
- [Get likes for comment](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js#L519)


In [MyFeed.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js),
- [Get all my posts](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L23)
- [Get Inbox items](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L41)
- [Delete post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L78)
- [Fetch GitHub activity](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L100)

In [PublicFeed.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/PublicFeedPage.js)
- [Get all public posts](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/PublicFeedPage.js#L14)
- [Delete post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/PublicFeedPage.js#L24)

In [CreatePostPage.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Post/CreatePostPage.js)
- [Create Post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Post/CreatePostPage.js#L24)

In [EditPostPage.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Post/EditPostPage.js)
- [Edit Post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Post/EditPostPage.js#L50)

In [PostComponent.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Post/PostComponent.js)
- [Share post with other authors](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Post/PostComponent.js#L101)

In [EditProfileModal.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Profile/EditProfileModal.js#)
- [Edit Author Profile](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Profile/EditProfileModal.js#L44)

In [LoginPage.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/SignupLogin/LoginPage.js)
- [Log Author into app](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/SignupLogin/LoginPage.js#L105)

In [SignupPage.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/SignupLogin/SignupPage.js)
- [Create new author i.e sign up](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/SignupLogin/SignupPage.js#L70)

