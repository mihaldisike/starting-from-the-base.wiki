https://serverfault.com/questions/119076/how-to-use-fastcgi-globally-and-basic-auth-in-sublocations-in-nginx

htpassword might not work on direct files: wow yes its true!

in nginx conf adding include php directly in the location solved it seems to be a glitch

the location that is being blocked must include the include /etc/nginx/php;

```nginx
location /db/  {
                 auth_basic  "Authorized personnel only.";
                 auth_basic_user_file  /srv/www/.fileofhtpasswd;
                 include /etc/nginx/php;
        }
```