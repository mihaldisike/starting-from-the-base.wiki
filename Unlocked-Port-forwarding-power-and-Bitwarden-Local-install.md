https://bitwarden.com/help/install-on-premise-linux/#create-bitwarden-local-user-directory

this worked but the best way is through a VM Macchine (not to say its practically the only way if you dont want to create problems you can also solve by creating others)

As we went for the best option it was quite easy, especially if you have no other technologies like php and nginx installed there using the port :80 (a common error you would get if you tried the installation on a server where nginx is already existing - not sure you would like to switch off your nginx)

So after installation and launch here are some commands to remember 

#to find the ip address of the vm 
ip a

#pick then the eth0 address and execute command 
dhclient eth0

#port forwarding 
ssh isaac@go-ads.digital -p 1022 -R 5201:localhost:22

