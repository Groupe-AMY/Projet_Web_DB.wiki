# Commandes utiles à utiliser sur l'instance Debian

## Mettre à jour le code sur l'instance

1. Se connecter à l'instance en ssh.

1. Se rendre dans l'application :

        cd /var/www/html

1. Mettre à jour le site depuis git :

        git pull

## Arrêter le service mysql

      sudo /etc/init.d/mysql stop

## Lancer le service mysql

      sudo /etc/init.d/mysql stop

## lire le fichier .log des erreurs

      tail /var/www/html/log/error.log -f

      