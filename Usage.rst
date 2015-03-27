Usage
-----

.. sourcecode:: bash

    $ geolocate -h
    usage: geolocate.py [-h] [-s] [-v {0,1,2,3}] [-l] [-p [locator [locator ...]]]
                        [-d] [-r] [-u account_id] [-w account_password] [-i] [-k]
                        ["text to parse"]

    Locate IP adresses in given text.

    positional arguments:
      "text to parse"       Text to analyze surrounded by double quotes.

    optional arguments:
      -h, --help            show this help message and exit
      -s, --stream          Program will analyze piped output from another
                            program.
      -v {0,1,2,3}, --verbosity {0,1,2,3}
                            0-3 The higher the more geodata.
      -l, --show_enabled    Show enabled locators ordered by preference.
      -p [locator [locator ...]], --set_preference [locator [locator ...]]
                            Set preferred locator order.
      -d, --show_disabled   Show disabled locators.
      -r, --reset           Restore default locator order.
      -u account_id, --set_user account_id
                            Set user for webservice database access.
      -w account_password, --set_password account_password
                            Set password for webservice database access.
      -i, --show_user       Show user configured for webservice access.
      -k, --show_password   Show password configured for webservice access.

    This program is possible thanks to Maxmind GeoIP database
    <http://www.maxmind.com> and their API.

Geolocate can be run in *two main modes*:

* **Stream mode**: used to parse piped output from other programs. This mode is
  activated when program is called with *-s/--stream flag*. Be aware that when
  stream mode is called you are supossed to redirect another program output
  to geolocate input (usually with a pipe). And example of an stream mode run
  could be next one:

.. sourcecode:: bash

    $ traceroute -n www.google.com | geolocate -v 3 -s
    traceroute to www.google.com (216.58.210.164 [North America | United States | Mountain View | 37.419200000000004, -122.0574]), 30 hops max, 60 byte packets
    1  * * *
    2  * * *
    3  * * *
    4  * * *
    5  * * *
    6  5.53.1.82 [Europe | Spain | Unknown city | 40.0, -4.0]  12.277 ms  9.252 ms  8.790 ms
    7  209.85.252.150 [North America | United States | Mountain View | 37.419200000000004, -122.0574]  19.491 ms  16.614 ms  16.687 ms
    8  216.239.50.27 [Europe | United Kingdom | Unknown city | 51.5, -0.13]  16.614 ms  16.010 ms  16.025 ms
    9  216.58.210.164 [North America | United States | Mountain View | 37.419200000000004, -122.0574]  15.988 ms  14.372 ms  14.321 ms

* **Text mode**: used to parse a given string of text. This text string is given
  as a positional argument to geolocate. Surround your text string with quotes
  to avoid problems with whitespaces. And example of a text mode run could be the
  next one:

.. sourcecode:: bash

 $ geolocate "216.58.210.132" -v 3
 216.58.210.132 [North America | United States | Mountain View | 37.419200000000004, -122.0574]

Be aware that stream and text mode are alternatives, you cannot use both of them
in the same run.

You can set the detail level you want for your geoposition data, through **-v/--verbosity flag**.
You have 4 detail levels, being 0 the coarsest as it gives only the IP address
continent. Level 3 is the finest as it gives Latitude-Longitude coordinates of
IP address. Use Level 2 for country detail level and level 3 for city detail level.

At this point of its development, geolocate uses only Maxmind's geodata. It's
planned to use more geodata sources in future. This geodata sources will be integrated
as *locators*. Till that happens you only have **two available locators**:

* **geoip2_webservice**: Used to access Maxmind's webservice API. Access to this database is
  supossed to be more accurate and updated, but you'll need to have a paid account on Maxmind
  website. If you have a valid Maxmind account, configure its user_id and license_key using
  *--set_user* and *--set_password* flags.
* **geoip2_local**: Used to query a local database file downloaded from Maxmind website.
  This is the free database provides by Maxmind, but it's not supposed to be as accurate and
  updated as webservice database. You don't need user or password to query this database.
  Nevertheless, be aware that Maxminds local databases are updated on the first Tuesday
  of each month, so geolocate downloads a new local database each 35 days. If geodata for
  an IP address is changed during those 35 days, you will miss those changes until Maxmind
  updates their local database file.

If you have a valid Maxmind account, geoip2_webservice locator is strongly recommended.
To be sure geoip2_webservice is queried before geoip2_local you can **set preference order**
through *-p/--set_preference* flag. An example:

.. sourcecode:: bash

    $ geolocate --set_preference geoip2_webservice geoip2_local
    $ geolocate --show_enabled
        Enabled locators:
        geoip2_webservice
        geoip2_local

This way geoip2_local won't be queried unless geoip2_webservice is unreachable.

If you omit any locator when setting preference, omitted locator will get disabled.
A disabled locator won't be queried ever. You can see a list of disabled locators
using *--show_disabled* flag:

.. sourcecode:: bash

    $ geolocate --set_preference geoip2_webservice
    $ geolocate --show_enabled
        Enabled locators:
        geoip2_webservice
    $ geolocate --show_disabled
        Disabled locators:
        geoip2_local

You can re-enable a disabled locator including it in a *--set_preference* locator
list or resetting geolocate locator list to its defaults with its *--reset* flag:

.. sourcecode:: bash

    $ geolocate --show_enabled
        Enabled locators:
        geoip2_webservice
    $ geolocate --set_preference geoip2_webservice geoip2_local
    $ geolocate --show_enabled
        Enabled locators:
        geoip2_webservice
        geoip2_local

Reset flag (*--reset*) changes locator list to its default order:

.. sourcecode:: bash

    $ geolocate --set_preference geoip2_local geoip2_webservice
    $ geolocate --show_enabled
        Enabled locators:
        geoip2_local
        geoip2_webservice
    $ geolocate --reset
    $ geolocate --show_enabled
        Enabled locators:
        geoip2_webservice
        geoip2_local

As it was said before, you can configure your webservices credentials using
*--set_user/--set_password* flags. You can see already configured credentials
using *--show_user/--show_password* flag:

.. sourcecode:: bash

    $ geolocate --set_user walter
    $ geolocate --set_password mitty
    $ geolocate --show_user
        User:
        walter
    $ geolocate --show_password
        Password:
        mitty

Of course, you can call geolocate help in any moment with *-h/--help* parameter.

Back to `Home page. <Home>`_
