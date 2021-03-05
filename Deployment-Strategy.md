Details the deployment strategy, workflow and manual deployment process.
## Deployment Strategy
To alleviate the task of manual deploying both of the frontend and backend of our application, we have decided to automate the process by making a releasing cut every thing when a pull request is being merged into the **main** branch. Since both frontend and backend are being deployed to Heroku with free account, the application will put into sleep after every 30mins. Hence, the connection might be slow if the server is not being active for awhile. 

- **Frontend host URL (Client)**: [https://konnection-client.herokuapp.com/login](https://konnection-client.herokuapp.com/login)

- **Backend host URL (Server)**: [https://konnection-server.herokuapp.com/](https://konnection-server.herokuapp.com/)

The backend deployment will be initiated if and only if all of the Django unit test are passed. 

## Manual Backend Deployment Process 
### Heroku Interface
1. Login to Heroku 
2. Select branch to deploy 
3. Click "Deploy Branch"

### CLI
```
Heroku login 
Heroku git:remote -a konnection-server 
Heroku create konnection-server 
git add .
git commit -am "Deployment"
git push heroku master
```

## Manual Frontend Deployment Process 
### CLI
```
Heroku login 
Heroku git:remote -a konnection-server 
Heroku create konnection-server 
git add .
git commit -am "Deployment"
git subtree push --prefix client heroku main
```


