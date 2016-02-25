#### Contents

* [[system.workerCount|Editing II.1.a. system#systemworkercount]]
* [[system.log.targets|Editing II.1.a. system#systemlogtargets]]
* [[system.log.maxSize|Editing II.1.a. system#systemlogmaxsize]]
* [[system.log.backups|Editing II.1.a. system#systemlogbackups]]
* [[system.log.middleware.before|Editing II.1.a. system#systemlogmiddlewarebefore]]
* [[system.log.middleware.excludes|Editing II.1.a. system#systemlogmiddlewareexcludes]]
* [[system.log.middleware.verbosity|Editing II.1.a. system#systemlogmiddlewareverbosity]]
* [[system.fileDownloadProxy|Editing II.1.a. system#systemfiledownloadproxy]]
* [[system.fileDownloadProxyAuth|Editing II.1.a. system#systemfiledownloadproxyauth]]
* [[system.tmpPath|Editing II.1.a. system#systemtmppath]]
* [[system.searchLimit|Editing II.1.a. system#systemsearchlimit]]
* [[system.regenerateCacheOnStartup|Editing II.1.a. system#systemregeneratecacheonstartup]]
* [[system.redis|Editing II.1.a. system#systemredis]]

#### Options

##### `system.workerCount`

Worker process count.

Defaults to CPU core count (it is the optimal value and sould not be changed normally).

##### `system.log.targets`

An array of log targets.

Defaults to `["console", "file"]`.

Possible array values:

* `"console"`
* `"file"`

`log4js` is used for logging. Log files are stored in the `logs` directory (`logs/ololord.log`).

##### `system.log.maxSize`

Maximum log file size.

Defaults to `1048576` (1 MB).

If a log file exceeds maximum size, it is renamed (`ololord.log.1`), and a new empty `ololord.log` file is created.

##### `system.log.backups`

Number of renamed log files to keep.

Defaults to `100`.

##### `system.log.middleware.before`

Point of logging at the middleware level.

Defaults to `"ddos"`.

Possible values:

* `"all"` Log immediately when an incoming request fires (not recommended; use for debug purposes only).
* `"ddos"` Log after the request IP address has been mormalized, and before the DDoS protection middleware is reached (recommended).
* `"static"` Log after the request has passed DDoS protection middleware, and before static content serving middleware is reached (recommended if a DDoS attack causes log files to become pollutted with denied requests).
* `"middleware"` Log after the request has passed static content serving middleware, and before other middlewares are reached (recommended if static content request logs pollute the log file too much).
* `"request"` Log after the request has passed all middlewares, and before an Express handler is reached.

##### `system.log.middleware.excludes`

An array of paths which must not be logged.

Defaults to `[]` (an empty array).

Example (exact string matching):

```
{ "string": "/action/deletePost" }
```

Example (regular expression matching):

```
{
    "regexp": "^/action/create[a-z]+$",
    "flags": "i"
}
```

##### `system.log.middleware.verbosity`

Logging verbosity.

Defaults to `"ip"`.

Possible values:

* `"all"` Log everything: the IP address, the path, the query, and the `POST` request form fields (if the request method is `POST`). **Note:** the forms fields are parsed only once.
* `"query"` Log the IP address, the path, and the query.
* `"path"` Log both the IP address and the path.
* `"ip"` Log only the IP address.

##### `system.fileDownloadProxy`

A proxy used to download files attached as URLs. Helps to hide the server IP address.

By default, no proxy is used.

Format: `<domain/IP>[:port]`.

##### `system.fileDownloadProxyAuth`

Proxy authentication data for `system.fileDownloadProxy`.

By default, no proxy authentication is used.

Format: `<username>[:password]`.

##### `system.searchLimit`

Maximum post count returned when searching for posts. Used to prevent heavy search requests.

Defaults to `100`.

##### `system.tmpPath`

Path to a temporary directory. Cache and form parsing data is stored there. The path must be absolute.

Defaults to `./tmp` subdirectory.

##### `system.regenerateCacheOnStartup`

Specifis whether to regenerate the cache on every statup, or not.

Defaults to `false`.

Useful when developing and changing data frequently.

##### `system.redis`

Redis configuration.

Default:

```
{
    "port": 6379,
    "host": "127.0.0.1",
    "family": 4,
    "password": "",
    "db": 0
}
```