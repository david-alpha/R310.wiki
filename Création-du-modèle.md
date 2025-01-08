L'objectif est de créer le modèle, c'est à dire la base de données de notre projet. Dans le langage symfony, une entity est une table. Il est recommandé de lire en entier cette page avant de démarrer. On rappelle que

    les commandes doivent être tapées à la racine du projet.
    lors de la création d'une table, l'id (clé primaire est automatiquement créée)
    support officiel, à partir de la partie Creating an Entity Class : [ici](https://symfony.com/doc/current/doctrine.html#creating-an-entity-class)

# Création d'une entity
Commande pour créer une entity : symfony console make:entity

Ensuite rentrer le nom de la table (sans espace et sans accent avec une majuscule au début).

Puis rentrer le nom des property (champs) et répondez aux questions de types, de longueur éventuelle et de null.

Une fois que tous les champs sont nommés, appuyer sur entrée. Le mot Success apparait.
# Migration vers la base de données

Pour appliquer ces modifications tapez les commandes suivantes

    symfony console make:migration
    symfony console doctrine:migrations:migrate