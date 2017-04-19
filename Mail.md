## pour installer le serveur mail j'ai créer un container Ubuntu avec cette commande

    sudo docker run -itd --name=mail -h wt17.ephec-ti.be -p 25:25/tcp c -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993 -v /mail/postix:/etc/postfix -v /mail/dovecot:/etc/dovecot ubuntu

# postfix
## **mettre la mise a jour de linux**

    apt-get update

## **installé postfix**

    apt-get install postfix

## **configuration postfix**

### **dans le fichier main.cf modifier les lignes:**

    myhostname = nom de votre serveur de mail

    myorigine =nom de domaine de votre serveur

### **rajouté les lignes suivante**

    home_mailbox=Maildir/

    virtual_maps =hash:/etc/postfix/virtual

### **dans le fichier master.cf décommenter les lignes suivantes:**

    submission inet n - y - - smtpd smtp inet n - y - - smtpd

### **pour ma redirection a ajoute un fichier virtual dans /etc/postfix et on rajoute dans mon cas:**

    "à compléter"

# Dovecot
## **installé dovecot**

    apt-get install dovecot-imapd

    apt-get install dovecot-pop3d

## configuration dovecot

### **ajouter dans le fichier dovecot.conf les lignes suivante**

    protocols = imap pop3 mail_location = maildir:~/Maildir
