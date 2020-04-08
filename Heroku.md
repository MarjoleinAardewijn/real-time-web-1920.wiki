# Deploy your app with Heroku

# Rename Heroku app

Rename the app:
```
heroku apps:rename newname
```

Update Git remotes:
```
git remote rm heroku
heroku git:remote -a newname
```