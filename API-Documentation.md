Welcome to the **Konnection** API Documentation home page! Listed below are quick links to access the documentation to all of the API endpoints used throughout the Konnection application. 

## Author API
API endpoints used to handle authors account and authors' profile on the Konnection site.

**⚠️Note:** Please reference to this instruction page for creating a [[superuser | Author API Documentation#Create a superuser]].
1. [[Get an author profile | Author API Documentation#1get-an-author-profile]] **(GET)**: `/api/author/{id}/`<br>
2. [[Get logged in author profile | Author API Documentation#2get-logged-in-author-profile]] **(GET)**: `/api/author/me/`<br>
3. [[Create an account | Author API Documentation#3create-an-author]] **(POST)**:`/api/author/create/` <br>
4. [[Authenticate an author | Author API Documentation#4authenticate-an-author]] **(POST)**: `/api/author/auth/`<br>
5. [[Update logged in author profile | Author API Documentation#5update-an-author-profile]] **(PUT)**: `/api/author/{id}/`<br>
6. [[Get all local authors | Author API Documentation#6get-all-authors]] **(GET)**: `/api/authors/`<br>
7. [[Get all local and remote authors | Author API Documentation#7get-all-authors-local-and-remote]] **(GET)**: `/api/all-authors/`<br>

## Follower API
API endpoints used to handle followers on the Konnection site.

1. [[Get an author Follower list | Followers API Documentation#1author-followers-list]] **(GET)**: `/api/author/{author_id}/followers`<br>
2. [[Check if B follow A | Followers API Documentation#2checking-if-b-follow-a]] **(GET)**: `/api/author/{authorA_id}/followers/{authorB_id}`<br>
3. [[B follow A | Followers API Documentation#3b-follow-a]] **(PUT)**: `/api/author/{authorA_id}/followers/{authorB_id}/`<br>
4. [[B unfollow A | Followers API Documentation#4b-unfollow-a]] **(DELETE)**: `/api/author/{authorA_id}/followers/{authorB_id}`<br>

## Post API
1. [[Getting a list of posts of an author | Post API Documentation#1-getting-a-list-of-posts-of-an-author]] **(GET)**: `/api/author/{author_id}/posts/`<br>
2. [[Creating a new post | Post API Documentation#2-creating-a-new-post]] **(POST)**: `/api/author/{author_id}/posts/`<br>
3. [[Getting a specific public post of an author| Post API Documentation#3-getting-a-specific-public-post-of-an-author]] **(GET)**: `/api/author/{author_id}/posts/{post_id}`<br>
4. [[Updating a post| Post API Documentation#4updating-a-post]] **(POST)**: `/api/author/{author_id}/posts/{post_id}/`<br>
5. [[Removing a post| Post API Documentation#5removing-a-post]] **(DELETE)**: `/api/author/{author_id}/posts/{post_id}`<br>
6. [[Create a post with that post_id| Post API Documentation#6create-a-post-with-a-specific-id]] **(PUT)**: `/api/author/{author_id}/posts/{post_id}/`<br>

## Inbox API
1. [[Get a list of posts sent to an author | Inbox API Documentation#1-get-a-list-of-posts-sent-to-an-author]] **(GET)**: `/api/author/{author_id}/inbox/`<br>
2. [[Send a post | Inbox API Documentation#2-send-a-post]] **(POST)**: `/api/author/{author_id}/inbox/`<br>
3. [[Send a like | Inbox API Documentation#3-send-a-like]] **(POST)**: `/api/author/{author_id}/inbox/`<br>
4. [[Empties the Inbox | Inbox API Documentation#4-empties-the-inbox]] **(DELETE)**: `/api/author/{author_id}/inbox/`<br>

## Share API 
1. [[Share a Post to your friends | Share API Documentation#1sharing-a-post-to-your-friends.]] **(POST)**: `/api/author/{id}/posts/{post_id}/share/`<br>

## Comments API
1. [[Get a list of comments made by author and current user | Comments API Endpoint#1-getting-a-list-of-comments]] **(GET)**: `/api/author/{author_id}/posts/{post_id}/comments/`<br>
2. [[Create a comment | Comments-API-Endpoint#2-create-a-comment]] **(POST)**: `/api/author/{author_id}/posts/{post_id}/comments/`<br>
3. [[Create Remote Comment (Konnection Team Only) | Comments-API-Endpoint#3-create-a-remote-comment-konnection-team-only]] **(POST)**: `/api/author/<post_owner_id>/posts/<post_id>/create_remote_comments/`
4. [[Get Remote Comments (Konnection Team Only) | Comments-API-Endpoint#4-getting-a-list-of-comments-for-a-remote-post-konnection-team-only]]  **(POST)**: `/api/author/<post_owner_id>/posts/<post_id>/get_remote_comments/`

## Likes API
1. [[Likes for a post| Likes API Documentation#1-list-likes-for-a-post]] **(GET)**: `/api/author/{author_id}/posts/{post_id}/likes/`<br>
2. [[Likes for a comment| Likes API Documentation#2-list-likes-for-a-comment]] **(GET)**: `/api/author/{author_id}/posts/{post_id}/comments/{comment_id}/likes/`<br>
3. [[Liked by an author| Likes API Documentation#3-list-liked-for-an-author]] **(GET)**: `/api/author/{author_id}/liked/`<br>
4. [[Send a like (under inbox)| Inbox API Documentation#3-send-a-like]] **(POST)**: `/api/author/{author_id}/inbox/`<br>
