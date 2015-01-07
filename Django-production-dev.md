I'm on a [WebFaction](https://www.webfaction.com/?aid=10444) server, using Apache, mod_wsgi 4.2.8/Python 3.4

---

### !!!!!!!!!!

### [USE Python3.4 `pyvenv`](https://github.com/mhulse/mhulse.github.io/wiki/WebFaction-Django-Python-tips-notes#pythons-venv)instead of the following

### !!!!!!!!!!

First, ssh to server and clone repo:

```bash
$ git clone https://mhulse@bitbucket.org/repower/repower.git
```

Next, [follow these steps](https://community.webfaction.com/questions/4253/simple-virtualenv-usage-with-django/10797) via the terminal:

```bash
$ PYTHONVER=3.3
$ PYTHON=python${PYTHONVER}
$ mkdir -p $HOME/{bin,tmp,lib/$PYTHON,.virtualenvs}
$ easy_install-${PYTHONVER} pip
$ pip3 install virtualenv --no-use-wheel
$ pip3 install --install-option="--user" virtualenvwrapper --no-use-wheel
```

Add this to your `.bashrc` file:

```apache
# https://community.webfaction.com/questions/4253/simple-virtualenv-usage-with-django/10797
PATH="$HOME/bin:$PATH"
TEMP="$HOME/tmp"
alias python=${PYTHON}
export PYTHON=${PYTHON}
export WORKON_HOME="$HOME/.virtualenvs"
export VIRTUALENVWRAPPER_TMPDIR="$WORKON_HOME/tmp"
export VIRTUALENVWRAPPER_VIRTUALENV=`which virtualenv`
export VIRTUALENVWRAPPER_VIRTUALENV_ARGS='--no-site-packages'
export VIRTUALENVWRAPPER_PYTHON=`which python3`
export PIP_VIRTUALENV_BASE=$WORKON_HOME
export PIP_RESPECT_VIRTUALENV=true
if [[ -r `which virtualenvwrapper.sh` ]]; then
	source `which virtualenvwrapper.sh`
else
	echo "WARNING: Can't find virtualenvwrapper.sh"
fi
```

And reload things:

```bash
source $HOME/.bashrc
hash -r
```

Make a `virtualenv`:

```bash
$ mkvirtualenv --python=/usr/local/bin/python3 repower --no-site-packages
```

Add a `sitecustomize.py` to your `virtualenv`:

```bash
$ touch ~/.virtualenvs/repower/sitecustomize.py
```

While you're in there, append this to the `activate` file inside your virtualenv:

```apache
export DJANGO_SETTINGS_MODULE="repower.settings.production"
echo $DJANGO_SETTINGS_MODULE
```

Activate your virtualenv:

```bash
$ workon repower
```

---

Navigate to your version controlled git-installed project and run:

```bash
$ pip3 install -r requirements.txt
```

Restart apache:

```bash
$ ../apache2/bin/restart
```

Right about now is a good time to ssh into the server via a new terminal tab and run:

```bash
$ tail -f logs/user/error_repower.log
```

Keep this tab open and keep tabs on server errors as this will help you debug your setup.

### Application setup

In the WebFaction control panel, setup a `mod_wsgi 4.2.8/Python 3.4` application and assign it to a website.

In terminal, navigate to your app and delete the `htdocs` folder:

```bash
$ rm -r htdocs
```




### Links

- [mbrochh / install_venv.sh](https://gist.github.com/mbrochh/8826147)