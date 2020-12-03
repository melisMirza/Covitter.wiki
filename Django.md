1. Create a project `django-admin startproject testsite`
2. Run the server and check on local host `python manage.py runserver`
3. Create an app `python manage.py startapp polls`

> _"What’s the difference between a project and an app? An app is a Web application that does something – e.g., a Weblog system, a database of public records or a small poll app. A project is a collection of configuration and apps for a particular website. A project can contain multiple apps. An app can be in multiple projects."_

4. Create a view for polls app at .../testsite/polls/views.py 
5. Add the view to the urlpatterns of the app at .../testsite/polls/urls.py 
6. Add the "polls" app to at Installed Apps list .../testsite/testsite/settings.py 
7. Set time zone to Europe/Istanbul at .../testsite/testsite/settings.py 
8. Add app urls to site urls by adding "path('polls/', include('polls.urls')" to urlpatterns list at .../testsite/testsite/urls.py 