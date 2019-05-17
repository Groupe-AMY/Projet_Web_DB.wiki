# Introduction
La fonction updateCart() est la fonction principale du panier. Elle est présente dans le modèle et s'occupe de gérer un ajout dans le panier ou une modification d'une location déjà existante dans ce panier.

# La fonction
Étant donné qu'il y avait une certaine logique avec différentes données à manipuler, le diagramme ci-dessous est plutôt technique. En dessous de l'image vous trouverez une explication plus moins technique de cette logique.

## Diagramme
![Diagramme de flux updateCart()](https://i.imgur.com/t9OPqEA.png)

## Explication
Pour commencer, la fonction reçoit en paramètres :
- Le panier existant
- Le code du snowboard à ajouter
- La quantité de snowboards à ajouter
- Le nombre de jours de locations à ajouter

On créer un tableau vide qui sera une copie du panier existant et auquel on y insérera plus tard les modifications que l'on devra faire.

Une fois l'initialisation de variables faites on regarde si on veut changer une location existante ou si on veut ajouter une nouvelle location.

Si on veut ajouter une nouvelle location, il faut vérifier si le panier est vide. 
- S'il ne l'est pas il faut vérifier si l'on veut fusionner une location existante avec la nouvelle car le code du snow et le nombre de jours de location demandé est le même que celui d'une location existante. S'il n'y a pas besoin de fusion alors on devra ajouter une nouvelle location.
- Si le panier est vide cela veut dire qu'il faut ajouter une nouvelle location.

En résumé, ici, on peut soit fusionner une location existante avec la nouvelle, soit en créer une. Et dans le cas où on en créer une cela peut être possible avec un panier vide ou déjà présent. Dans tous les cas il faut vérifier que la quantité demandée est correcte. Il est écrit "totale" car il faut aussi vérifier avec les quantité des autres locations du même snow présentes dans le panier.

Si on veut modifier une location déjà présente (avec le bouton "changer" présent dans le panier) il faudra vérifier la quantité, comme lors de l'ajout d'une location.

S'il n'y a pas eu d'erreur alors on retourne le panier mis à jour. Cela permet de gérer les cas d'erreur car s'il y en a eu  la variable cartUpdated restera à "null".

On peut aussi voir que la vérification de la quantité se fait plusieurs fois et pour des cas différents. Une fonction qui s'appelle verifyQuantity() est donc crée pour cela.