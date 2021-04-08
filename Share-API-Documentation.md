API used to share Posts to your friends on Konnection. Posts will be sent to their Inbox.


## 1.Share a Post to your friends

### Endpoints
**POST**: `/api/author/{id}/posts/{post-id}/share/`

### Endpoint Requirements
1. Provide Token in the header for authentication purpose
2. Logged in user must be approved by admin
3. Receiver must be your friend

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Request Body
| Request body | Required / optional | Description | Type |More|
|:---:|---|---|---|---|
|from| required | UUID of the Author sharing the Post | String |
|share_to| required | UUID of the friend Author receiving the Post | String | **Note**: If the string is "all" then it sends to all of the friends

### Sample Response
The following is a sample response from the endpoint:
```
"data": "Shared Post c49d6666-8172-4e24-b011-9e1eb4789ea9 with Author ab808470-698d-41c3-8c15-d139ff6f1527 on konnection-server.herokuapp.com."
```

**Response Status Code**
* 200 OK: Post is shared
* 400 Bad Request: Missing required field in the request body
* 401 Unauthorized: User not logged in
* 404 Not Found: Inbox or Post not found