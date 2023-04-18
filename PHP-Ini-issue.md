

I also faced this kind of issue. I was editing wrong file located at /etc/php/8.0/cli/php.ini instead of correct one. Because nginx uses php-fpm version. So correct file was /etc/php/8.0/fpm/php.ini

And don't forget to kill current fpm process with sudo pkill php-fpm8.0 command. then type sudo service php8.0-fpm to start service normally.
