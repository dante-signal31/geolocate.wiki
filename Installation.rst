Installation
============

Geolocate is programmed with Python 3.4, running it with any previous version
may not work completely or anything at all.

There are few ways to install geolocate in your system, but before any of them
you have to check your system has some application geolocate depends on:

- **Wget**: It's a console downloader found by default in many linux
  distributions. I plan to remove this dependency using python libraries, but
  until that happens you should check your system has wget tool installed. *HINT:*
  Try "wget -h" in your console to see if you already have it installed.
- **Gunzip**: It's a file decompressor for .gz files. It's used to open database
  files downloaded from Maxmind's website. I plan to remove this dependency using
  python libraries, but until that happens you should check your system has gunzip
  tool installed. *HINT:* Try "gunzip -h" in your console to see if you already
  have it installed.

Geolocate roadmap has including built-in features to make these dependencies
not necessary, but until that happens you should check these programs are
installed in your system prior to use geolocate.

The way you install geolocate depends on what you want to do with it and your
profile as programmer or general user.


The geolocate developer's way
-----------------------------

You're supposed to use this method if you want to contribute to geolocate with
new features, fixes or improvements. It's the way to access to geolocate's full
source code to mess with it.

If you are a hardened python programmer the method should be familiar to you:

1. Create a python virtual environment for geolocate. If you don't know what I'm
   speaking about read this tutorial about
   `python virtual environments <http://danteslab-eng.blogspot.com.es/2014/10/virtual-environments-for-real.html>`_.

2. Activate your virtual environment.

3. Clone Mercurial geolocate repository inside your python virtual environment.
   If you don't know how to play with Mercurial and Bitbucket repositories, please
   refer to this `Mercurial tutorial <http://danteslab-eng.blogspot.com.es/2014/01/keep-your-code-safe-mercurial-tutorial.html>`_.
   Your final command should look like this:

 .. sourcecode:: bash

  $ hg clone https://dante_signal31@bitbucket.org/dante_signal31/geolocate

4. Get into geolocate folder (where REQUIREMENTS.txt is) and install geolocate
   python package dependencies:

 .. sourcecode:: bash

  $ pip install -r REQUIREMENTS.txt

5. Run geolocate unit tests to check your development environment is fine. If all
   test are OK then you're on the road, if any one fails try to recheck your
   environment:

 .. sourcecode:: bash

  $ ./run_tests.py

If you have an improvement over geolocate existing source code you can include
it in source code main branch with a "pull request" with `Bitbucket <http://www.bitbucket.org>`_.
I will review your code and include it main code. If you want to know which
criteria I'm going to apply to decide whether apply your code or not, please
refer to `Contributions page <Contributions>`_.

This method is the only one that gives you geolocate unit tests, located in
geolocate/tests.

Be aware that if you are using this method and you want to run geolocate, you
should use glocate.py launcher or even better run geolocate from the same level
of setup.py doing "*python3 -m geolocate*".

The python developer way
------------------------

You may not want to improve geolocate but to integrate it in your own program.
In that case you can follow last method to clone main developing branch and copy
paste geolocate code in your own, but surely you would find more interesting to include
geolocate as a library. Actually you can do it as geolocate is included in `Python
Package Index <https://pypi.python.org/pypi>`_. If you have Python 3.4 installed
you just have to do:

.. sourcecode:: bash

 $ pip3 install glocate

Take note that **PyPI package name is glocate not geolocate**. Sadly, geolocate name
was already used by another package. Installed executable name is geolocate, as
shown in `usage page <Usage>`_.

If you have a python version under 3.4 you may have to install `pip <https://pypi.python.org/pypi/pip>`_ manually as
in those versions pip is not included by default in python distribution.

Usually is a good practice to place non-system python packages in your personal
directory. If you are not in a multiuser system where geolocate should be used
by everybody then you'd better follow good practice and use *--user* to place
package in your personal python packages folder:

.. sourcecode:: bash

 $ pip3 install --user geolocate

When you install python packages in your personal folder, we aware that you must
have configured your .profile file to include your personal python packages
in system PATH:

.. sourcecode:: bash

 $ pwd
 /home/dante
 $ cat .profile
 # ~/.profile: executed by the command interpreter for login shells.
 # This file is not read by bash(1), if ~/.bash_profile or ~/.bash_login
 # exists.
 # see /usr/share/doc/bash/examples/startup-files for examples.
 # the files are located in the bash-doc package.

 # the default umask is set in /etc/profile; for setting the umask
 # for ssh logins, install and configure the libpam-umask package.
 #umask 022

 # if running bash
 if [ -n "$BASH_VERSION" ]; then
    # include .bashrc if it exists
    if [ -f "$HOME/.bashrc" ]; then
        . "$HOME/.bashrc"
    fi
 fi

 # set PATH so it includes user's private bin if it exists
 if [ -d "$HOME/bin" ] ; then
     PATH="$HOME/bin:$PATH"
 fi

 # include in PATH Python packages installed through "pip3 --user".
 PATH=~/.local/bin:$PATH
 export PATH
 $

After adding your personal python packages path to global PATH for the first time
you'll have to relogin in your linux session to make changes to be propagated.

From that point on you can include geolocate modules as libraries in your code
with just an import.


The final user way
------------------

*This method is not available. I'm still working on it.*

This method is for the user that just want to use geolocate from the command line
to get geolocation data for IP addresses.

If you are in a Debian/Ubuntu linux system you have geolocate in main distribution
repositories. Say you use aptitude as your package management tool, then you just
should do to install geolocate:

.. sourcecode:: bash

 $ sudo aptitude install geolocate

From that point on you can call geolocate from command line, just call it with
"--help" parameter o refer to `usage page <Usage>`_ to learn how to use it.


Back to `Home page. <Home>`_
