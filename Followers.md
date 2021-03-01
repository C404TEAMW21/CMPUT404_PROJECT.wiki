# Followers

## Getting Author's followers list
### Postman 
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