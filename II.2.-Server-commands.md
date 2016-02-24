# Commands

## ```quit``` or ```q```

Quit the application. ```process.exit(0);```

## ```set <path> [value]```

Set an option (```config.json```). If ```value``` is not specified, you will be prompted to enter it.

Example: ```set system.workerCount 2```

## ```get <path>```

Print an option (```config.json```).

Example: ```get system.workerCount``` Output: ```2```.

## ```remove <path>```

Remove option (```config.json```).

## ```uptime```

Shows for how long the server has been running. The format is:

```
<days> <hours>:<minutes>:<seconds>
```

## ```add-superuser```

Register a superuser. You will be prompted to enter a password or a password SHA-1 hash (recognized automatically), and optionally a list of IP addresses (they are used to prevent performing ```delall``` on the uperuser).

## ```remove-superuser```

Removes a superuser from the databas. You will be prompted to enter a password or a password SHA-1 hash (recognized automatically).

## ```reload-templates```

Closes all workers (existing connections are closed) and reloads the templates (including the template partials). After that, opens workers for connections again. Useful when you update some partials or add new one(s).

## ```rerender-posts [board]```

Closes all workers (existing connections are closed) and rerenders all posts. After that, regenerates the cache. Then opens workers for connections again. Useful when there have been changes in the parser and you want to update existing posts. If ```board``` is specified, only posts on this board will be rerendered.

## ```stop```

Closes all workers, preventing incoming connections. Existing connections are closed.

## ```start```

Opens workers for connections if closed.

## ```regenerate```

Closes all workers (existing connections are closed) and rerenders all posts. After that, regenerates the cache. Then opens workers for connections again. Useful when cache bugs are detected. It's easier to just restart the application, though.

## ```rebuild-search-index```

Rebuilds post search index. Useful if the index was corrupted due to editing DB manually, or some bug.