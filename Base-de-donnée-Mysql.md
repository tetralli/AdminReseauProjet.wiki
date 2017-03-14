# Dockerfile
...
# Installation
La commande à exécuter pour démarrer mysql est la suivante :
<pre>
sudo docker run -p 3306:3306 -d -v /var/lib/mysql:/var/lib/mysql thomasscuflaire/adminreseauprojet:mysql
</pre>
# Stockage de la base de donnée
La base de donnée et stockée sur un volume partagé entre l'host et le container mysql, en effet cela permet a la base de donnée de ne pas être supprimée en cas de bug/extinction du container.