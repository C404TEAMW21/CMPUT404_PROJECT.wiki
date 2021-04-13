We make AJAX calls to our backend for any CRUD operations that are needed to support this application. We use the Axios library (fetch wrapper) to make the API calls to return data that we can manipulate in the frontend.

The [ApiUtils.js](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/ApiUtils.js) file is the main file that holds all our AJAX calls with some sprinkled throughout our application.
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


In MyFeed.js,
- [Get all my posts](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L23)
- [Get Inbox items](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L41)
- [Delete post](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L78)
- [Fetch GitHub activity](https://github.com/C404TEAMW21/CMPUT404_PROJECT/blob/main/client/src/components/Feeds/MyFeedPage.js#L100)


