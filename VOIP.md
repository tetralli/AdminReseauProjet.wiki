# installation

pour installé il suffit de faire la commande la commande permet de lancé une image asterisk avec les port forwardé sur le vps:

> sudo docker run -it -d -p 9080:80 -p 5060:5060/tcp -p 5060:5060/udp -p 16384:16384/udp -p 16385:16385/udp -p 16386:16386/udp -p 16387:16387/udp -p 16388:16388/udp -p 16389:16389/udp -p 16390:16390/udp -p 16391:16391/udp -p 16392:16392/udp -p :16393/udp -p 16394:16394/udp thomasscuflaire/adminreseauprojet:voip


# ajouter un numero 

1.  entre dans le container asterisk

`Sudo docker exec -ti <container_id> bash`

2.  modifier le fichier user.conf

` nano /etc/asterisk/user.conf`

 ajouter le numero en suivant la structure des autres numéro

# Liste de numéro interne