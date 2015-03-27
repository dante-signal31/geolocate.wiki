Recommendations
===============

Some miscellaneous recommendations you should have in mind when you use Geolocate.


Running unit tests
------------------

MaxMind has a rate limit per day to download their database. If you exceed that
limit you are forbidden for 24 hours to download any further. Usually this is
not a problem when you run Geolocate as a user because it downloads database one
time each 35 days.

Problem appears when you want to develop improvements or fixes for Geolocate source
code and you try to run its unit tests. There are many tests that tries to download
database so you can get blocked by MaxMind if you run the entire test set in one
shot. To avoid that, download manually `MaxMind database
<http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz>`_,
put it in a local folder and launch a local http server pointing to that folder.
Python has a built in mini-server really perfect for this task:

.. sourcecode:: bash

 $ mkdir mm_database
 $ cd mm_database
 mm_database $ wget http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz
 mm_database $ python3 -m http.server 2014

Next you have to be sure that your code downloads geolocation database from your
own local database and not from MaxMind one. To do that look for DEFAULT_DATABASE_DOWNLOAD_URL
definition in config.py, comment definition that point to MaxMind server and
uncomment that points to localhost.

After you have made all your developments and all is ready for pull request, check
that DEFAULT_DATABASE_DOWNLOAD_URL definition is in its original state.


Back to `Home page. <Home>`_