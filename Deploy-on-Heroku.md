### Try it now with [Heroku](https://heroku.com)

Deploy an instance on your Heroku account to play around with it!

Warning: When using the free plan, the application goes to sleep after 30 min of inactivity (checkout the [pricing](https://www.heroku.com/pricing)).

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

An alternative way to get it running at Heroku is to install the [Heroku Toolbelt](https://toolbelt.heroku.com) and follow these steps:

```
git clone https://github.com/luisomoreau/sigfox-platform.git my-project
cd my-project
heroku apps:create my-project
git push heroku master
```

If you are not familiar with Heroku, just create an account an follow the procedure:

1. **Create a new app:**

Use the `heroku` branch
![create app](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/deploy-1.png)

2. **Build & deploy app:**

![build app](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/deploy-2.png)

3. **(Optional) Link the application with a MongoDB MLab database (Free):**

*Note that if you don't link a database to your application, all the data will be erased every time the application restarts.*

* Go to [https://mlab.com](https://mlab.com/login/) and create an account and login.

* Create a new MongoDB Deployments:

![mlab-select-service](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-select-service.png)

* Select your plan:

![mlab-select-plan](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-select-plan.png)

* Select your region:

![mlab-select-region](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-select-region.png)

* Create database:

![mlab-create-db](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-create-db.png)

* Validate:

![mlab-validate](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-validate.png)

* Create database user:

![mlab-create-user](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-create-user.png)

* Copy your MongoDB URI :

![mlab-view-user](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/mlab-view-user.png)

* Go back to your Heroku Dashboard and go to the Settings tab:

![heroku-show-env-variables](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/heroku-show-env-variables.png)

* Click on Reveal Config Vars and add your MongoDB URI:

![heroku-add-MONGODB_URI](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/heroku-add-MONGODB_URI.png)

* Restart all dynos:

![heroku-restart-dynos](https://raw.githubusercontent.com/luisomoreau/sigfox-platform/master/doc/img/heroku-restart-dynos.png)