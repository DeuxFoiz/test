# Research Assistant — application web

Interface mobile et desktop de Research Assistant, avec les composants du PC : sélecteur de modèles avec recherche et favoris, configuration partagée, discussions et droits.

Adresse prévue : https://deuxfoiz.github.io/test/

Le moteur RA fonctionne sur votre ordinateur ; ce site ne l’héberge pas. Démarrez `web serve` ou
`messaging serve --web`, puis indiquez dans l’interface son adresse accessible et votre jeton d’accès.
Depuis ce site HTTPS, le moteur doit être accessible en HTTPS et autoriser l’origine `https://deuxfoiz.github.io`.
Les clés des fournisseurs restent côté moteur ; le jeton saisi dans l’interface reste en mémoire.

Build issu du dépôt Research Assistant, commit `caaa75891`.
Ce dépôt contient uniquement le client compilé, sans réglages, clés, contenu de coffre ni journal.

Les discussions PC et les réglages sont consultables depuis le moteur local. Pour les modifier et poursuivre le même fil, installer la version correspondante du plugin Obsidian et garder un panneau de chat RA ouvert sur le PC. Sans ce relais, l’interface indique explicitement la lecture seule.
