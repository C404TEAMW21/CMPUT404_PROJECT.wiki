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
| type | Required | The type of item | String | 
| id | Required | Author ID who made the post | UUID |

**Sample Payload**
```
{
  "type": "post",
  "id": POST_ID    # must be valid UUID
}
```

### Sample Response
The following is a sample response from the endpoint:
```
{
    "Data": "Shared e29bdfa8-7d67-44c3-a56f-0222104ea98b with 5764d622-10f9-4e43-88d2-e00db14aa21a"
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
{ }
```


