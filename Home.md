    python manage.py makemigrations blog 

**1 Error: App 'orcafin.blog' could not be found. Is it in INSTALLED_APPS?**

Solution:
Just tried:

    python manage.py makemigrations ./blog 


**2 Error: CommandError: App 'blog' does not have migrations (you cannot selectively sync unmigrated apps)**







