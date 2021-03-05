Welcome to the **Konnection** API Documentation home page! Listed below are quick links to access the documentation to all of the API endpoints used throughout the Konnection application. 

## Author API
API endpoints used to handle authors account and authors' profile on the Konnection site.

**⚠️Note:** Please reference to this instruction page for creating a [[superuser | Author API Documentation#Creating a superuser]].
1. [[Get an author profile | Author API Documentation#1getting-an-author-profile]] **(GET)**: `/service/author/{id}/`<br>
2. [[Get logged in author profile | Author API Documentation#2getting-logged-in-author-profile]] **(GET)**: `/service/author/auth/`<br>
3. [[Create an account | Author API Documentation#3creating-an-author]] **(POST)**:`/service/author/create/` <br>
4. [[Authenticated an author | Author API Documentation#4authenticating-an-author]] **(POST)**: `/service/author/auth/`<br>
5. [[Update logged in author profile | Author API Documentation#5updating-an-author-profile]] **(PUT)**: `/service/author/{id}/`<br>

## Follower API
API endpoints used to handle followers on the Konnection site.

1. [[Get an author Follower list | Followers API Documentation#1author-followers-list]] **(GET)**: `/service/author/{author_id}/followers`<br>
2. [[Check if B follow A | Followers API Documentation#2checking-if-b-follow-a]] **(GET)**: `/service/author/{authorA_id}/followers/{authorB_id}`<br>
3. [[B follow A | Followers API Documentation#3b-follow-a]] **(PUT)**: `/service/author/{authorA_id}/followers/{authorB_id}`<br>

Follower list (GET): http://127.0.0.1:8000/service/author/{replace_me_author_id}/followers

Check if B follow A (GET):

http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}

B follow A (PUT):

http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}

B unfollow A (DELETE):

http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}


