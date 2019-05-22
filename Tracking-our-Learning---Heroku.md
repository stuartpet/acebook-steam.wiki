Heroku is a cloud platform that allows people to develop, run, and manage applications without the need to set up their own infrastructure to run it online. It is a combination of "heroic" and "haiku", a name that pays homage to Ruby's creator Matz – Ruby was the first language that Heroku supported. 

Heroku works with Git, which means you have to set up a heroku repository for your project. It can be linked to your Github repository, avoiding the need to push to two different repositories (Github and Heroku) every time you commit. 

After installing and creating a Heroku project, you are given a url. Depending on how you application is setup, there are a few things that you need to do in order to make it run. You need a Procfile in your app's root folder, in which you can explicitly declare what command your dyno(below) will execute to start your app. You also need to include any add-ons that your program might need, such as a database add-on if you need to migrate databases for your app to work.

When you deploy (i.e. when you push your app too Heroku), it creates something called a "slug", which builds your program and gets it ready to distribute to the dyno manager. It is this slug that the dyno will run to service your app. A dyno is a lightweight linux container that runs an application (or parts of it). You can have multiple dynos, and scale them up or down depending on how many tasks you need to handle. If you scale your web dynos to zero, for instance, your app won't run.

For more on Heroku:
- https://www.youtube.com/watch?v=3FhcROr0XdM
- https://devcenter.heroku.com/articles/dynos
- https://devcenter.heroku.com/articles/procfile 
- https://devcenter.heroku.com/articles/slug-compiler