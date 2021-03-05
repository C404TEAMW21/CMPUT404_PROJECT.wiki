## 1. Getting a list of posts made by the author 

### Endpoints
**Get**: `/service/author/{author_id}/posts/`

Getting a list of posted that belongs to the author_id. This is also a **paginated** endpoint.  

⚠️**Note**:
- Currently no pagination is implemented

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


### Sample Response
The following is a sample response from the endpoint:
```
{
    "type": "follower",
    "items": [
        {
            "status": true,
            "author": "author A uuid",
            "follower": "author B uuid"
        }
    ]
}
```