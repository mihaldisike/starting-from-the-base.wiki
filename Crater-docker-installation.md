Hi there another bombastic side eye to something you should know and not knowing creates 700000 problems and frustrations. 

start by following the guide here on this link, but wait, what use will I be if I dont help you with in, cmon just follow me
opensuse docker installation 

```
git clone https://github.com/crater-invoice/crater
```

Now wait for compilation and the do the follow commands

```
chmod 775 crater -R
cd crater
$ cd crater
$ cp .env.example .env
$ docker-compose up -d
$ ./docker-compose/setup.sh


```

$ cd crater
$ cp .env.example .env
$ docker-compose up -d
$ ./docker-compose/setup.sh

(if you installed the docker on a VM use the code bellow to map it locally)
Now to see the crater docker link on your machine directly you can access the ssh of the machine mapping i to your machine locally by using the code bellow
```
ssh root@192.168.178.107  -R 22:127.0.0.1:8386
```