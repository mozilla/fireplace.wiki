If you want to run Fireplace locally in a way that's similar to
production, you can use [nginx](http://nginx.org/).
This snippet is an ``nginx.conf`` example. You'll probably want to
edit the port numbers to match your own configuration.

Snippet:

```nginx
http {
    ...
    server {
        # Listening on port 80 is nice but you have to start nginx
        # with the right permissions.
        listen       80 default;
        # Set a host name. You also have to alias this host to
        # 127.0.0.1 in /etc/hosts
        server_name  fireplace.local;

        location /mozpay/ {
            # This is an optional alias to your local Webpay server
            # so you can process payments.
            proxy_pass http://localhost:8000;
            proxy_set_header Host $host;
        }

        location / {
            # This is an alias to the local Fireplace server (damper)
            # to mimic a hosted Fireplace.
            proxy_pass http://localhost:8675;
            proxy_set_header Host $host;
        }

        location /developers/ {
            # This is an optional alias to your local Zamboni so
            # you can use the DevHub.
            proxy_pass http://localhost:8002;
            proxy_set_header Host $host;
        }

        location /users {
            # Allows login to work on the devhub.
            proxy_set_header Host $host;
            if ($http_referer ~ '^http://[^/]*?/developers|login|reviewers') {
                proxy_pass http://localhost:8002;
                break;
            }
            proxy_pass http://localhost:8675;
        }

        location /reviewers/ {
            # This is an optional alias to your local Zamboni so
            # you can use the reviewer tools.
            proxy_pass http://localhost:8002;
            proxy_set_header Host $host;
        }

        location /login {
            # This is an optional alias to your local Zamboni so
            # you can log in :)
            proxy_pass http://localhost:8002;
            proxy_set_header Host $host;
        }

        location /logout {
            # This is an optional alias to your local Zamboni so
            # you can log out :)
            proxy_pass http://localhost:8002;
            proxy_set_header Host $host;
        }

        location /media {
            # Conditional proxying of media for devhub (Zamboni) and fireplace.
            proxy_set_header Host $host;
            if ($http_referer ~ '^http://[^/]*?/(login|logout|developers|reviewers|media/css/mkt|media/css/devreg)') {
                proxy_pass http://localhost:8002;
                break;
            }
            proxy_pass http://localhost:8675;
        }

        location /tmp {
            # Serve uploaded images from Zamboni.
            proxy_set_header Host $host;
            proxy_pass http://localhost:8002;
        }

        location /jsi18n.js {
            # This serves i18n from Zamboni.
            proxy_set_header Host $host;
            proxy_pass http://localhost:8002;
        }
    }
}
```