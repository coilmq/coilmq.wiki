```
Usage: coilmq [options]

Options:
  -h, --help            show this help message and exit
  -c FILE, --config=FILE
                        Read configuration from FILE. (CLI options override
                        config file.)
  -b ADDR, --host=ADDR  Listen on specified address (default 127.0.0.1)
  -p PORT, --port=PORT  Listen on specified port (default 61613)
  -l FILE, --logfile=FILE
                        Log to specified file (unless logging configured in
                        config file).
  --debug               Sets logging to debug (unless logging configured in
                        config file).
  -d, --daemon          Run server as a daemon (default False).
  -u UID, --uid=UID     The user/UID to use for daemon process.
  -g GID, --gid=GID     The group/GID to use for daemon process.
  --pidfile=FILE        The PID file to use.
  --umask=MASK          Umask (octal) to apply for daemonized process.
  --rundir=DIR          The working directory to use for the daemonized
                        process (default /).
```

Note that when options are specified on the commandline and in a config file, the options on the commanline will typically override.  The one exception is logging; if you add `[logging]` info to your config file, that will take precedence over the `--logfile` and `--debug` parameters.

**Notes about running as daemon**

We are using the [python-daemon](http://pypi.python.org/pypi/python-daemon/) package to handle the daemonization.  This has a few behaviors (more related to general unix daemons) that you should probably be aware of:
* You will have to run as root if you want to use non-high ports (on unix).
* The forking will close stderr and stdout.  This can make errors in logging configuration very hard to diagnose (because you have no logging).  Specifically note that if you are not running as `root` you need to be aware that the working directory is set to / by default; this means, for example, that if you are trying to log to `./coilmq.log` you will likely get a daemon that immediately (and quietly) terminates.  **Use syslog.**