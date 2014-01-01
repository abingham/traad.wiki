Traad is a client-server approach to using the
`rope <http://rope.sourceforge.net/>`_ Python refactory library. It
involves two basic components:

 1. An XMLRPC server exposing the rope API, and
 2. Client libraries (currently just emacs lisp) for talking to the
    server

The hope is that this approach will make it easier - at least in some
cases - to use rope from various other tools.

Starting places
===============

 * `Installation <wiki/installation.rst>`_
 * `Basic usage <wiki/basic_usage.rst>`_
 * `Using with virtualenv <wiki/virtualenv.rst>`_
 ..
    * `The traad server <wiki/traad_server.rst>`_
    * `Emacs lisp API <wiki/elisp.rst>`_
