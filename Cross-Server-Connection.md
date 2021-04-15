To fulfil the requirement of peer-to-peer related user stories, our team have connected with team 2 and 8. We have also instructed to collaborate with team 6 to work on the peer-to-peer related stories. 

## Connected Teams
**Note**: Please reach out to us for getting the basic authentication credentials. 

### Team 2
**Backend Host**: https://cyver.herokuapp.com/

**Frontend Host**: https://qonnectionz.netlify.app/

### Team 6
**Host**: https://team6-project-socialdistrib.herokuapp.com/

**Documentation** https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki

### Team 8
**Host**: http://yonder.moe/

## Peer-to-Peer Server Connection Design Strategies 
Since most of the endpoint endpoints are safeguarded with basic auth and admin approval, all teams will be creating a universal credential that would work for all Peer-to-Peer server connections. To ensure that we are not exposing any sensitive information to the user, our team has decided to store all of the credentials at the backend server, and cross-server requests will be made through the backend server.


## Meeting Minutes
<details>
<summary>April 12, 2021 - Monday (Team 6)</summary>

- **Location&Time**: Google Hangout call 3:00 PM - 5:00 PM

- **Attendance**: Ian, Kean, Hailan, Monica, Amy, Fraser, Tim, Ryan, Jawad, Mustafa


### Summary
- Final synchronization for remote server functionality

- Discussion on demo strategy, what is required from each team  

</details>

<details>
<summary>April 11, 2021 - Sunday (Team 6)</summary>

- **Location&Time**: Google Hangout call 6:00 PM - 8:00 PM

- **Attendance**: Ian, Kean, Hailan, Monica, Amy, Fraser, Tim, Ryan


### Summary
- Initial testing for Sprint 3 remote server functionality, mainly remote Like and Comment

</details>

<details>
<summary>March 27, 2021 - Saturday (Team 2 & 8)</summary>

- **Location&Time**: Google Hangout call 1:00 PM - 2:30 PM

- **Attendance**: Ian, Kean, Hailan, Anas, Justin

### Summary
- Discussion about authentication and we have decided to leverage on universal credential for basic auth 
 
- Decided on API accepting and returning object 

###  Notes
- **PUT**: /api/author/1ec97026-87b2-4050-aca1-9d74f62ed3ab/followers/52a02beb-cde2-40cc-a58d-5bdcab6237e0/
   - Example json of the accepting payload
   - ON SUCCESS (yes, they are following): 201 CREATED. shouldn’t really matter though.
   - ON FAILURE shouldn’t matter. just not a 2xx code.

```
{
    "type": "follow",      
    "actor":{
        "type":"author",
        "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "host":"http://127.0.0.1:5454/",
        "displayName":"Greg Johnson",
        "github": "http://github.com/gjohnson"
    },
    "object":{
        "type":"author",
        # ID of the Author
        "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
        # the home host of the author
        "host":"http://127.0.0.1:5454/",
        # the display name of the author
        "displayName":"Lara Croft",
        # url to the authors profile
        "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
        # HATEOS url for Github API
        "github": "http://github.com/laracroft"
    }
}
```
- **Delete**: /api/author/1ec97026-87b2-4050-aca1-9d74f62ed3ab/followers/52a02beb-cde2-40cc-a58d-5bdcab6237e0/
   - ON SUCCESS (yes, it was deleted): 200 OK or 204 No Content.
   - ON FAILURE: 404 Not Found (maybe not even following in the first place).




</details>

<details>
<summary>March 22, 2021 - Monday (Team 6)</summary>

- **Location&Time**: Google Hangout call 4:00 PM - 4:45 PM & 6:10 PM - 7:50 PM

- **Attendance**: Ian, Kean, Hailan, Monica, Amy, Fraser, Tim, Ryan, Jawad, Mustafa


### Summary
- High-level overview on peer-to-peer connection strategies 
 


