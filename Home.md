    python manage.py makemigrations blog 

**1 Error: django.core.exceptions.AppRegistryNotReady: Models aren't loaded yet** 

Solution: 

To settings.py, add: 

    import django
    django.setup()

after SECRET_KEY = ...


**2 Error: App 'orcafin.blog' could not be found. Is it in INSTALLED_APPS?**

Solution:
Just tried:

    python manage.py makemigrations ./blog 

**3 Error: CommandError: App 'blog' does not have migrations (you cannot selectively sync unmigrated apps)**











