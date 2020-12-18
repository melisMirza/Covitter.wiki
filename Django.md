## Creating a Basic Project and  Application 

1. Create a project `django-admin startproject testsite`
2. Run the server and check on local host `python manage.py runserver`
3. Create an app `python manage.py startapp polls`

> What’s the difference between a project and an app? An app is a Web application that does something – e.g., a Weblog system, a database of public records or a small poll app. A project is a collection of configuration and apps for a particular website. A project can contain multiple apps. An app can be in multiple projects.

4. Create a view for polls app at .../testsite/polls/views.py 
5. Add the view to the urlpatterns of the app at .../testsite/polls/urls.py 
6. Include the app in the project by adding "polls.apps.PollsConfig" to Installed Apps list at .../testsite/testsite/settings.py 
7. Set time zone to Europe/Istanbul at .../testsite/testsite/settings.py 
8. Add app urls to site urls by adding "path('polls/', include('polls.urls')" to urlpatterns list at .../testsite/testsite/urls.py 

_(For the actual project PosGreSQL will be used but for test purposes sqllite3, which is readily availabe, is used as db.)_

9. Migrate `python manage.py migrate` . The migrate command looks at the INSTALLED_APPS setting and creates any necessary database tables according to the database settings in testsite/settings.py file and the database migrations shipped with the app.
10. Create a model at app. 

> A model is the single, definitive source of truth about your data. It contains the essential fields and behaviors of the data you’re storing. 

11. Activate the models. This action will create a database schema (CREATE TABLE statements) for the app and also create a Python database-access API for accessing objects in the model. `python manage.py makemigrations polls`

> By running `makemigrations`, you’re telling Django that you’ve made some changes to your models and that you’d like the changes to be stored as a migration. Migrations are how Django stores changes to the models. You can read the migration for the new model; it’s the file polls/migrations/0001_initial.py. 

12. Make the SQL migration `python manage.py sqlmigrate polls 0001`. 
13. Migrate the changes to the database `python manage.py migrate`

_*All quotes are from Django's "Writing your first Django app"_

***

* To control app from the admin page, add the following to admin.py of the app.

`from django.contrib import admin`

`from .models import Question`

`admin.site.register(Question)`


***
## Creating Users For The Application

To create users, instead of keeping them in a table at the database, Django's own libraries and authentication system may be used. Instead of using a model, forms can be used. 

Detailed information can be found on Django documentation:
* Using the Django authentication system: https://docs.djangoproject.com/en/3.1/topics/auth/default/
* django.contrib.auth: https://docs.djangoproject.com/en/3.1/ref/contrib/auth/#django.contrib.auth.models.User