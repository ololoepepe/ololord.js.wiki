This is an example nginx configuration.

Pay attention to the `proxy_http_version 1.1;` and `proxy_set_header Connection "";` lines: that lines are required to keep the connection between nginx and ololord.js alive, thus speeding up the application and making users online count statistics work.

Also note, that static content is served by nginx (the `root /ololord.js/public;` and `try_files $uri $uri/index.html @ololord;` lines).

```
user root;
worker_processes 1;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    client_max_body_size 50m;

    upstream backend {
        server 127.0.0.1:8080;
        keepalive 1024;
    }

    server {
	listen       80 default_server;
        server_name  allchan.su;

        keepalive_timeout 360;

        location / {
            root /ololord.js/public;
            try_files $uri $uri/index.html @ololord;
        }

	location @ololord {
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header X-Client-IP $remote_addr;
            proxy_pass http://backend;
        }
    }
}
```