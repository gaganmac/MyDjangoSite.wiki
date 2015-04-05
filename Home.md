    python manage.py makemigrations blog 

#Error: App 'orcafin.blog' could not be found. Is it in INSTALLED_APPS?

Solution:
Just tried:
    python manage.py makemigrations ./blog 

#Error: CommandError: App 'blog' does not have migrations (you cannot selectively sync unmigrated apps)







