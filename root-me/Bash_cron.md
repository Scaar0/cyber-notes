# Bash - cron

Plateforme : Root-Me (catégorie App - Script)
Date : 27/11/2026
Difficulté : facile
Durée : environ 1h

## Objectif
Trouver comment exploiter un fichier qui permet d'ajouter des tâches planifiées système sous Linux.

## Ce que j'ai compris
- Un `cron.d` est un dossier qui contient les fichiers des tâches à exécuter.
- `chmod` est filtré par l'umask, il faut donc utiliser `a+rx` ou `o+rx` pour que la catégorie "autres" ait le droit d'exécuter/lire.
- Si on peut ajouter des tâches dans le cron.d, alors elles sont exécutées avec les droits du créateur.

## Commandes et outils utilisés
- `ls -al` : regarder les droits des fichiers cachés ou non.
- `stat` sur un dossier permet de voir les timestamps `Access`/`Modify` pour s'assurer qu'un processus externe le traite.
- `cat [nom fichier]` : afficher le contenu d'un fichier.

## Ce qui m'a bloqué
Je n'avais pas de documentation, donc pas d'indication sur par où commencer. Il y a aussi eu le problème des droits : j'avais beau avoir trouvé la vraie solution, il manquait une bonne configuration des droits pour que ça marche. Comprendre le script `ch4` a aussi été compliqué. Enfin, la sortie était cachée, donc il fallait rediriger mes résultats dans un fichier, ce qui a bien compliqué la tâche de savoir si des choses marchaient ou non.

## À retenir
Les droits doivent être bien configurés sur un `cron.d`, ainsi que sur le reste, pour avoir le comportement voulu.