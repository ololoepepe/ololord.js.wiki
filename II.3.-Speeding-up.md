#### Serving static content with the help of an HTTP server

Consider the following [nginx](http://nginx.org/) configuration example (assuming ololord.js runs at the port `8080`):

```
user www-data; # It is recommended to set an approptriate user name here.

# The following ~30 lines are the default. Skip them to the "server" directive.

worker_processes  1;

error_log  /var/log/nginx/error.log;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
    # multi_accept on;
}

http {
    include       /etc/nginx/mime.types;

    access_log	/var/log/nginx/access.log;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;
    tcp_nodelay        on;

    gzip  on;
    gzip_disable "MSIE [1-6]\.(?!.*SV1)";

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    # Here we go!

    server {
        listen 80;

        location / {
            root /path/to/ololord.js/public;
            try_files $uri $uri/index.html @ololord;
        }

        location @ololord {
            # Important! If the following header is not set, IP address will always be 127.0.0.1.
            proxy_set_header X-Client-IP $remote_addr;
            proxy_pass http://127.0.0.1:8080;
        }
    }
}
```

All static data (HTML pages, thread JSON data, etc.) will be served by nginx. Only API calls will be propagated to the ololord.js process.

#### Multiple CPU cores

ololord.js scales very well if you increase the number of CPU cores. By default, one [Node.js worker process](https://nodejs.org/api/cluster.html) is spawned per CPU core. You may specify the number of worker processes using the configuration option:

```
{
    "system": {
        "workerCount": 2
    }
}
```

**Note:** Each worker process uses RAM, so the total required RAM increases each time you increase the worker process count.

#### RAM disk

Another way to improve ololord.js performance is storing temporary form parsing data on a RAM disk.

To create a RAM disk on UNIX-like OS, type the following in the console:

```
RAMDISK_MOUNT_PATH=/path/to/ramdisk # Something like "/mnt/ramdisk"
RAMDISK_SIZE=100M # Or more/less (note the "M" - it means "Megabytes")

mkdir $RAMDISK_MOUNT_PATH
chmod 777 $RAMDISK_MOUNT_PATH

mount -t tmpfs -o size=$RAMDISK_SIZE tmpfs $RAMDISK_MOUNT_PATH
```

Now specify the cache path in `config.json`:

```
{
    "system": {
        "tmpPath": "/path/to/ramdisk"
    }
}
```

For a small board with 1-2 posts/hour 100 MB will be pretty enough. For a large board with many boards and high posting speed you may need up to 1 GB of ramdisk space.