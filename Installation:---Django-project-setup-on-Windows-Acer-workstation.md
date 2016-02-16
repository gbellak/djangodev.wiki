1. Install virtualenvwrapper (if missing) and setup a virtual environment
  mkvirtualenv <env>
    workon <env>
    cdvirtualenv <env>

2. Install django (python is assumed to be installed)
  pip install django
    django-admin.py <project>
      cd <project>
      python manage.py startapp <app>

3. Register app in settings.py file (under INSTALLED_APPS)

4. Create templates directory under <project> (same directory as manage.py resides in)
    settings.py: add 'DIRS': [os.path.join(BASE_DIR, 'templates')],
