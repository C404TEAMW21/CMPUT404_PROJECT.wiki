## 1. Get a list of posts sent to an author

### Endpoints
**GET**: `/api/author/{author_id}/inbox/`

Get a list of posts sent to {AUTHOR_ID}, only if you are authenticated as that Author

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Sample Response
The following is a sample response from the endpoint:
```
{
    "type": "inbox",
    "author": "http://127.0.0.1:8000/author/88ce9b9d-fced-4eb9-a750-acaa1e39c8d6",
    "items": [
        {
            "type": "Follow",
            "actor": {
                "id": "5764d622-10f9-4e43-88d2-e00db14aa21a",
                "url": "",
                "host": "http://127.0.0.1:8000",
                "type": "author",
                "github": "",
                "username": "keanweng",
                "displayName": ""
            },
            "object": {
                "id": "88ce9b9d-fced-4eb9-a750-acaa1e39c8d6",
                "url": "",
                "host": "http://127.0.0.1:8000",
                "type": "author",
                "github": "",
                "username": "user1",
                "displayName": ""
            },
            "summary": "keanweng wants to follow user1"
        },
        ...
    ]
}
```

**Response Status Code**
* 200 OK: Retrieved inbox object
* 401 Unauthorized: User not logged in
* 403 Forbidden: Cannot get another user's inbox
* 404 Not Found: Cannot find inbox object


## 2. Send a Post

### Endpoints
**POST**: `/api/author/{author_id}/inbox/`

Sends a Post JSON Object to {AUTHOR_ID}, only if you are authenticated as a Node

### Endpoint Requirements
1. Provide Basic Auth credentials in the header for authentication purpose
2. Node must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ=="    # Base64 encoding of username:password`

### Accepted Payload
JSON based on [Project Requirements](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org#post).
| Payload | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| type | Required | Inbox message type | Chars (max 250) | Only accepts "post" for sending a Post, follows are sent to the /followers/ API |
| title | Required | Post Title | Chars (max 100) |
| origin | Required | Post origin URL | URL |
| author | Required | Author JSON | JSON | Must include every field in [Author](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org#author)
| source | optional | Post source URL | URL |
| description | optional | Description of the post | Chars (max 250) |
| contentType | optional | Content type of the post | Chars (max 18) | **Accepted Type**:  text/markdown, text/plain, text/html, application/base64, image/png;base64, image/jpeg;base64|
| content | optional | Content of the post | JSON (max of 1GB) |
| visibility | optional | Description of the post | Chars (max 250) | **Default**: PUBLIC **Available types**: PUBLIC, FRIENDS|
| unlisted | optional | Description of the post | Chars (max 250) | **Default**: False|

**Sample Payload**
```
{
    "type": "post",
    "title": "Post 1",
    "id": "dffa67d9-0941-43b1-93bb-d9e094cbb8f6",
    "source": "",
    "origin": "",
    "description": "",
    "contentType": "text/markdown",
    "content": "this is post text.",
    "author": {
        "username": "keanweng",
        "type": "author",
        "id": "39997d67-943d-4ed4-b95a-1addae5f9a0d",
        "host": "https://konnection-client.herokuapp.com",
        "displayName": "",
        "url": "https://konnection-client.herokuapp.com/author/39997d67-943d-4ed4-b95a-1addae5f9a0d",
        "github": ""
    },
    "count": 0,
    "size": 0,
    "published": "2021-03-23T21:05:45Z",
    "visibility": "PUBLIC",
    "unlisted": false,
    "categories": [
        "food",
        "text"
    ]
}
```

### Sample Response
The following is a sample response from the endpoint:
```
{
    "data": "Shared post dffa67d9-0941-43b1-93bb-d9e094cbb8f6 with Author 70787514-3084-4324-ac82-33bb58e6cdab on https://konnection- 
             client.herokuapp.com."
}
```

**Response Status Code**
* 200 OK: Post is sent to the author
* 400 Bad Request: Invalid type in the request body
* 401 Unauthorized: User not logged in
* 404 Not Found: Cannot find inbox object

## 3. Send a like
**POST**: `/api/author/{author_id}/inbox/`

| Payload | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| type | required | Needs to be 'like' | text |
| author | required | The person who is liking the post or comment | JSONField |
| object | required | The URL to the post or comment | URL |

**Sample Payload**
```
 {
     "type": "like",
     "author": {
        "username": "username",
        "type": "author",
        "id": "c4dba4ce-7554-40f9-acf4-df8e2dc297e1",
        "host": "https://konnection-server.herokuapp.com/",
        "displayName": "User Name",
        "url": "https://konnection-client.herokuapp.com/author/c4dba4ce-7554-40f9-acf4-df8e2dc297e1",
        "github": ""
    },
     "object":"https://foreignserver.herokuapp.com/api/author/73f4af3d-7c9f-4ae2-bd14-e0acbce8fe8c/posts/aeaa5be4-8bea-4370-8fbd-b02d1eae8c12"
}
```

### Sample Response
The following is a sample response from the endpoint:
```
{
    "data": "Sent like to post https://cyver.herokuapp.com/api/author/73f4af3d-7c9f-4ae2-bd14-e0acbce8fe8c/posts/aeaa5be4-8bea-4370-8fbd-b02d1eae8c12 on 127.0.0.1:8000."
}
```

**Response Status Code**
* 200 OK: Like is sent or has already been sent to the author
* 400 Bad Request: Invalid type in the request body
* 401 Unauthorized: User not logged in
* 404 Not Found: Cannot find inbox object
* 409 Conflict: Like has already been sent

## 4. Empties the Inbox 

### Endpoints
**DELETE**: `/api/author/{author_id}/inbox/`

Author can empty the inbox that belong to the author_id.

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Sample Response
The following is a sample response from the endpoint:
```
{
    "data": "Deleted 2 messages."
}
```

**Response Status Code**
* 200 OK: Cleared inbox
* 401 Unauthorized: User not logged in
* 403 Forbidden: Cannot clear another user's inbox
* 404 Not Found: Cannot find inbox object


