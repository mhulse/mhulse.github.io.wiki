Assuming you have your environment already setup.

Navigate to your local development location:

```bash
$ cd dev/
```

Make virtual environment:

```bash
$ mkvirtualenv FOO
```

This will activate the environment.

Exit the environment using:

```bash
$ deactivate
```

Activate the environment using:

```bash
$ workon FOO
```

List available environments:

```bash
$ workon
```

With your `FOO` environment activated, install Django:

```bash
$ pip install django
```

Create the Django project:

```bash
$ django-admin.py startproject FOO
```

Note that I’m naming my Django project the same thing as my virtual environment.

At this point, your folder structure will look like:

```bash
FOO/
  └──manage.py
  └──FOO/
      └──__init__.py
      └──__init__.py
      └──settings.py
      └──urls.py
      └──wsgi.py
```

Create your app:

```bash
$ python manage.py startapp baz
```

Create tables in the database for existing boilerplate apps (like the admin):

```bash
$ python manage.py migrate
```

Start up the development server:

```bash
$ python manage.py runserver
```

… and then visit: <http://127.0.0.1:8000/>

You should see this:

![it-worked](https://cloud.githubusercontent.com/assets/218624/5041334/3c1ba510-6b74-11e4-9964-5b6752ae5746.png)

Next, [create your models](https://docs.djangoproject.com/en/dev/intro/tutorial01/#creating-models).

Add app to the `INSTALLED_APPS` tuple in your project’s `settings.py`:

```python
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'baz',
)
```

In a new terminal window/tab, `cd` to your project folder and run:

```bash
$ python manage.py makemigrations baz
# 0001 is migration number which you see output from above command:
$ python manage.py sqlmigrate baz 0001
# Check to make sure all is good:
$ python manage.py check
# Update your models:
$ python manage.py migrate
```

If you get any errors, fix ’em and repeat steps above.

If all is good, restart the development server in the other window:

```bash
$ python manage.py runserver
```

That’s it! Up next, the admin.

Run:

```bash
$ python manage.py createsuperuser
```

… and follow the on-screen instructions.

Log in to the development server‘s admin site: <http://127.0.0.1:8000/admin>

You should be able to navigate your app‘s models. Click around. Check it out. :+1: 

If you see any form labels that are **bold**, that means they are **required**; if you don’t want that, then go back to your model and add `null=True, blank=True` to those fields to make them not required. For example:

```python
part_number = models.IntegerField(null=True, blank=True,)
```

If you notice that your model fields are not very well organized (like, the description field is on the top), well, we can fix that too! Crack open `admin.py`.


