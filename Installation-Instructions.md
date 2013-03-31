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


## install mysql_config

sudo apt-get install libmysqlclient-dev

then use mysql -uroot
create user 'polargraph'@'localhost' identified by 'polargraph';
create database polargraph;
grant all on polargraph.* to 'polargraph'@'localhost';
exit

## Install some libraries
The main difficulty is getting the right pySVG version as the classnames have changed :(
Install this using the following command:
    pip install http://pysvg.googlecode.com/svn/branches/oldclassnames/pySVG
(this installs a branch of the 0.2.2 version, with the old classnames)

Now, the rest can be installed from the requirements file:
    pip install -r requirements.txt

You'll also need to install pycairo to use cairosvg. Seems like the easiest way is to install it in the system path, and then link into the virtualenv:
    [[http://stackoverflow.com/questions/11491268/install-pycairo-in-virtualenv]]

## PyCAM

oh, and you'll also need to install pycam, and preferably make it appear at /usr/bin/pycam as that's hardcoded. 

Depending on OS, this might also mean ensuring that "inkscape" is on the path as a command line app. 

The good news is, you can sack off trying to build the hopelessly outdated GTK bindings. It'll fail if you just run "pycam" but if you try something like:
    pycam data/output/4_partial.svg --export-gcode tmp.gc --process-path-strategy=engrave
then that should work without GTK stuff installed.


## check the tests work

python manage.py test

## setup initial db

python manage.py syncdb

or (will remove all the old pngs, svgs, gcodes, destroy db, create db, create superuser, setup default pipelines)

python reboot.py

## Try running a server

    cd polargraphenergymonitor/testsite
    python manage.py runserver
    <then visit localhost:8000/admin or /polargraph>

If there are database problems, I've been trashing the DB and starting again, using this command:
    
python reboot.py