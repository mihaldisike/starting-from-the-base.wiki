Download the zip file based on your OS
https://syncthing.net/downloads/

then execute the program

Server info
If you need to to have a synchronised folder you can download with wget and execute the program on the command line

```./sync....``` 

press tab to autocomplete (i shouldnt tell you this but lets assume you dont know) to launch program

once launched open a new tab of command line and use the sample command below

```ssh user@server.com -L 8385:127.0.0.1:8384```

here we are connecting to your server and sending the port of which the program 127.0.0.1:8384 to listen to your local pc on :8385 which means on your local browser 127.0.0.1:8385