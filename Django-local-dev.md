### [Use `pyvenv`](https://github.com/mhulse/mhulse.github.io/wiki/WebFaction-Django-Python-tips-notes#pythons-venv) instead of `virtualenvwrapper`.

---

Before installation, check your python version and path for comparison’s sake.

Details here:

[Homebrew and Python](https://github.com/mxcl/homebrew/wiki/Homebrew-and-Python)

Install Python `3.x` using Homebrew:

```bash
# List available packages:
$ brew search python
# Install python3 package:
$ brew install python3
# Check python version:
$ python3 --version
```

Cool factor: `pip3` comes with `$ brew install python`! Nice!

**IMPORTANT:** Python `3.x` comes with `pip3`. Python `2.x` comes with plain ol’ `pip`. **If using Python `3.x`, use `pip3`**.

Now you could check/compare stuff by running:

```bash
$ which python
/usr/bin/python
```

The above is the brew python.

... or:

```bash
$ python3
Python 3.4.2 (default, Oct 19 2014, 17:55:38) 
[GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.54)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```

... which will start the interactive python interpreter and show you the version number (among other things).

Also, this:

```bash
$ brew info python3
```

... will give you lots of details as well.

Next, install `virtualenv` and `virtualenvwrapper`.

Some good instructions found here:

[Installing Pip, Virtualenv & VirtualenvWrapper on OS X](https://jamiecurle.co.uk/blog/installing-pip-virtualenv-and-virtualenvwrapper-on-os-x/)

```bash
pip3 install virtualenv 
```

Once done, you can see if it’s installed via:

```bash
$ pip3 freeze
```

You can also type:

```bash
$ which virtualenv
/usr/local/bin/virtualenv
```

... or:

```bash
$ virtualenv
You must provide a DEST_DIR
Usage: virtualenv [OPTIONS] DEST_DIR
...
```

Next, install `virtualenvwrapper`:

```bash
pip3 install virtualenvwrapper
```

Once that’s complete, check out what’s installed globally:

```bash
$ pip3 list
argparse (1.3.0)
pbr (0.10.3)
pip (1.5.6)
setuptools (2.1)
six (1.8.0)
stevedore (1.1.0)
virtualenv (1.11.6)
virtualenv-clone (0.2.5)
virtualenvwrapper (4.3.1)
```

Now, setup your `virtualenvs` folder.

```bash
cd; mkdir .virtualenvs
```

Add these lines to your `.bash_profile`:

```bash
# Python virtual environments:
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_VIRTUALENV=`which virtualenv`
export VIRTUALENVWRAPPER_VIRTUALENV_ARGS='--no-site-packages'
export VIRTUALENVWRAPPER_PYTHON=`which python3`
export PIP_VIRTUALENV_BASE=$WORKON_HOME
export PIP_RESPECT_VIRTUALENV=true
if [[ -r /usr/local/bin/virtualenvwrapper.sh ]]; then
  #source /usr/local/bin/virtualenvwrapper.sh
  source `which virtualenvwrapper.sh`
else
  echo "WARNING: Can't find virtualenvwrapper.sh"
fi
```

Open a new terminal window and type:

```bash
$ mkvirtualenv
```

... to see if everything is setup properly.

Now, navigate to your local development location:

```bash
$ cd dev/
```

Make virtual environment:

```bash
$ mkvirtualenv FOO --no-site-packages
# Python 3:
$ mkvirtualenv --python=/usr/local/bin/python3 FOO --no-site-packages
```

This will create and activate the environment.

Check Python version:

```bash
$ python -V
Python 3.4.2
```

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
$ pip3 install django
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

Here’s what things should look like now:

```bash
FOO/
  └──manage.py
  └──baz/
      └──migrations/
      └──__init__.py
      └──admin.py
      └──models.py
      └──tests.py
      └──views.py
  └──FOO/
      └──__init__.py
      └──__init__.py
      └──settings.py
      └──urls.py
      └──wsgi.py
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

**Don’t forget to start your [Postgres database](http://postgresapp.com/)!**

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

There’s a ton you can do here. More than I can list. [Here’s the docs](https://docs.djangoproject.com/en/dev/ref/contrib/admin/).

One example would be an “inline” model (this means, having one model show inside another model, which allows you to add an unlimited (by default) number of child entries inside of another model.

For example, here’s a mode:

```python
class Quote(Base):
    
    name = models.CharField(max_length=255, blank=True)
    
    quote = models.ForeignKey('Lead', blank=True, null=True,)
```

In `admin.py`, do this:

```python
from django.contrib import admin
from baz.models import *

class QuoteAdminInline(admin.TabularInline):
    
    #----------------------------------
    # Fields:
    #----------------------------------
    
    fields = (
        'name',
        'notes',
    )
    
    model = Quote
    
    extra = 1

class LeadAdmin(admin.ModelAdmin):
    
    inlines = [
        QuoteAdminInline,
    ]

class QuoteAdmin(admin.ModelAdmin):
    
    pass

admin.site.register(Lead, LeadAdmin)
admin.site.register(Quote, QuoteAdmin)
```

Now you should get this:

![screen shot 2014-11-13 at 11 11 40 pm](https://cloud.githubusercontent.com/assets/218624/5042471/7f31c260-6b8a-11e4-806b-21f40ec56026.png)

That‘s an inline model. You can now add as many dynamic entries as you want. :+1: