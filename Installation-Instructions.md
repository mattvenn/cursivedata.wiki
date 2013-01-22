This is a record of how I installed the server on a new machine with python 2.7 and pip installed

## Setup a virtual environment

Install virtualenv and virtualenvwrapper:

    sudo pip install virtualenv
    sudo pip install virtualenvwrapper

Add some useful setup to my .bashrc and source it

    export VIRTUALENVWRAPPER_PYTHON=/opt/local/bin/python2.7
    export WORKON_HOME=$HOME/.virtualenvs
    source /opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/virtualenvwrapper.sh

Now create the virtual environment:

    mkvirtualenv polarsite
    workon polarsite

## Checkout the source

    mkdir $PROJECT_DIR
    cd $PROJECT_DIR
    git clone git@github.com:mattvenn/polargraphenergymonitor.git

## Install some libraries
The main difficulty is getting the right pySVG version as the classnames have changed :(

    pip install http://pysvg.googlecode.com/svn/branches/oldclassnames/pySVG 
    pip install Django
    pip install ipython
    pip install django-tastypie
    pip install requests
    pip install pytz
    pip install cairosvg
    pip install django-jsonfield

You'll also need to install pycairo to use cairosvg. Seems like the easiest way is to install it in the system path, and then link into the virtualenv:
    [[http://stackoverflow.com/questions/11491268/install-pycairo-in-virtualenv]]

## Try running a server

    cd polargraphenergymonitor/testsite
    python manage.py runserver
    <then visit localhost:8000/admin or /polargraph>

If there are database problems, I've been trashing the DB and starting again, using this command:
    
    rm db/testsite.sqlite; python manage.py syncdb --noinput; python manage.py createsuperuser --username=admin --email=joe@example.com ; python manage.py runserver

You still have to put the password in by hand, but it's the quickest way I've found to reset the DB.