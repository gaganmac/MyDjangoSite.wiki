    python manage.py makemigrations blog 

**1 Error: django.core.exceptions.AppRegistryNotReady: Models aren't loaded yet** 

Solution: 

To settings.py, add: 

    import django
    django.setup()

after SECRET_KEY = ...

**2 Who is the super user? 

Check gmail.

**3 Adding Zinnia**

* django.core.exceptions.AppRegistryNotReady: Models aren't loaded yet.

Added django.setup() after ALLOWED_HOSTS[] in setttings.py

    from django import setup
    setup()

* AUTH_USER_MODEL refers to model 'auth.User' that has not been installed

Got this after fixing 3 and on runserver
Fixed this by adding 
    import User
    AUTH_USER_MODEL = User

Now get error: 

  File "/Library/Python/2.7/site-packages/django/apps/registry.py", line 131, in check_models_ready
    raise AppRegistryNotReady("Models aren't loaded yet.")
django.core.exceptions.AppRegistryNotReady: Models aren't loaded yet.


Giving up on Zinnia for now. 

**sudo pip install mezzanine**


 










