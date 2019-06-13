# Modèle logique de données - snows

*Les diagrammes sont en-dessous du texte.*

*Ne sera mentionné que ce qui a été modifié depuis la base de données de départ.*

---

## snows

Cette table n'a pas été modifiée.

## users

Attributs :

* userType : Type d'utilisateur utilisé avec un code numérique. (0 pour client, 1 pour vendeur)

## rents

Attributs :

* id : La table ***rents*** contient un identifiant qui ne sera pas auto-incrémenté. Nous gérerons celà nous-mêmes avec le code. Cela est plus simple pour nous car nous savons ainsi quel sera l'id de la location à afficher directement.
* fk_userId : Comme vu dans le MCD il faut connaître l'utilisateur attaché à la location.
* dateStart : Une date de début qui correspond au jour où la location est validée.

## rent_details

La création de la nouvelle table ***rents*** oblige à créer une table intermédiaire que nous avons nommée ***rent_details***.

Etant donné qu'une location peut contenir plusieurs fois le même snowboard nous ne pouvions pas nous contenter d'avoir une clé primaire composée de seulement l'id de la location et l'id du snow. Car pour identifier une ligne d'une location il nous faut aussi le nombre de jours. Nous aurons donc une clé primaire composée de 3 champs.

Attributs :

* fk_rentId : Clé primaire, clé étrangère, identifiant de la location.
* fk_snowId : Clé primaire, clé étrangère, identifiant du snow.
* leasingDays : Clé primaire, clé étrangère, nombre de jours de locations.
* qtySnow : Quantité du snow à louer.
* status : Statut du snow, peut être 0 (En cours) ou 1 (Rendu).

![MLD main](https://i.imgur.com/T8PZMb9.png)

![MLD Workbench](https://i.imgur.com/ZQtvoJ4.png)
