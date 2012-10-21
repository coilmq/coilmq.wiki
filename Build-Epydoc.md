The API documentation for the project can be built using epydoc.  A configuration file is provided for your convenience.

These instructions assume that you have downloaded a (non-egg) coilmq package and are in the root directory of the uncompressed package.

```
shell$ easy_install epydoc
shell$ epydoc --config=docs/epydoc.cfg
```

The documentation will be built in `docs/api` directory.

You can also [view the current documentation online](API-Documentation).