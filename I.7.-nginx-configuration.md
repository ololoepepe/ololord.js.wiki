This is an example [nginx](http://nginx.org/) configuration.

```
user root; # It is recommended to set an approptriate user name here.

# The following dozen of lines are the default. Skip them to the "server" directive.

worker_processes 1;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    client_max_body_size 50m; # Limiting maximum request size

    upstream backend {
        server 127.0.0.1:8080;
        # You may add a backup server here. Please, refer to the nginx documentation
        keepalive 1024; # Required to keep the connection between nginx and ololord.js alive
    }

    server {
	listen       80 default_server;
        server_name  allchan.su;

        keepalive_timeout 360s; # Limiting keep-alive timeout to 6 minutes

        location /ws/ { # This is required for the WebSockets to work
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }

        location / {
            root /ololord.js/public; # nginx servers all static files
            try_files $uri $uri/index.html @ololord; # API requests are passed to ololord.js
        }

	location @ololord {
            proxy_http_version 1.1; # Required to keep the connection between nginx and ololord.js alive
            proxy_set_header Connection ""; # The same as the above
            # Important! If the following header is not set, IP address will always be 127.0.0.1.
            proxy_set_header X-Client-IP $remote_addr;
            proxy_pass http://backend;
        }
    }
}
```