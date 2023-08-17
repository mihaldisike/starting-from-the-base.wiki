https://bitwarden.com/help/install-on-premise-linux/#create-bitwarden-local-user-directory

this worked but the best way is through a VM Macchine (not to say its practically the only way if you dont want to create problems you can also solve by creating others)

As we went for the best option it was quite easy, especially if you have no other technologies like php and nginx installed there using the port :80 (a common error you would get if you tried the installation on a server where nginx is already existing - not sure you would like to switch off your nginx)

So after installation and launch here are some commands to remember 

#to find the ip address of the vm 
ip a

#pick then the eth0 address and execute command 
dhclient eth0

#port forwarding  -R remote port
ssh isaac@go-ads.digital -p 1022 -R 5201:localhost:22

#port forwarding  -L remote port
ssh root@192.168.178.107  -L IP_LOCALE:1080:IP_DAL_PUNTO_DI_VISTA_MACCHINA_REMOTO:80

Ovvero lui collega al mio IP_LOCALE (Che sia 127.0.0.1 (default se non dici nulla) od un altro che specifico (anche indirizzo fisico di rete se voglio esportare la cosa), sulla porta che HO indicato (1080 nell'esempio sopra), verrà collegato cosa avviene sul server remoto, li viene specificato dal punto vista del server remoto per forza l'ip (di solito 127.0.0.1, fare il forwarding di una cosa pubblica ha poco senso)

Ad esempio se volessi collegarmi al server Mysql remoto che NON è esposto publicamente (altrimenti mi ci collego e basta senza perder tempo farò)


ssh ruser@server.remoto -L 4306:localhost:3306

Lui quindi MOSTRER° sul mio pc locale sulla porta 4306 la porta remota 3306, questo tunnel sarà accessibile solo da me stesso

SE INVECE FACESSI 

(ipotizzando 192.168.1.1 è il mio indirizzo ip)
ssh ruser@server.remoto -L 192.168.1.1:4306:localhost:3306

Esporreri la porta remota a TUTTA la mia rete locale (difatto divento un gateway o un proxy per i pc nella rete locale)

# REVERSE 
server per ESPORTARE LA MIA LOCALE al SERVER REMOTO, ovvero invece di IMPORTARE QUALCOSA la ESPORTO

