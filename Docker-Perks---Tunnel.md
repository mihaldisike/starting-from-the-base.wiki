As we went for the best option it was quite easy, especially if you have no other technologies like php and nginx installed there using the port :80 
(a common error you would get if you tried the installation on a server where nginx is already existing - not sure you would like to switch off your nginx)

So after installation and launch here are some commands to remember 

#to find the ip address of the vm 
ip a

#pick then the eth0 address and execute command 
dhclient eth0

#port forwarding very import - bitwarden is not doing it the right way

so change nginx to listen to the right port for the command bellow which means http://

ssh root@inuvolo.digital -p 1022 -R 5201:localhost:80 questo sarebbe la cosa giusta 

server{
        listen [::]:80;
        listen [::]:443 ssl http2;

        listen 80;
        listen 443 ssl http2;

        server_name inuvolo.ovh;

        location / {

                proxy_pass http://127.0.0.1:8000;

        }


if you are trying to connect the vm to your local pc mysql db, remember mysql for security reasons is forced to listen only to the local environment so  
add the follow command in vi /etc/my.cnf 
bind-adrress = 0.0.0.0

remember to enable mysql through the firewall if you dont want Roy to get angry
modo carino!
firewall-cmd --zone=public --permanent --add-port=3306/tcp
success
localhost:/var/lib/mysql # firewall-cmd --reload
success

now another phenom that may make you sleep at 01.00am is that you simply have to force nginx to listen to the remote address and not to the proxy address - because if you don't it will 
read command below - we are just forcing nginx through location to listen to remote address
location / {

                proxy_pass http://127.0.0.1:8000;

            proxy_set_header Host            $host;
            proxy_set_header X-Forwarded-For $remote_addr;
            add_header       X-Upstream      $upstream_addr;
        }
remove all docker containers


```
docker rm -f $(docker ps -aq)
```



remove all docker containers

```
$docker rmi -f $(docker images -aq)$
```
