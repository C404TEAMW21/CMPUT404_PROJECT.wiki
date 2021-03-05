## 1. Getting a list of posts of an author

### Endpoints
**GET**: `/service/author/{author_id}/posts/`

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

### Sample Response
The following is a sample response from the endpoint:
```
{
}
```