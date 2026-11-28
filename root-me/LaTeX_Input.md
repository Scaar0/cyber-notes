# LaTeX - Input

Plateforme : Root-Me (catégorie App - Script)
Date : 27/11/2026
Difficulté : Très facile
Durée : environ 2h

## Objectif
Utiliser une vulnérabilité LaTeX, avec `pdflatex`.

## Ce que j'ai compris
- `\input` permet d'ajouter le contenu d'un fichier dans le pdf généré. Il est injectable de commande bash s'il n'y a pas `-no-shell-escape` dans la compilation. (Ici présent.)
- `\input` peut casser la compilation si le fichier contient des caractères auxquels LaTeX donne un sens spécial. Il faut utiliser le package **verbatim** : `\usepackage{verbatim}` pour éviter ce souci.
- Dans `strings [nom du fichier]`, il y a beaucoup de choses, mais le contenu du pdf est entre parenthèses, suivi de l'opérateur Tj.
- `-no-shell-escape` bloque uniquement l'exécution de commande (le `\input{"|commande"}`), pas la lecture normale d'un fichier avec `\input`. J'ai cru au début que ça bloquait tout `\input`.
- Lire un fichier et écrire un fichier n'ont pas les mêmes règles de sécurité en LaTeX : lire (`openin_any`) autorise un chemin absolu par défaut, écrire (`openout_any`) le refuse par défaut. C'est pour ça que `\input` marchait sur un chemin absolu mais pas `\openout`.

## Commandes et outils utilisés
- `nano fichier.tex` : permet de créer un fichier LaTeX.
- `cat fichier` : permet d'afficher le contenu d'un fichier.
- `strings [nom du fichier]` : permet de lire un fichier pdf avec `\pdfcompresslevel=0` dedans.

## Ce qui m'a bloqué
Je ne savais pas comment marchait la syntaxe de base de LaTeX. Je pensais que `-no-shell-escape` m'empêchait d'utiliser `\input` et qu'on devait utiliser `\openout\outfile`, mais en fait c'est ce dernier qui ne marchait pas à cause du chemin absolu qui cassait la compilation.

## À retenir
Il faut mettre en place des cordons de sécurité sur le LaTeX que l'on compile. Il permet de prendre le contrôle de la machine de façon régulière, même avec des blacklists de mots comme j'ai lu ailleurs.
