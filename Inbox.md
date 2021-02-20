# Inbox
Documentation for Inbox endpoint.
## Endpoints
### `://service/author/{AUTHOR_ID}/inbox`
### Methods:
* GET: get a list of posts sent to {AUTHOR_ID}, only if you are authenticated as that Author
* POST: send a post (type: Post, Follow, Like) to the Author
* DELETE: empties the Inbox

## GET
No payload required, has to be authenticated.
## POST
### Posts
* Can send public Posts and whatever Posts I can see to my friends
* Sent Posts cannot be modified even if the original Post is modified

Payload:
```
{
  "type": "post",
  "id": POST_ID    # must be valid UUID
}
``` 

### Follows (not yet implemented)
Payload:
```
{
  "type": "follow",
}
```

### Likes (not yet implemented)
Payload:
```
{
  "type": "like",
}
``` 
## DELETE
No payload required, has to be authenticated.