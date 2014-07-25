========================
 The traad emacs client
========================

The emacs client for traad is provided by ``traad.el``. You can
install this manually or via emacs' package system. Currently the
traad package is only hosted in the `melpa
<http://melpa.milkbox.net/#>`_ repository. If you don't already have
melpa configured, you can add it to your package sources like this::

   (add-to-list 'package-archives '("melpa" . "http://melpa.milkbox.net/packages/"))

``traad.el`` depends on the following packages which you also need to
install if you don't already have them:

 * cl
 * deferred
 * json
 * request
 * request-deferred

Quickstart
==========

The basic process for using traad from emacs is like this:

 1. Configure ``traad.el`` to use the correct traad server program.

 2. Start a traad server using the ``traad-open`` function.

 3. Run various ``traad-*`` functions which communicate with the
    server.

 4. Stop the server with ``traad-close``.

In elisp that looks something like this::

    ; If you're using python3
    (set-variable 'traad-server-program "traad3")

    ; Start the server
    (traad-open "~/projects/killer_app")

After this the server is running. If you open the ``*traad-server*``
buffer, you'll be able to monitor the server's standard out.

Now open a file in that project,
move your cursor to something (a function name, variable name,
whatever) that you want to rename and run ``traad-rename``::

    M-x traad-rename

You'll be prompted for a new name, and after you enter it and press
return, the refactoring will be performed asynchronously.

After some amount of time (which depends on how big your project is),
traad will finish the refactoring. To actually *see* the refactoring's
effects you'll need to refresh the affected buffers. You can do this
manually, but you're probably better off using something like
``auto-revert-mode`` or the equivalent. (At some point I'd like to add
better support to ``traad.el`` for automatically reverting affected
buffers.)

That's about it! There are plenty of other traad commands
available. To explore them you can browse ``traad.el`` or use
``describe-function`` to look at all of the functions starting with
``traad-``.

Configuring traad
=================

There are two main modes in which emacs can interact with traad. The
first mode - *normal mode* - is where ``traad.el`` launches the traad
server and manages that process. In this mode, you typically don't
need to tell ``traad.el`` anything other than the path to the traad
program to use. It will find an open port and launch the process on
the local machine (obviously.)  This is done with the ``traad-open``
command.

The second mode - *explicit mode* - is where you've got an existing
traad process to which you'd like to connect. In this case you need to
tell ``traad.el`` which host and port to use, and you don't need to
use ``traad-open``.

What follows are the important ``traad.el`` configuration options.

``traad-host``
--------------

The ``traad-host`` variable is a string containing the host on which
the traad server is running. You typically only need to change this
for *explicit mode* where the server is already running on a machine
other than localhost. In *normal mode* ``traad-open`` will launch the
server on localhost, so ``traad-host`` should have its default value.

Note that ``traad-open`` effectively ignores ``traad-host`` and
blindly starts the server on localhost. As such, if ``traad-host`` is
set to something else when you call ``traad-open``, subsequent command
will be sent to the wrong host and will (probably) fail.

``traad-server-program``
------------------------

The ``traad-server-program`` variable is a string defining the
executable to use for the traad server. In some cases this can be left
at the default value of "traad", in which case the first "traad" found
in you path will be used.

In many cases, though, you will more than one traad server
installed. For example, you may have traad installed for Python 2 and
Python 3, or perhaps you'll have traad installed in several virtual
environments. To inform ``traad.el`` which to use, you will need to
change ``traad-server-program``. This variable is then used in
``traad-open`` to launch traad.

``traad-server-port``
---------------------

The ``traad-server-port`` variable is tells ``traad.el`` which port
argument to pass to ``traad-server-program`` in ``traad-open``. The
default value of 0 means to simply select any available port, and this
is often precisely what you want.

Note that ``traad-server-port`` *only* indicates the argument to pass
to the traad server on startup. It is *not* modified to contain the
actual selected port; that value is stored in
``traad-server-port-actual``.

``traad-server-port-actual``
----------------------------

The ``traad-server-port-actual`` variable is set by ``traad-open``
once it determines which port is being used by the traad server. This
variable is then used by ``traad.el`` to send messages to the traad
server, and you can check it yourself to see which port the server is
using. Again, you should *not* check ``traad-server-port`` to find the
actual port on which the server is running.

Likewise, in *explicit mode* you need to manually set
``traad-server-port-actual`` so that ``traad.el`` can communicate
properly with your traad server.

``traad-server-args``
---------------------

This is a list of other arguments to pass to the traad
server. Typically you use this control the verbosity of the server.
