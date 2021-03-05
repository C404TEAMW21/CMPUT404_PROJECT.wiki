API used to manage all aspects of user/author identity on Konnection. It offers endpoints so users can sign up, log in, update profile and retrieve profile.
# User 
This is page is all about creating a user

Character length for the following fields:
- displayName: 1-255 characters 
- username: 3 characters or more 
- password: 5 characters or more



## [Creating a superuser]
Go to the same directory as `manage.py`, enter the following line into and follow the system instruction  
```
python manage.py createsuperuser
```



## [Creating an author]

### Endpoints
**POST**: `/service/author/{id}/`

Create a author account.

### Endpoint Requirements
None

### Request Body
| Request body | Required / optional | Description | Type |
|:---:|---|---|---|
|username| required | The user's desired username | String |
|password| required | The user's desired password | String |

### Sample Response
The following is a sample response from the endpoint:
```
{}
```

## [Getting an Author Profile]

### Endpoints
**Get**: `/service/author/{id}/`

Getting an author's profile 

### Endpoint Requirements
1. Provide Token in the header for authentication purpose. 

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
        "username": "testing12",
        "type": "UserType.author",
        "id": "xxxxxxxxxxx",
        "host": "",
        "displayName": "",
        "url": "",
        "github": ""
}
```

## [Getting Logged In Author Profile]

### Endpoints
**GET**: `/service/author/auth/`

Getting the profile of the logged in author.

### Endpoint Requirements
1. Provide Token in the header for authentication purpose. 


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
        "username": "testing12",
        "type": "UserType.author",
        "id": "xxxxxxxxxxx",
        "host": "",
        "displayName": "",
        "url": "",
        "github": ""
}
```

## [Authenticating an Author]

### Endpoints
**POST**: `/service/author/auth/`

To authenticate/login an author. The endpoint will return a token belongs to that author after the authentication. 

### Endpoint Requirements
1. Provide Token in the header for authentication purpose. 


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
    "token":"dsfjosjfjsdlfnksanfk-noawenfon",
}
```



## 5.Updating an Author Profile

### Endpoints
**PUT**: `/service/author/{id}/`

Author to update their profile

### Endpoint Requirements
1. Provide Token in the header for authentication purpose. 

### Request Header
| Request Header | Required / optional | Description | Type |
|:---:|---|---|---|
| Authorization | required | Authentication Token | String |

**Sample header**
`--header "Authorization: Token 7ccf51cf9b2b518d789bdeaf5de1db0e530e1ab5"`

### Request Body
| Request Body | Required / optional | Description | Type |
|:---:|---|---|---|
| displayName | optional | The user's desired display name | String |
| github | optional | The user's desired GitHub URL | String |
### Sample Response
The following is a sample response from the endpoint:
```
{
        "username": "testing12",
        "type": "UserType.author",
        "id": "xxxxxxxxxxx",
        "host": "",
        "displayName": "",
        "url": "",
        "github": ""
}
```

### Postman 
1. Change request method to **POST**
2. Enter the following URL 
```
http://127.0.0.1:8000/service/author/create/
```
3. In **Body**, insert **username** and **password**
4. In current version of create user, the respond data should look like the following 
```
{
    "username":"abc",
}
```

## Logging in as an Author 
### Postman 
1. Change request method to **POST**
2. Enter the following URL 
```
http://127.0.0.1:8000/service/author/auth/
```
3. In **Body**, insert **username** and **password**
4. In current version of create user, the respond data should look like the following 
```
{
    "token":"dsfjosjfjsdlfnksanfk-noawenfon",
}
```

## Logging in as an Author 
### Postman 
1. Change request method to **POST**
2. Enter the following URL 
```
http://127.0.0.1:8000/service/author/auth/
```
3. In **Body**, insert **username** and **password**
4. In current version of create user, the respond data should look like the following 
```
{
    "token":"dsfjosjfjsdlfnksanfk-noawenfon",
}
```

## Getting logged in Author's profile 
### Postman 
1. Change request method to **GET**
2. Login to admin page to grab a user id for testing 
   
   **Note:**
   - You may follow singing up an author instruction if there is no author available in the database
   - You may follow creating a superuser instruction if you do not have admin access 
```
http://127.0.0.1:8000/service/author/me/
```
3. In **Header**, insert **Authorization** with value `Token {Replace me}`. Token can be retrieve from making a sign in request or through admin page.
4. In current version of create author, the respond data should look like the following 
```
{
        "username": "testing12",
        "type": "UserType.author",
        "id": "xxxxxxxxxxx",
        "host": "",
        "displayName": "",
        "url": "",
        "github": ""
}
```

## Updating Author's profile
### Postman 
1. Change request method to **PUT**
2. Login to admin page to grab a user id for testing 
   **Note:**
   - You may follow singing up an author instruction if there is no author available in the database
   - You may follow creating a superuser instruction if you do not have admin access 
3. Enter the following URL and replace `{replace_me}` with author ID
```
http://127.0.0.1:8000/service/author/{replace_me}/
```
4. In **Header**, insert **Authorization** with value `Token {Replace me}`. Token can be retrieve from making a sign in request or through admin page.
5. In **Body**, you can either update **displayName** or **github**
6. In current version of update author profile, the respond data should look like the following 
```
{
        "username": "testing12",
        "type": "UserType.author",
        "id": "xxxxxxxxxxx",
        "host": "",
        "displayName": "new display name",
        "url": "",
        "github": "new GitHub account url"
}
```

## Verifying data with Django admin page
1. Create a **superuser**
2. Log in 
3. Data should appear in the dashboard 
4. Click on **Authors** to view all created author(s)


