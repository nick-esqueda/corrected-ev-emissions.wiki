# Developer Setup & Workflow

## Prerequisites

Make sure these are installed on your machine

* git

* python

* pyenv

  * For macOS

    * `brew install openssl readline sqlite3 xz zlib`

    * `brew install pyenv`

* pip

* pipenv

* node.js

## Python Dev Workflow

Setting up your dev environment:

```bash
cd backend
pyenv install 3.12.7  # Installs python via pyenv
pyenv global 3.12.7   # Sets the default version of python via pyenv
pip install pipenv    # Installs pipenv (run if not installed already)
pipenv install        # Creates a virtual environment and installs project dependencies (e.g. matplotlib)
```
Dev workflow

```bash
pipenv shell          # Activates the virtual environment. 
# Now you can run commands to run/interact with the project "inside" the virtual environment shell...
exit                  # Exits the virtual environment, when you want to return to the "normal" shell.
```
