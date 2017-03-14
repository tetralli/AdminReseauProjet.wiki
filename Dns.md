# Le fichier de zone

![fichier de zone](https://github.com/tetralli/AdminReseauProjet/blob/master/dns/fichier%20de%20zone.PNG)

***
# Création du Container

pour le créer nous avons utiliser un dockerfile
![dockerfile](https://github.com/tetralli/AdminReseauProjet/blob/master/dns/Dockerfile)

***

# installation

pour installer le container sur le vps et lancé l'image il n'y a qu'une commande à faire

> sudo docker run --name dnsserver1 -d -p 53:53/udp -p 53:53 thomasscuflaire/adminreseauprojet:dns
 
ensuite le container est en route et fonctionnel
