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

For Local Machine

```
https://github.com/mihaldisike/starting-from-the-base/wiki/Nginx-Local-Conf
```

For Online Machine
```
https://github.com/mihaldisike/starting-from-the-base/wiki/Nginx-Online-Conf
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
