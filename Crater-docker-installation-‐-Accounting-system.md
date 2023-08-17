Hi there another bombastic side eye to something you should know and not knowing creates 700000 problems and frustrations. 

start by following the guide here on this link, but wait, what use will I be if I dont help you with in, cmon just follow me
opensuse docker installation 

```
git clone https://github.com/crater-invoice/crater
```

Now wait for compilation and the do the follow commands

```
chmod 775 crater -R
chown -R 1000:1000 crater
cd crater
cp .env.example .env
docker-compose up -d
./docker-compose/setup.sh
```

Step 5 : Complete installation wizard
#

Open your web browser and go to your given domain (default: http://localhost) and follow the installation wizard.

On Installation wizard - Database setup, use below credentials:

    Database Host: db
    Database Name: crater
    Database Username: crater
    Database Password: crater

You could also use another database from another pc using its ip address 

if you do mapping below remember to create a user of the database connecting to server crateraccounting.local

(if you installed the docker on a Virtual Machine use the code bellow to map it locally)

first edit the file on local macchine with kate /etc/hosts
add the line
your vm ip address - your name you want to use 
```
192.16-.1--.--(vm ip address)	crateraccounting.local
```

See this file for more info to portfoward to a remote macchine 
https://github.com/mihaldisike/starting-from-the-base/wiki/Unlocked-Port-forwarding-power-and-Bitwarden-Local-install