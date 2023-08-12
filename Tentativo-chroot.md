https://github.com/dublinbranch/serverConfig/blob/master/chrootMe

zypper in docker to start






collegamento chroot
#ns346607:/srv/docker/suse1 #  mount --bind /srv/www/pom^Csrv/docker/suse1/srv/www                                                                      # mkdir sitoweb.com
# questa cartella può esser ovunque, la metto qua (/srv/ww/) per comodità dei backup                                                     |
#Se 'questa' non è un errore di digitazione si può usare command-not-found per trovare il pacchetto che lo contiene, come ad esempio:
#    cnf questa
ns346607:/srv/www #  mount --bind /srv/www/pomoshub.com /srv/docker/suse1/srv/www/                                                                    
ns346607:/srv/www # adesso la ho collegata DENTRO al chroot ok 
Se 'adesso' non è un errore di digitazione si può usare command-not-found per trovare il pacchetto che lo contiene, come ad esempio:
    cnf adesso
ns346607:/srv/www # cd pomoshub.com/
ns346607:/srv/www/pomoshub.com # wget 

ricorda di buttare dentro php


https://earthly.dev/blog/chroot/

```
zypper in docker
rcdocker start
docker pull opensuse/tumbleweed
cd /srv/docker
mkdir suse1 && cd suse1
docker export $(docker create opensuse/tumbleweed) -o tumbleweed.tar.gz
tar -xvf tumbleweed.tar.gz 

mount -t proc /proc /srv/docker/suse1/proc/
mount --rbind /sys /srv/docker/suse1/sys/
mount --rbind /dev /srv/docker/suse1/dev/


echo "nameserver 8.8.8.8" > etc/resolv.conf
echo "127.0.0.1       localhost" > /etc/hosts

screen -dRR suse1
chroot .

#additional settings inside chroot

zypper -n in git

#commit 

zypper -n install php8 php8-bcmath php8-devel php8-dom php8-fpm composer php8-opcache php8-mbstring php8-fileinfo php8-curl php8-mysql php8-soap php8-shmop php8-tidy php8-intl php8-gd php8-gettext php8-gmp

vi /etc/php8/fpm/php-fpm.d/www.conf 
# things to modify
$phpfpm_tweak = <<<EOD
[9001]
user = wwwrun
group = www

listen = 127.0.0.1:9001

pm = dynamic

pm.max_children = 5

pm.start_servers = 2

pm.min_spare_servers = 1

pm.max_spare_servers = 3
EOD;
```

cat << EOF > suse3/etc/php8/fpm/php-fpm.d/www.conf 
> [9001]
> 
> user = wwwrun
> group = www
> 
> listen = 127.0.0.1:9001
> 
> pm = dynamic
> 
> pm.max_children = 5
> 
> pm.start_servers = 2
> 
> pm.min_spare_servers = 1
> 
> pm.max_spare_servers = 3
> EOF

##$number = your current php number
##remember To then install php inside chroot and after setting the above create a file in /etc/nginx/php900$number 
##copy and paste this code
```
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_index  index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    #try files $uri =404;
    fastcgi_pass 127.0.0.1:900$number;
}
index index.php;

```

##after that, inside the chroot of your newly added site, use code below to start php process
php-fpm -F

#rebind if not seeing the files in www folder


    to bind mount to access external folder

 mount --bind /srv/www /srv/docker/suse1/srv/www

    Php will use the path defined in nginx! so map the EXTERNAL inside, not the opposite

mount --bind /home/roy/www/ /home/roy/suse/stable/home/roy/www/

---------------------------------------------------

you can copy the already docker folder incase you need to add a new site, but its better to use the rsync command
rsync -r -u -pog -t -a -H --stats --progress  suse1 suse2




MagnificooooOOOooOOoooOooOOO

To limit the bandwith

--bwlimit=5000 (kb, so is 5MegaBYTE / 40MegaBit)


Normal "usage" over ssh

 rsync -r -u -pog -t -a -H --stats  -e ssh /home/bak/ root@s3.chameleon.ad:/home/bak

:;-r
recursive
:;-u
update only if we have a more recent version
:;-pog
 permission
 owner
 group
keep permission (chmod) and ownership (chown) (usually breaks if moving between server)

:;--delete
Delete on the remote if is missing in the source (else is left)


You can use to speed things up on high latency connection
 ls /the/main/folder| parallel -v -j6 rsync -raz --progress {} myserver.com:/srv/mail/{}


=Fix Corrupted remote file=
 -Pa --checksum --inplace --no-whole-file


=Skippa Ricopiare=
==Ma meglio ancora==
 --update 
Questo controlla e aggiorna solo file in cui la copia è più vecchia dell'originale

 --partial
Continua file interrotti

==In casi estremi==
 --ignore-existing

=Skippa Alcuni==
 rsync --progress -rv --include="*/" --include="*.jpg" --include="*.png" --exclude="*"
Nota il --include="*/"  altrimenti se sotto dir le salta

To exclude folder spam --exclude or create  a file and 

 $ vim exclude-list.txt
 file1.txt
 dir3/file4.txt
and
 --exclude-from 'exclude-list.txt'

=Cancella file remoti=
 --delete

=No chown=
Normally you backup with -a which add chown, disable with
 --no-o --no-g
Or https://serverfault.com/a/364753
