API used to share Posts to your friends on Konnection. Posts will be sent to their Inbox.


## 1.Sharing a Post to your friends

### Endpoints
**POST**: `/service/author/{id}/posts/{post-id}/share/`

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
"Shared e29bdfa8-7d67-44c3-a56f-0222104ea98b with 5764d622-10f9-4e43-88d2-e00db14aa21a"
```