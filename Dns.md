# Le fichier de zone

![fichier de zone](https://github.com/tetralli/AdminReseauProjet/blob/master/dns/fichier%20de%20zone.PNG)

***
# Création du Container

pour le créer nous avons utiliser un 
[Dockerfile](https://github.com/tetralli/AdminReseauProjet/blob/master/dns/Dockerfile)
qui ajoute directement dans le container le fichier [named.conf.local](https://github.com/tetralli/AdminReseauProjet/blob/master/dns/named.conf.local) dans le dossier /etc/bind
et le fichier de zone [db.wt17.ephec-ti.be.hosts](https://github.com/tetralli/AdminReseauProjet/blob/master/dns/db.wt17.ephec-ti.be.hosts) qu'il ajoute dans le dossier /var/lib/bind en le renommant wt17.ephec-ti.be


***

# installation

pour installer le container sur le vps et lancé l'image il n'y a qu'une commande à faire

> sudo docker run --name dnsserver1 -d -p 53:53/udp -p 53:53 thomasscuflaire/adminreseauprojet:dns
 
ensuite le container est en route et fonctionnel

***

# Mise a jour
*soit on fait via github pour se faire on fait la mise a jour dans nos fichier sur github, le docker rebuild le container et ensuite sur le vps il suffit de faire les commande si dessous lorsque la build est finie

> sudo docker stop dnsserver1

> sudo docker rm dnsserver1

> sudo docker run --name dnsserver1 -d -p 53:53/udp -p 53:53 thomasscuflaire/adminreseauprojet:dns

* soit on fait a chaud 

>sudo docker exec -t -i 'le nom de votre container' bash

>vim var/lib/bind/wt17.ephec-ti.be

et ensuite on modifie le fichier en respectant les regles des fichiers de config


* 