Contributions
=============

Main ways to contribute to geolocate are:

- Donations.
- Development.


Donations
---------
If you like geolocate, and want to support its further development, consider a
**donation through Paypal**: |Donate|


Development
-----------

You can contribute with suggestions, issue reports or with new features and
improved source code. For all of them `Geolocate homepage
<https://bitbucket.org/dante_signal31/geolocate/>`_ is your main contact point
with Geolocate development.

To contribute with source code, just fork Geolocate default branch to your own
repository. When you have ended your modifications you can ask to include it in
main Geolocate repository through a pull request.

To be accepted into main Geolocate repository, your code has to follow some
conditions and style guides:

- Follow `PEP-8 <https://www.python.org/dev/peps/pep-0008/>`_ Python Style
  Guide.
- All code has to be covered by its corresponding unit tests. If your code is
  new include new unit tests into existing one. If your are modifying existing
  code you should pass existing unittests. Test coverage should be of 100%.
- Your function names should explain clearly what the function do. No
  abbreviations allowed in function names.
- Function should do one thing and one thing only. A function should have only
  one purpose. Of course, a function can have many steps but all of them should
  be focused to get function's goal, and every step should be actually
  implemented in it's own function.
- Functions should be short: 2 lines is great, 5 lines is good, 10 lines
  average, 15 poor.
- Code comments should be restricted only to explain design decisions instead
  of what code does. If you need comments to explain what your code is doing, that
  means your function are not properly named.
- Don't mix levels of abstraction in the same function, meaning that you should
  not call directly python API while other steps of your function call to your
  own custom functions. Instead of that wrap your call to API inside another
  custom function.
- Order your implementations so you can read your code from top to down.
- Reduce as far as possible the number of arguments you pass into functions.
  Functions with 1 argument are good, 2  are average and 3 is likely poor.
- Don't Repeat Yourself (`DRY <http://en.wikipedia.org/wiki/Don%27t_repeat_yourself>`_
  principle).
- Classes should be small.
- Classes should have only one reason to change (Single Responsibility
  Principle).
- Class attributes should be ideally used for all class methods. If you find
  attributes just used by an small subset of methods you should ask yourself if
  those attributes and methods could go in a separate class.
- Classes should be open for extension but close to modifications. That means
  that we incorporate new features by subclassing existing classes or adding
  methods to them but not modifying it existing behaviour.

This guidelines are intended to keep a coherence in Geolocate main code and make
it scalable and maintainable in the long term. Follow the guidelines and chances
will be on your side to see your code included in Geolocate main repository.


Back to `Home page. <Home>`_


.. |Donate| image:: images/btn_donateCC_LG.gif
            :target: https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=dante%2esignal31%40gmail%2ecom&lc=ES&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted

