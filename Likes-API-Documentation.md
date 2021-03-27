API used to list likes/liked for a post, a comment, or an author.

## 1. List likes for a post
### Endpoints
**GET**: `/api/author/{author_id}/posts/{post_id}/likes`

### Endpoint Requirements
Authenticated

### Sample Response:
The following is a sample response from the endpoint:
```
[
    {
        "type": "like",
        "author": {
            "id": "8e5a01f5-b9a2-436b-b29d-900a28d46068",
            "url": "http://this.is.a.host/author/author_id",
            "host": "http://this.is.a.host",
            "type": "author",
            "github": "",
            "username": "object",
            "displayName": ""
        },
        "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78"
    },
    ...
]
```

## 2. List likes for a commend
### Endpoints
**GET**: `/api/author/{author_id}/posts/{post_id}/comments/{comment_id}/likes`

### Endpoint Requirements
Authenticated

### Sample Response:
The following is a sample response from the endpoint:
```
[
    {
        "type": "like",
        "author": {
            "id": "8e5a01f5-b9a2-436b-b29d-900a28d46068",
            "url": "http://this.is.a.host/author/author_id",
            "host": "http://this.is.a.host",
            "type": "author",
            "github": "",
            "username": "object",
            "displayName": ""
        },
        "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78/comments/3ad70465-0e94-4049-a472-167229a11c78"
    },
    {
        "type": "like",
        "author": {
            "id": "9e5a01f5-b9a2-436b-b29d-900a28d46068",
            "url": "http://this.is.a.host/author/author_id",
            "host": "http://this.is.a.host",
            "type": "author",
            "github": "",
            "username": "object",
            "displayName": ""
        },
        "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78/comments/3ad70465-0e94-4049-a472-167229a11c78"
    }
]
```

## 3. List liked for an author
### Endpoints
**GET**: `/api/author/c4dba4ce-7554-40f9-acf4-df8e2dc297e1/liked`

### Sample Response:
The following is a sample response from the endpoint:
```
{
    "type": "liked",
    "items": [
        {
            "type": "like",
            "author": {
                "id": "8e5a01f5-b9a2-436b-b29d-900a28d46068",
                "url": "http://this.is.a.host/author/author_id",
                "host": "http://this.is.a.host",
                "type": "author",
                "github": "",
                "username": "object",
                "displayName": ""
            },
            "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78/comments/3ad70465-0e94-4049-a472-167229a11c78"
        },
        {
            "type": "like",
            "author": {
                "id": "8e5a01f5-b9a2-436b-b29d-900a28d46068",
                "url": "http://this.is.a.host/author/author_id",
                "host": "http://this.is.a.host",
                "type": "author",
                "github": "",
                "username": "object",
                "displayName": ""
            },
            "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78"
        }
    ]
}
```