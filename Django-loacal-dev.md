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
$ python manage.py startapp leads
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

