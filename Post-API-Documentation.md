## 1. Getting a list of posts of an author

### Endpoints
**GET**: `/api/author/{author_id}/posts/`

**GET (Pagination)**: `/api/author/<AUTHOR_ID>/posts?page=1&size=20`

Getting a list of posted that belongs to the author_id. This is also a **paginated** endpoint.  

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Sample Params for Pagination 
| Pramas | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| page | optional | Page number | Param | **Default**: 1
| size | optional | Number of items in a page | Param | **Default**: 20

### Sample Response
The following is a sample response from the endpoint:
```
[
    {
        "type": "post",
        "title": "First",
        "id": "http://127.0.0.1:8000/author/58e438c5-6ba5-4aac-a044-e94dafc8d686/posts/1ee45be0-6bc8-4020-adee-223800fa825b/",
        "source": "",
        "origin": "",
        "description": "",
        "contentType": "text/markdown",
        "content": null,
        "author": {
            "username": "follower2",
            "type": "author",
            "id": "58e438c5-6ba5-4aac-a044-e94dafc8d686",
            "host": "http://127.0.0.1:8000",
            "displayName": "",
            "url": "",
            "github": ""
        },
        "count": 0,
        "size": 0,
        "published": "2021-03-04T21:30:10.724994Z",
        "visibility": "PUBLIC",
        "unlisted": false,
        "categories": []
    },
    {
        ...
    }
]
```

**Response Status Code**
* 200 OK: Returns list of author's posts
* 401 Unauthorized: Author not logged in


## 2. Creating a new post
### Endpoints
**POST**: `/api/author/{author_id}/posts/`

Logged in user can create a new post. 

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Accepted Payload
| Payload | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| title | Required | Post Title | Chars (max 100) | 
| source | optional | Post source URL | URL |
| origin | optional | Post origin URL | URL |
| description | optional | Description of the post | Chars (max 250) |
| contentType | optional | Content type of the post | Chars (max 18) | **Accepted Type**:  text/markdown, text/plain, text/html, application/base64, image/png;base64, image/jpeg;base64|
| content | optional | Content of the post | JSON (max of 1GB) |
| visibility | optional | Description of the post | Chars (max 250) | **Default**: PUBLIC **Available types**: PUBLIC, FRIENDS|
| unlisted | optional | Description of the post | Chars (max 250) | **Default**: False|

**Sample Payload**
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
### Sample Response
The following is a sample response from the endpoint:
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

**Response Status Code**
* 200 OK: Returns post object
* 401 Unauthorized: Author not logged in
* 403 Forbidden: Author attempting to create a post in another author's name

## 3. Getting a specific public post of an author


### Endpoints
**GET**: `/api/author/{author_id}/posts/{post_id}`

Getting a specific post that belongs to the author_id by leveraging the post_id.   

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
    "type": "post",
    "title": "First",
    "id": "http://127.0.0.1:8000/author/58e438c5-6ba5-4aac-a044-e94dafc8d686/posts/bea721ab-1fd0-4885-96ef-04c6c8412d85/",
    "source": "",
    "origin": "",
    "description": "",
    "contentType": "text/markdown",
    "content": null,
    "author": {
        "username": "follower2",
        "type": "author",
        "id": "58e438c5-6ba5-4aac-a044-e94dafc8d686",
        "host": "http://127.0.0.1:8000",
        "displayName": "",
        "url": "",
        "github": ""
    },
    "count": 0,
    "size": 0,
    "published": "2021-03-05T04:05:38.197468Z",
    "visibility": "PUBLIC",
    "unlisted": false,
    "categories": []
}
```

**Response Status Code**
* 200 OK: Returns post object
* 401 Unauthorized: Author not logged in
* 404 Not Found: Post object DNE / User is not a friend, thus cannot view the friend post

## 4.Updating a post

### Endpoints
**POST**: `/api/author/{author_id}/posts/{post_id}/`

Author can update a specific post.

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Accepted Payload
| Payload | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| title | Required | Post Title | Chars (max 100) | 
| source | optional | Post source URL | URL |
| origin | optional | Post origin URL | URL |
| description | optional | Description of the post | Chars (max 250) |
| contentType | optional | Content type of the post | Chars (max 18) | **Accepted Type**:  text/markdown, text/plain, text/html, application/base64, image/png;base64, image/jpeg;base64|
| content | optional | Content of the post | JSON (max of 1GB) |
| visibility | optional | Description of the post | Chars (max 250) | **Default**: PUBLIC **Available types**: PUBLIC, FRIENDS|
| unlisted | optional | Description of the post | Chars (max 250) | **Default**: PUBLIC|

**Sample Payload**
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
### Sample Response
The following is a sample response from the endpoint:
```
{
    "type": "post",
    "title": "Second",
    "id": "http://127.0.0.1:8000/author/58e438c5-6ba5-4aac-a044-e94dafc8d686/posts/a6971b8e-dffe-411b-8e3a-9edc4ad27ced/",
    "source": "",
    "origin": "",
    "description": "",
    "contentType": "text/markdown",
    "content": null,
    "author": {
        "username": "follower2",
        "type": "author",
        "id": "58e438c5-6ba5-4aac-a044-e94dafc8d686",
        "host": "http://127.0.0.1:8000",
        "displayName": "",
        "url": "",
        "github": ""
    },
    "count": 0,
    "size": 0,
    "published": "2021-03-05T04:51:24.454584Z",
    "visibility": "PUBLIC",
    "unlisted": false,
    "categories": []
}
```

**Response Status Code**
* 200 OK: Returns post object
* 400 Bad Request: Invalid body
* 401 Unauthorized: Author not logged in
* 403 Forbidden: Not the Author, thus cannot modify the post
* 404 Not Found: Post object DNE

## 5.Removing a post 

### Endpoints
**DELETE**: `/api/author/{author_id}/posts/{post_id}`

Author can remove a post that belongs to them. 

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
No Response. Upon success returns 204 No Content

**Response Status Code**
* 204 No Content: Successful deletion
* 401 Unauthorized: Author not logged in
* 403 Forbidden: Not the Author, thus cannot delete the post
* 404 Not Found: Post object DNE

## 6.Create a Post with a Specific ID

### Endpoints
**PUT**: `/api/author/{author_id}/posts/{post_id}/`

Author can create a post with a specific ID.

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

**Sample Payload**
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
### Sample Response
The following is a sample response from the endpoint:
```
{
    "type": "post",
    "title": "Second",
    "id": "http://127.0.0.1:8000/author/58e438c5-6ba5-4aac-a044-e94dafc8d686/posts/a6971b8e-dffe-411b-8e3a-9edc4ad27ced/",
    "source": "",
    "origin": "",
    "description": "",
    "contentType": "text/markdown",
    "content": null,
    "author": {
        "username": "follower2",
        "type": "author",
        "id": "58e438c5-6ba5-4aac-a044-e94dafc8d686",
        "host": "http://127.0.0.1:8000",
        "displayName": "",
        "url": "",
        "github": ""
    },
    "count": 0,
    "size": 0,
    "published": "2021-03-05T04:51:24.454584Z",
    "visibility": "PUBLIC",
    "unlisted": false,
    "categories": []
}
```

**Response Status Code**
* 200 OK: Post is updated
* 201 Created: Post is created
* 400 Bad Request: Invalid body
* 401 Unauthorized: Author not logged in
* 403 Forbidden: Not the Author, thus cannot modify the post
