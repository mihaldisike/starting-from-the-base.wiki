     server {
        listen *:80;
        server_name domain.local;
        root /srv/www/domainlocation;
        include /etc/nginx/php;
        access_log /var/log/nginx/domain.log postdata;
        error_log /var/log/nginx/domain.err;

        client_max_body_size 60M;

        location ~ /ajax {
                add_header Access-Control-Allow-Origin *;
                proxy_pass http://127.0.0.1:8081$request_uri;
        }

        location ~ \.php$ {
            try_files $uri =404;
            fastcgi_pass   127.0.0.1:9000;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }

    }