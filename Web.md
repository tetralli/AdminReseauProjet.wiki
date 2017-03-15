# Le Dockerfile

Dans le [Dockerfile](https://github.com/tetralli/AdminReseauProjet/blob/master/web/Dockerfile) nous avons commencé par inclure apache avec php 7.1 : 
<pre>FROM php:7.1-apache</pre>
Ensuite on exécute une série de commandes nécessaires pour mettre en place les différents éléments d'Apache tel que pdo_mysql dont on aura besoin pour communiquer avec la base de donnée: 
<pre>
RUN apt-get update && apt-get install -y locales git-core libsqlite3-dev libicu-dev libfreetype6-dev libjpeg62-turbo-dev libmcrypt-dev libpng12-dev libpq-dev libexif-dev libmcrypt-dev libpng12-dev libjpeg-dev && rm -rf /var/lib/apt/lists/* \
        && docker-php-ext-configure gd --with-png-dir=/usr --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include \
        && docker-php-ext-install gd mysqli pdo pdo_mysql pdo_sqlite pdo_pgsql json
</pre>
Ensuite on précise l'activation des sites, suivis par 
la création des variables d'environnement nécessaires

<pre>
RUN a2enmod php7
RUN a2enmod rewrite 
ENV APACHE_RUN_USER www-data 
ENV APACHE_RUN_GROUP www-data 
ENV APACHE_LOG_DIR /var/log/apache2 
ENV APACHE_LOCK_DIR /var/lock/apache2 
ENV APACHE_PID_FILE /var/run/apache2.pid </pre>

Ensuite on précise qu'il travail sur le port 80
<pre>EXPOSE 80</pre>

Puis on fait en sorte qu'il prenne les trois sites se trouvant sur github pour les injecter dans le container à la bonne place
<pre>
ADD www /var/www/site1
ADD b2b /var/www/site2
ADD intranet /var/www/site3
</pre>

On fait pareil avec la config
<pre>
ADD apache-config.conf /etc/apache2/sites-enabled/000-default.conf
</pre>

Et enfin on exécute le tout
<pre>
CMD /usr/sbin/apache2ctl -D FOREGROUND
</pre>

# Le fichier de config

Concernant la [config](https://github.com/tetralli/AdminReseauProjet/blob/master/web/apache-config.conf) d'Apache, nous avons utilisé les virtualhosts pour créer les 3 différents sites demandés. En voici un exemple :

` <VirtualHost *:80>` Redirection de toutes les ip vers le port 80<br>
   `ServerName www.wt17.ephec-ti.be` Définition du nom de serveur<br>
   `DocumentRoot /var/www/site1` Définition de son emplacement<br>
   `<Directory /var/www/site1/>`<br>
       `Options Indexes FollowSymLinks MultiViews`<br>
       `AllowOverride All` On écrase les options par défault<br>
       `Order deny,allow` Définition de l'ordre d'acceptation/refus <br>
       `Allow from all` Autorisation de toutes les adresses ip<br>
   `</Directory>`<br>
   `ErrorLog ${APACHE_LOG_DIR}/error.log`<br>
   `CustomLog ${APACHE_LOG_DIR}/access.log combined`<br>
 `</VirtualHost>`<br>

Dans notre cas, les 3 sites ont ce schéma de config, juste que pour le 3e comme il ne doit être accessible qu'en interne, nous lui avons mis des règles concernant l'acceptation de certaines adresses IP seulement.

# Installation

La commande à exécuter pour démarrer apache est la suivante :
<pre>sudo docker run -p 80:80 -d thomasscuflaire/adminreseauprojet:web</pre>