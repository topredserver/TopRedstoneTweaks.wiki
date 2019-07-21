* Allais sur la branche 'master': `git checkout master`.
* Assurer vous d’être sur la branche 'master': `git branch`.
* Si vous été bien sur la branche 'master' continuer, si non regler les problemme et passer sur la branche master.
* Récupérer les dernière modification fait sur la branche master avec `git pull`.
* Crée votre nouvelle branch avec la commande `git checkout -b <new_branch_name>`.
* Coder votre modification.
* Ajouter les modification a votre nouveau commit avec la commande `git add -p <path_project>`.
* Si vous avais de nouveau fichier a ajouter fait: `git add <path_file>`.
* Une fois tout vos modification ajouter crée un commit avec la commende: `git commit -m "<the_changes>"`.
* Puis push votre commit sur le server: `git push -u origin <new_branch_name>`.
* Une fois push, allais fair un pull requests.

* new_branch_name: 
 * Max: 24 char
 * Décrit la modification de la branch
 * les espace sont remplacer par des '_' 
 * tout en minuscule
* the_changes: 
 * Max: 32 char
 * décrit le commit actuel
 * tout en minuscule