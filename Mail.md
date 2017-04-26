# Le Dockerfile
Dans le [Dockerfile](https://github.com/tetralli/AdminReseauProjet/blob/master/mail/Dockerfile) nous avons inclus ubuntu 14.04 :
<pre>FROM ubuntu:14.04</pre>
Ensuite on éxecute une série de commande pour installer les éléments nécessaire pour le fonctionnement de dovecot et postfix :
<pre>
RUN apt-get update
RUN apt-get install -y postfix postfix-mysql dovecot-common dovecot-pop3d dovecot-imapd openssl dovecot-mysql
ADD postfix /etc/postfix
ADD dovecot /etc/dovecot
RUN groupadd -g 5000 vmail && \
    useradd -g vmail -u 5000 vmail -d /home/vmail -m && \
    chgrp postfix /etc/postfix/mysql-*.cf && \
    chgrp vmail /etc/dovecot/dovecot.conf && \
    chmod g+r /etc/dovecot/dovecot.conf

RUN postconf -e virtual_uid_maps=static:5000 && \
    postconf -e virtual_gid_maps=static:5000 && \
    postconf -e virtual_mailbox_domains=mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf && \
    postconf -e virtual_mailbox_maps=mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf && \
    postconf -e virtual_alias_maps=mysql:/etc/postfix/mysql-virtual-alias-maps.cf,mysql:/etc/postfix/mysql-email2email.cf && \
    postconf -e virtual_transport=dovecot && \
    postconf -e dovecot_destination_recipient_limit=1 && \
    # specially for docker
    postconf -F '*/*/chroot = n'

RUN echo "dovecot   unix  -       n       n       -       -       pipe"  >> /etc/postfix/master.cf && \
    echo '    flags=DRhu user=vmail:vmail argv=/usr/lib/dovecot/deliver -d ${recipient}' >> /etc/postfix/master.cf
</pre>
Ensuite on encode les paramètre pour l'acces aux utilisateurs stockés dans la base de donnée :
<pre>
ENV DB_HOST localhost
ENV DB_USER root
ENV DB_PASSWORD wt17
</pre>
Et enfin on expose les ports nécessaires :
<pre>
# SMTP ports
EXPOSE 25
EXPOSE 587  
# POP and IMAP ports  
EXPOSE 110
EXPOSE 143
EXPOSE 995
EXPOSE 993
</pre>
Puis on exécute le point de départ :
<pre>CMD sh start.sh</pre>
