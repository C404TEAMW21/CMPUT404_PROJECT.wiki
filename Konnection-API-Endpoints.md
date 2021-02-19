# Konnection API Endpoints

Last Updated: Feb 19, 2021

## Post
### `/service/author/{AUTHOR_ID}/posts/`
* Methods: 
  - GET: get a list of posts made by the author (paginated)
  - POST: create a new post
* Notes:
  - Currently no pagination is implemented
  - You can only get your own posts or another user's public posts

### `/service/author/{AUTHOR_ID}/posts/{POST_ID}`
* Methods:
  - GET: get the public post
  - POST: update the post
  - DELETE: remove the post
  - PUT: create a post with that post_id
### Current accepted payload:
```
{
  "title": "Title",                         # max 100 chars
  "source": "http://example.com/source",    # type: url
  "origin": "http://example.com/origin",    # type: url
  "description": "A brief description",     # max 250 chars
  "contentType": "text/html",               # max 18 chars
  "content": "<h1>hello</h1>",              # upper limit of 1GB
  "visibility": "PUBLIC",                   # default: PUBLIC
  "unlisted": False                         # default: False
}
```
### Current returned payload:
```
{
  "type": "post",
  "title": "New Title",
  "id": "http://127.0.0.1:8000/author/ce350c18-4c0e-447b-b829-27685a6c37b9/posts/9fdf860d-7f23-4c34-857e-11af1ad9e20c/",
  "source": "",
  "origin": "",
  "description": "here is the description",
  "contentType": "text/markdown",
  "content": null,
  "author": {
    "type": "UserType.superuser",
    "id": "http://127.0.0.1:8000/author/ce350c18-4c0e-447b-b829-27685a6c37b9",
    "host": "http://127.0.0.1:8000",
    "displayName": "",
    "URL": "",
    "github": ""
  },
  "count": 0,
  "size": 0,
  "published": "2021-02-18T07:21:52.915800Z",
  "visibility": "PUBLIC",
  "unlisted": false
}
```
* Accepted values:
  - contentType: text/markdown, text/plain, text/html, application/base64, image/png;base64, image/jpeg;base64
  - visibility: PUBLIC, FRIENDS



