## Etape 1 : Export de Kaso vers notre serveur (FTP)

Kaso nous envoi toutes les nuits des exports au format CSV.

(à compléter)

## Etape 2 : Intégrer les fichiers dans une base de données

Grâce à https://github.com/elefan-grenoble/kaso-tool

Le script prend les fichiers CSV, et les intègre dans une base de données MySQL qui tourne sur le même serveur. Les tables sont supprimées et recrées à chaque fois.

(à compléter)

## Etape 3 : Visualiser les données

### Metabase

- tourne sur notre serveur
- image Docker [ici](https://hub.docker.com/r/metabase/metabase)
- se connecte à la base de données MySQL

### Outil gestion-produit

- code [ici](https://github.com/elefan-grenoble/gestion-produit-backend)
- application PHP Symfony
- génère aussi une API (utilisée par le [frontend](https://github.com/elefan-grenoble/gestion-produit-frontend))

### Outil observatoire-produit

- code [ici](https://github.com/elefan-grenoble/observatoire_produits)
- permet de sortir des statistiques sur nos produits (en lien avec les données d'Open Food Facts)
- pour l'instant l'application récupère les produits de l'Elefan via l'API de `gestion-produit`, mais il faudrait voir pour se connecter directement à MySQL ?