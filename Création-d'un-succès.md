# La création d'un succès ou trophée

La création d'un succès est conditionner, c'est à dire que en plus de l'enregistrer, le succès ne peut être actif que si sa fonction lié au champ `action` est renseigner.

Si cette fonction n'existe pas alors le succès n'apparait pas dans la liste déblocable par le joueur.
Voici la ligne directrice:

## Création e base de donnée

- Par l'intermédiaire du manager suivant les jeux, si il dispose de la fonction `Succès`
- Une fois le succès créer, vous devez enregistrer une ou plusieurs récompense
- Une fois tous les paramètre renseigner (Succès et Récompense), il faut créer la fonction adéquat dans le programme.

## Création de l'action

- Il s'agit d'une fonction à implémenter dans une action du dossier 'Railway/AchievementAction'.
- La première méthode 'handle' doit avoir comme matching le nom de l'action
- Ce matching doit également renvoyer à la fonction permettant de vérifier si le joueur rentre dans le ou les cas spécifié et débloque le succès et la/les récompense.