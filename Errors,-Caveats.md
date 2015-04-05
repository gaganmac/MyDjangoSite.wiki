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


 










