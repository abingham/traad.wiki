Usage
=====

The generally intended use of traad is via some client environment,
e.g. from emacs. The traad server can, of course, be run on its own,
but in general your interaction with traad will be via some other
higher-level tool which manages a traad process on your behalf.

Python server
-------------

The traad HTTP server is written in Python. When traad is installed,
it installs a program called (shockingly) ``traad`` which is the
server program. The basic usage of the server, should you choose to
run it standalone, is:

  usage: traad [-h] [-p, --port N] [-V, --verbose] P

  positional arguments:
    P              the directory containing the project to server

  optional arguments:
    -h, --help     show this help message and exit
    -p, --port N   the port on which the server will listen
    -V, --verbose  print debug information

You can get this information by running ``traad --help``.

emacs
-----

The first thing you need to do to use traad (once it's installed) is
to open a project. A traad project is exactly analogous to a rope
project, in that it's just a collection of Python files under some
top-level directory. To open a traad project, use ``traad-open``::

  (traad-open "~/my_python_project")

This will start a traad server. Once the project is open, you can
start interacting with it using other traad functions. For example, to
rename a class, function, etc., just put the point (i.e. your cursor)
over the name you want to change, and then run ``traad-rename``. You
will be prompted for the new name, after which rope will run that
refactoring.

In general, you'll probably want to configure emacs to automatically
refresh buffers for you. This way the changes caused by the
refactorings will appear in your buffers. See the ``auto-revert-mode``
support in emacs.

See `the emacs client page <wiki/elisp>`_ for more information.
