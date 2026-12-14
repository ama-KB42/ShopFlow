# ShopFlow

Programme en langage C de gestion des commandes d'une boutique en ligne : catalogue de produits, clients, commandes et statistiques d'activité.

### Présentation

ShopFlow est un mini-projet réalisé en trinôme dans le cadre du module XTI101 (EFREI Paris). Il simule le back-office d'une boutique de commerce en ligne, où on y gère le catalogue, les clients et leurs commandes, puis on consulte des statistiques (chiffre d'affaires, meilleures ventes, meilleurs clients).

Le nombre de produits, de clients et de lignes par commande n'est pas connu à l'avance. Toutes les collections sont donc allouées, redimensionnées et libérées dynamiquement (malloc, realloc, free), et les données vivent en mémoire uniquement (aucune sauvegarde sur fichier). Un jeu de données de démonstration (initialisation) est chargé au démarrage.

### Fonctionnalités

**Catalogue produits**
- Ajouter un produit, avec contrôle d'unicité de la référence 
- Modifier le prix, le stock et le seuil d'alerte
- Supprimer un produit (suppression logique, refusée s'il est utilisé dans une commande non annulée)
- Afficher le catalogue avec la valorisation du stock
- Rechercher par référence exacte ou par mot-clé de la désignation

**Clients**
- Ajouter un client avec son adresse, avec contrôle d'unicité de l'e-mail
- Modifier les coordonnées et l'adresse de livraison
- Supprimer un client (suppression logique, refusée s'il a des commandes non annulées)
- Afficher la liste des clients ou la fiche détaillée d'un client avec son historique

**Commandes**
- Créer une commande avec N lignes, avec contrôle du stock disponible
- Ajouter ou supprimer une ligne (uniquement au statut `EN_COURS`)
- Changer le statut : `EN_COURS` → `EXPEDIEE` → `LIVREE`
- Annuler une commande (statut `ANNULEE`), avec réintégration du stock
- Afficher le détail d'une commande : lignes, remise, TVA, frais de port, total TTC

**Statistiques**
- Chiffre d'affaires HT et TTC, par période (mois, année)
- Palmarès produits : top 5 par quantité vendue
- Palmarès clients : classement par chiffre d'affaires
- Alertes de stock : produits dont le stock est inférieur ou égal au seuil

## Compilation et exécution

Compilation avec 'gcc', sans erreur ni avertissement :

gcc -Wall -Wextra -o shopflow main.c produit.c client.c commande.c statistique.c utils.c initialisation.c
./shopflow

Vérification des fuites mémoire :

valgrind --leak-check=full ./shopflow

## Données de démonstration

Au lancement, 'initialisation.c' charge un jeu de données en mémoire : 8 produits répartis en plusieurs catégories (dont 2 en alerte de stock), 5 clients et 6 commandes couvrant les 4 statuts. Il est possible d'ajouter des données manuellement pendant l'utilisation.

## Contraintes techniques 

- Langage C uniquement 
- Travail en mémoire uniquement, sans persistance
- Allocation dynamique pour toutes les collections
- Contrôle systématique du retour de `malloc` et `realloc`
- Libération complète de la mémoire, sans fuite
- Validation des saisies et gestion explicite des erreurs

## Équipe

- Alice : initialisation, clients, statistiques 
- Skander : types, utils, commandes 
- Anaya : catalogue produits 
