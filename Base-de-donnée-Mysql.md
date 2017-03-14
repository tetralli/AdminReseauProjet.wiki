# Dockerfile

_Voici la description du [Dockerfile](https://github.com/tetralli/AdminReseauProjet/blob/master/bdd/Dockerfile) mysql_

Téléchargement de ubuntu 14:04
<pre>
FROM ubuntu:14.04.20170123
</pre>
création des variables d'environnement
<pre>
ENV MYSQL_USER=mysql \
    MYSQL_DATA_DIR=/var/lib/mysql \
    MYSQL_RUN_DIR=/var/lib/mysql \
    MYSQL_LOG_DIR=/var/log/mysql
</pre>
Installation des mods mysql nécessaires:
<pre>
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y mysql-server \
 && rm -rf ${MYSQL_DATA_DIR} \
 && rm -rf /var/lib/apt/lists/*
</pre>
Injection d'entrypoint dans le container et modification des droits dessus:
<pre>
COPY entrypoint.sh /sbin/entrypoint.sh
RUN chmod 755 /sbin/entrypoint.sh
</pre>
Associer mysql au port 3306
<pre>
EXPOSE 3306/tcp
</pre>


Création d'un volume partagé entre host et le container & création entrypoint
<pre>
VOLUME ["${MYSQL_DATA_DIR}", "${MYSQL_RUN_DIR}"]
ENTRYPOINT ["/sbin/entrypoint.sh"]
</pre>
Exécution
<pre>
CMD ["/usr/bin/mysqld_safe"]
</pre>
# Installation
La commande à exécuter pour démarrer mysql est la suivante :
<pre>
sudo docker run -p 3306:3306 -d -v /var/lib/mysql:/var/lib/mysql thomasscuflaire/adminreseauprojet:mysql
</pre>
# Stockage de la base de donnée
La base de donnée et stockée sur un volume partagé entre l'host et le container mysql, en effet cela permet a la base de donnée de ne pas être supprimée en cas de bug/extinction du container.