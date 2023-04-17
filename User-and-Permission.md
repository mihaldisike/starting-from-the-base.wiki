touch is a command to create a file

user nginx

il umask is the most important thing to do, simile a chmod ma va a sottrazione

umask u=rwx, g=rx, o=

after creating user with useradd you have to set a folder for the user using /home or /srv

now 
go to phpfpm create new config copy the www.conf and change 
username
chroot
php  

test to see if directory is secure

`<?php`
`$dir    = '/';`
`$files1 = scandir($dir);`

`print_r($files1);`

`echo file_get_contents("/etc/passwd");`

`mount --bind /usr/share/zoneinfo/ usr/share/zoneinfo/ to fix php new code that may fail`
