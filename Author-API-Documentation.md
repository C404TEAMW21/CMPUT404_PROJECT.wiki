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




## 2.Getting an Author Profile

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

## 3.Creating an author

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

## 4.Authenticating an Author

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


