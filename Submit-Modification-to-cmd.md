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
* Une fois push, allais fair un pull requests.<br>

***

* > `new_branch_name`: <br>
 Max char: 24<br>
 Décrit la modification de la branch<br>
 les espace sont remplacer par des '_' <br>
 tout en minuscule<br>
* > `the_changes`: <br>
 Max char: 32<br>
 décrit le commit actuel<br>
 tout en minuscule