In the pi_server folder, there is a Django project which runs a simple webserver on a Pi connected to the cursive data board. The idea is to be easily able to draw with the polarbot by uploading GCode files. 

It's work in progress.

Here's how to set it up with Apache to auto start

---

* [Install apache](https://www.raspberrypi.org/documentation/remote-access/web-server/apache.md)
* Install mod-wsgi: `sudo apt-get install libapache2-mod-wsgi`
* Setup [Django as WSGI service]. Short version, edit `/etc/apache2/apache2.conf` and add this at the end, changing `/home/pi/cursivedata` for wherever you've installed the `cursivedata` code:

        WSGIScriptAlias / /home/pi/cursivedata/pi_server/pi_server/wsgi.py
        WSGIPythonPath /home/pi/cursivedata/pi_server:/home/pi/.virtualenvs/polarsite/lib/python2.7/site-packages

        <Directory /home/pi/cursivedata/pi_server/pi_server>
        <Files wsgi.py>
        #Require all granted    # If apache >= 2.4
        Allow from all          # If apache < 2.4
        </Files>