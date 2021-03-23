## 1. Get a list of posts sent to an author

### Endpoints
**GET**: `/service/author/{author_id}/inbox`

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

## 2. Send a post

### Endpoints
**POST**: `/service/author/{author_id}/inbox`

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

### Accepted Payload
| Payload | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| N/A | Required | Post object | JSON |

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

## 3. Empties the Inbox 

### Endpoints
**DELETE**: `/service/author/{author_id}/inbox`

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


