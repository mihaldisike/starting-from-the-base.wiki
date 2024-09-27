c/# thingstoremember
All  things that will help make life easier on linux


```
CTRL C
```

- use this command to cancel ongoing command line 
CTRL D - to exit command window

To have a web page we need to set three things 
- First the host or popularly know as domain name (on local computers remember to use only .local tld)
- Set up nginx config for the host name or domain name
- link to a root folder where website files will be stored


# Setting up domain or host name
- On a local computer you can set it in the /etc/hosts file. To do this you must be logged in as root on the terminal

```
kate /etc/hosts
```

- On a live/online server all you need to do is point record A (ip4 address) or AAAA(ip6 address) the domain name to the server's ip address

# Setting nginx config
Here is a sample configuration, first adapt the sample to your domain name and root folder. You can place hthe root folder anywhere you want but it is always important to use locations with accessible priviledge (in short wordrs dont use folders where only root has access, and dont adapt root folder by changing their folder permission to use them as server root, the calamity might be too much to handle)
Make sure the folder has these permission 



So create a folder to be ue in nginx root configuration

```
mkdir /srv/www/(nameofthefolder)
```

Set the right owner 

```
chown wwwrun:www /srv/www/(nameofthefolder)
```

Create nginx configuration
on local pc use kate instead on vi
```
kate /etc/nginx/vhost.d/websitename.conf
```

Adapt sample

```
server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/html;
    index index.php index.html index.htm;

    # Access and error logs
    access_log /var/log/nginx/wordpress_access.log;
    error_log /var/log/nginx/wordpress_error.log;

    # Handle .php files
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock; # Adjust the PHP version as needed
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Handle static files
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # Deny access to hidden files
    location ~ /\. {
        deny all;
    }

    # Deny access to XML-RPC
    location = /xmlrpc.php {
        deny all;
    }

    # Cache static files for 30 days
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|otf|eot)$ {
        expires 30d;
        add_header Pragma public;
        add_header Cache-Control "public, must-revalidate, proxy-revalidate";
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";

    # Enable Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    gzip_proxied any;
    gzip_vary on;

    # Ensure HTTPS (optional, if using SSL/TLS)
    # listen 443 ssl;
    # ssl_certificate /path/to/your/certificate.crt;
    # ssl_certificate_key /path/to/your/private.key;
    # include snippets/ssl-params.conf;
}
```

after adapting nginx file ensure you conf file is worrking properly with below command 
```
nginx -t
```

if this command is successful then reload nginx sometimes you might need to totally resstart nginx
```
rcnginx reload
```
```
rcnginx restart

```

For overriding an exist file
rsync --progress -r -u -pog -t -a -H --stats wp-content -e ssh  root@host.simonacanni.it:/srv/www/esteticadiarianna.it/html/

server.simonacanni.it
rsync --progress -r -u -pog -t -a -H --stats wp-content -e ssh  root@host.simonacanni.it:/srv/www/lecosedivaleria.it/html/
