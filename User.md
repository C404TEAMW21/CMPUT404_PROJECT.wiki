# User 
This is page is all about creating a user

Character length for the following fields:
- displayName: 1-255 characters 
- username: 3 characters or more 
- password: 5 characters or more

## Creating a superuser
Go to the same directory as `manage.py`, enter the following line into and follow the system instruction  
```
python manage.py createsuperuser
```


## Creating a user
### Browser 
Visit the following URL in the browser 
```
http://127.0.0.1:8000/service/author/create/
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
    "type":"author",
    "id":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    "host":"",
    "displayName":"",
    "url":"",
    "github": ""
}
```


## Verifying data with Django admin page
1. Create a **superuser**
2. Log in 
3. Data should appear in the dashboard 
4. Click on **Authors** to view all created author(s)