###  Notes
- We (Team 12) have demonstrated endpoint to be used for cross server usage (authors and followers)
- Team 6 has requested the follower api to be similar with the project requirement 
- Team 6 has agreed on the universal basic authenticated suggested by our team. 
- Both teams tested get all authors endpoint to prove basic authentication is working. 
- Team 6 has agreed on using id as the author object. 

</details>

<details>
<summary>March 20, 2021 - Saturday (Team 2 & 8)</summary>

- **Location&Time**: Google Hangout call 1:00 PM - 2:30 PM

- **Attendance**: Ian, Kean, Hailan, Anas, Justin

### Summary
- Discussion about authentication and we have decided to leverage on universal credential for basic auth 
 
- Decided on API accepting and returning object 

### Notes

- Endpoints that are needed to support for cross sever functionality (Follow, Send post to inbox, Send like to inbox and POST comment)

- Hazel gave Team 6 team approval to change urls to anything they want, but* Hailan mentions that we can just save the URLs as coolbears.ca/service or coolbears.ca/api so maybe we don’t have to force anyone to change it.

  - **Meeting outcomes**: Team 6 has changed their url route to begin with API instead of service 

- Anas/Justin’s groups got approval from Zoe to go with follow/followback -> friend. No accept/rejecting of friend requests.

- All teams should provide basic authentication to access to their sever.



### Progress of groups 
- **Team 2**: Likes, Posts to Inbox done, and Follows done, Comments TODO, Get All Authors WIP 
- **Team 8**: Likes, Posts to Inbox both in progress, Follows in progress, Comments TODO, Get All Authors Done
- **Team 12**: Likes to Inbox in progress, Posts to Inbox done, and Follows done, Comments in progress, Get All Authors TODO
***

</details>

<details>
<summary>March 13, 2021 - Saturday (Team 2 & 8)</summary>

- **Location&Time**: Google Hangout call 1:00 PM - 2:30 PM

- **Attendance**: Ian, Kean, Hailan, Anas, Vinny, Justin

### Summary
- High-level overview about our design decision 
- Changing url route to be consistent across all teams 

### Notes
- As of right now, our teams are not planning on doing a “following” list. Only doing a followers list for now.

- Tentatively, we’re ok with interpreting “following” as the such: A follows B, (no request -> no accept/reject needed). A will start receiving all of B’s public posts that they create from then on.
If B follows A back, now they are “friends”, are A will also start receiving B’s private posts (along with public posts). (B also receives A’s posts as well, since the relationship is now 2-way).

- How are we going to follow, send posts, and like things from other people’s server?
Justin follows Ian by using Ian server’s PUT FOLLOWER endpoint. Ian’s server will handle sending it to Ian’s inbox.

- Justin likes Ian’s post by sending it to Ian’s INBOX endpoint. Ian’s server will handle STORING IT AS A LIKE model (back-end), so that clearing the inbox does not delete the like from the post/comment.

- Let’s say Ian is following Justin. When Justin makes a post, his server/front-end should send it to Ian’s INBOX endpoint.

- More details of how to use these endpoints below:
AUTHOR ID and FOREIGN AUTHOR ID are just UUIDs. Sometimes they will probably have no use/meaning.

- Author “id” field should just be UUID, so other servers know what to send for {AUTHOR_ID} for the endpoints below.
FOLLOWs are made by PUT’ing the WHOLE FOREIGN AUTHOR OBJECT. 
PUT /api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}

- POSTS are POSTed to inboxes by sending the WHOLE POST OBJECT.
POST /api/author/{AUTHOR_ID}/inbox

- LIKEs are POSTed to inboxes by sending the WHOLE LIKE OBJECT.
POST /api/author/{AUTHOR_ID}/inbox

- Every server should have an endpoint to return all authors stored on that server. (to support search across servers. Otherwise it’s very difficult to follow an author on another server).
GET /api/authors/

- Ian’s team will change their endpoints to be prefixed with /api instead of /service.

***

</details>
