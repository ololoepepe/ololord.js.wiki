# Launching and quiting

Launching ololord.js is pretty simple:

```
./app.js
```

To quit the application, you may either type:

```
quit
```

or:

```
q
```

or press `Ctrl+C` (the latter is **not recommended**).

# Specifying configuration file

By default, the `./config.json` configuration file is used. You may specify any other configuration file as a command line option. The path may be relative:

```
./app.js ./custom-config.json
```

or absolute:

```
./app.js /etc/config/ololord.js/custom-config.json
```

If the file specified does not exist, the very default configuration will be used (the application may not even be accessible with a browser in that case). See also: [[I.4. Basic configuration|I.4. Basic configuration]] and [[II.1. Configuration|II.1. Configuration]].