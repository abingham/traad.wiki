==============
 Installation
==============

Traad installation involves both server and client components. Each is
discussed separately.

Python server components
------------------------

To install the Python parts of traad, just use the standard setup.py::

  cd <traad source directory>
  python setup.py install

This will install the server components, including the server program
``traad``.

emacs client components
-----------------------

To install the elisp components, copy ``elisp/traad.el`` into your
emacs load-path and call ``(require 'traad)`` somewhere in your emacs
startup. You can get more details in the documentation in ``traad.el``
itself.

You will also need to install ``request-deferred.el``, which you can get from
`here <https://github.com/tkf/emacs-request>`_. This, in turn, depends on
``request.el`` (from the same place) and ``deferred.el`` which you can get
from `here <http://github.com/kiwanami/emacs-deferred>`_.
