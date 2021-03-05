
API used to manage all aspects of user/author's followers on Konnection. It offers endpoints so users can follow, unfollow, check if follower and follower list.


## 1.Author Followers List

### Endpoints
**Get**: `/service/author/{author_id}/followers`

Getting an author's follower list. 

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
    "type": "followers",
    "items": [
        {
            "username": "abc123",
            "type": "Author",
            "id": "63248785-c0b0-4e54-b2e9-4477ewfhiwefniwuen",
            "host": "http://127.0.0.1:8000",
            "displayName": "",
            "url": "",
            "github": ""
        },
        ...
    ]
}
```

## 2.Checking if B Follow A

### Endpoints
**Get**: `/service/author/{authorA_id}/followers/{authorB_id}`

Checking if author B follows author A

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

## 3.B follow A
### Endpoints
**Get**: `/service/author/{authorA_id}/followers/{authorB_id}`

Checking if author B follows author A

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


# Followers
## Available endpoints:

**Follower list (GET)**: 
`http://127.0.0.1:8000/service/author/{replace_me_author_id}/followers`

**Check if B follow A (GET)**: 

`http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}`

**B follow A (PUT)**: 

`http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}`

**B unfollow A (DELETE)**: 

`http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}`

⚠️ **Requirements**: 

To access to these endpoints, the user has to be logged in (a.k.a with token provided) and approved by admin.

## Getting Author's followers list
### Endpoint (GET): `/service/author/{replace_me}/followers`
1. Change request method to **GET**
2. Login to admin page to grab a user id for testing 
   **Note:**
   - You may follow singing up an author instruction if there is no author available in the database
   - You may follow creating a superuser instruction if you do not have admin access 
3. Enter the following URL and replace `{replace_me}` with author ID
```
http://127.0.0.1:8000/service/author/{replace_me}/followers
```
3. In **Header**, insert **Authorization** with value `Token {Replace me}`. Token can be retrieve from making a sign in request or through admin page.
4. In current version of follower list, the respond data should look like the following 
```
{
    "type": "followers",
    "items": [
        {
            "username": "abc123",
            "type": "Author",
            "id": "63248785-c0b0-4e54-b2e9-4477ewfhiwefniwuen",
            "host": "http://127.0.0.1:8000",
            "displayName": "",
            "url": "",
            "github": ""
        },
        ...
    ]
}
```

## Checking if author B follows author A
### Endpoint (GET): `/service/author/{replace_me_authorA}/followers/{replace_me_authorB}`
1. Change request method to **GET**
2. Login to admin page to grab a user id for testing 
   **Note:**
   - You may follow singing up an author instruction if there is no author available in the database
   - You may follow creating a superuser instruction if you do not have admin access 
3. Enter the following URL and replace `{replace_me}` with author ID 
```
http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}
```
3. In **Header**, insert **Authorization** with value `Token {Replace me}`. Token can be retrieve from making a sign in request or through admin page.
4. In current version of follower list, the respond data should look like the following 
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

## Author author B follow author A 
### Endpoint (PUT): `/service/author/{replace_me_authorA}/followers/{replace_me_authorB}`
1. Change request method to **PUT**
2. Login to admin page to grab a user id for testing 
   **Note:**
   - Ensure that your token is belongs to author B
   - You may follow singing up an author instruction if there is no author available in the database
   - You may follow creating a superuser instruction if you do not have admin access 
3. Enter the following URL and replace `{replace_me}` with author ID 
```
http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}
```
3. In **Header**, insert **Authorization** with value `Token {Replace me}`. Token can be retrieve from making a sign in request or through admin page.
4. In current version of follower list, the respond data should look like the following 
```
{
    "type": "follow",
    "items": [
        {
            "status": true,
            "author": "author A uuid",
            "follower": "author B uuid"
        }
    ]
}
```

## Author author B unfollow author A 
### Endpoint (DELETE): `/service/author/{replace_me_authorA}/followers/{replace_me_authorB}`
1. Change request method to **DELETE**
2. Login to admin page to grab a user id for testing 
   **Note:**
   - Ensure that your token is belongs to author B
   - You may follow singing up an author instruction if there is no author available in the database
   - You may follow creating a superuser instruction if you do not have admin access 
3. Enter the following URL and replace `{replace_me}` with author ID 
```
http://127.0.0.1:8000/service/author/{replace_me_authorA}/followers/{replace_me_authorB}
```
3. In **Header**, insert **Authorization** with value `Token {Replace me}`. Token can be retrieve from making a sign in request or through admin page.
4. In current version of follower list, the respond data should look like the following 
```
{
    "type": "unfollow",
    "items": [
        {
            "status": false,
            "author": "author A uuid",
            "follower": "author B uuid"
        }
    ]
}
```
