# Différents codes de la base de données

Dans la base de données, parfois quand un champs pouvait souvent revenir (par exemple un statut d'une location), nous avons décidé d'utiliser des codes avec des numéros plutôt que des mots. Celà permet d'éviter des fautes de frappes, qui peuvent être fréquentes avec des chaînes de caractères.

## users

### typeUser

0 : Client

1 : Vendeur

## rent_details

### status

0 : Le snow n'est pas restitué

1 : Le snow a été restitué
