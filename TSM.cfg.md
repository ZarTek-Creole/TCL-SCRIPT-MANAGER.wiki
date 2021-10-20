Le fichier configuration TSM.cfg est en format JSON.
Il est nécessaire au bon déroulement de TCL-SCRIPT-MANAGER

Le fichier TSM.cfg peut être mis a différemment emplacement le premier emplacement où il sera trouver sera charger uniquement

### Ordre de recherche de celui-ci:
1. Répertoire courant du script
2. Répertoire courant d'exécution de TSM
3. Répertoire /etc/tsm
4. Répertoire /usr/etc

il contient différentes sections , voici la liste:

****La section eggdrop****

* binary : doit contenir le chemin physique du binaire eggdrop
* installdir : Repertoire vers le quel les scripts doivent être installer


****La section sources****

Contient des chemin physique vers des listes de sources ou des lien internet vers des listes de sources

****La section list****

Options pour la commande ./TSM list
* limit : nombre de résultat maximum qui peut être afficher


****La section search****

Options pour la commande ./TSM search
* limit : nombre de résultat maximum qui peut être afficher
