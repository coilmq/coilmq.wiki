#summary A guide to getting up and running with CoilMQ.
#sidebar ProjectNavigation

Install
=======

Easiest
-------

CoilMQ is available on PyPI; as such, the simple way to get started is:

    shell$ easy_install CoilMQ

Still Pretty Easy
-----------------

Alternatively, If you prefer, you can [download a release](http://code.google.com/p/coilmq/downloads/list) and build it manually.

    shell$ tar zxvf CoilMQ-0.1.tar.gz
    shell$ cd CoilMQ-0.1
    shell$ python setup.py install

Suggestion: virtualenv
----------------------

Whether installing the Egg or building from source, it is often a convenient and wise idea to install software into a virtual environment.

Since CoilMQ uses the [Distribute](http://pypi.python.org/pypi/distribute/) setuptools replacement, you will want to use [virtualenv](http://pypi.python.org/pypi/virtualenv/) >= 1.4 with the `--distribute` option:

    shell$ virtualenv --distribute --no-site-packages env
    shell$ source env/bin/activate
    (env) shell$ easy_install CoilMQ

Start Server
============

Assuming that your Python scripts install into a location on your path, you should be able to simply type:
{{{
shell$ coilmq
}}}

to start a basic STOMP server (using default values).  Type `coilmq -h` to see other options.  (See [CommandlineReference] and [ConfigurationReference] for more details on how to configure CoilMQ.)

Start Using
===========

Grab a [STOMP client](StompClients) and start interacting with the server!