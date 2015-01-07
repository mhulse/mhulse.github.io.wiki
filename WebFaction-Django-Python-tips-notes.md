Misc. notes working my way through Django/Python dev setup on WebFaction.

---

### Default Python:

Add this to `.bash_profile`:

```bash
# Default Python
# http://docs.webfaction.com/software/python.html#creating-a-python-alias
alias python=python3.4
```

Reload your changes:

```bash
$ source ~/.bash_profile
```

---

### Python's `venv`

First, in your home directory, make:

```bash
$ mkdir -p ~/.virtualenvs
```

In your `.bash_profile`, add this:

```bash
# Default pyvenv
alias pyvenv=pyvenv-3.4
```

Create the environment:

```bash
$ pyvenv ~/.virtualenvs/repower
```

Activate:

```bash
$ source ~/.virtualenvs/repower/bin/activate
```

Deactivate (when activated):

```bash
$ deactivate
```

Note, `pip` comes with Python 3.4 pyvenv:

```bash
$ which pip
~/.virtualenvs/repower/bin/pip
```

Nice!

To make it quick, add an alias to your `.bash_profile`:

```bash
# Simplify pyvenv activation for "repower" environment:
alias repower='source ~/.virtualenvs/repower/bin/activate'
```

And then reload:

```bash
source ~/.bash_profile 
```

Now:

```bash
$ repower
```