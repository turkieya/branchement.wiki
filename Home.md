# Stratégies de branchement
Les stratégies de branchement sont des approches différentes pour gérer les branches dans un dépôt Git. <br>Voici un tableau comparatif des stratégies de branchement les plus courantes :
| Stratégie        | Avantages           | Inconvénients|	Problème résolu |	Exemple de projet adéquat  |
|:---------------- |:-------------------|:----------------|:----------------|:----------------|
|Git-flow	| Formalisé, structuré, bonne gestion des versions|	Lourd, complexe, nécessite une certaine expertise |	Gestion des versions et des releases structurée |	Projets complexes avec de multiples branches de développement|
|GitHub-flow |	Simple, facile à utiliser pour les petites équipes |	Peut être trop simpliste pour les projets complexes	| Gestion de versions simple, idéal pour les petites équipes | Petits projets collaboratifs|
|Gitlab-flow|	Gestion de versions et d'environnements de déploiement avancée|	Peut être trop compliqué pour les petites équipes	|Gestion de versions et d'environnements de déploiement avancée |	Projets de développement complexes et évolutifs|
|Trunk-based|	Simple, rapide, permet de livrer rapidement	| Risque de conflits, moins adapté aux projets complexes |	Développement rapide, idéal pour les projets agiles et les startups |	Startups et projets agiles avec des délais de livraison courts|

### Git-flow
Git-flow utilise les branches suivantes :

> * **master** : branche principale où les versions stables sont disponibles pour les utilisateurs finaux
> * **develop** : branche où tous les développements sont effectués et fusionnés en préparation pour la prochaine version
> * **feature** : branche utilisée pour développer de nouvelles fonctionnalités
> * **release** : branche utilisée pour préparer une nouvelle version pour le déploiement
> * **hotfix** : branche utilisée pour corriger rapidement les erreurs critiques sur la branche master.

### GitHub-flow

GitHub-flow utilise les branches suivantes :

> * **master** : branche principale où les versions stables sont disponibles pour les utilisateurs finaux.
> * **feature** : branche utilisée pour développer de nouvelles fonctionnalités.

### Gitlab-flow

Gitlab-flow utilise les branches suivantes :

> * **master**: branche principale où les versions stables sont disponibles pour les utilisateurs finaux.
> * **develop**: branche où tous les développements sont effectués et fusionnés en préparation pour la prochaine version.
> * **feature**: branche utilisée pour développer de nouvelles fonctionnalités.
> * **release**: branche utilisée pour préparer une nouvelle version pour le déploiement.
> * **hotfix**: branche utilisée pour corriger rapidement les erreurs critiques sur la branche master.
> * **deploy**: branche utilisée pour déployer une version en production.

### Trunk-based

> Trunk-based utilise une seule branche principale, généralement appelée master ou main, où tous les développements sont effectués et intégrés. Les fonctionnalités sont développées en petits morceaux et intégrées au fur et à mesure qu'elles sont terminées, plutôt que d'être développées sur des branches séparées. Les corrections de bugs sont effectuées directement sur la branche principale, sans nécessité de créer une branche distincte.

___

## Voici un exemple complet de Gitflow:

![alt text](https://leanpub.com/site_images/git-flow/git-flow-nvie.png "gitflow")

* **Étape 1** : Initialisation du dépôt Gitflow.<br>
Tout d'abord, il faut initialiser le dépôt Gitflow en créant une branche principale appelée "master" et une branche de développement appelée "develop".

```
$ git init
$ git checkout -b develop
$ git checkout -b master
```

* **Étape 2** : Création de la branche de fonctionnalité.<br>
Pour ajouter une nouvelle fonctionnalité, une branche de fonctionnalité doit être créée à partir de la branche de développement.
```
$ git checkout -b feature/login develop
```
* **Étape 3** : Développement et validation de la fonctionnalité.<br>
La branche de fonctionnalité est utilisée pour développer la nouvelle fonctionnalité. Une fois la fonctionnalité développée et validée, elle doit être fusionnée avec la branche de développement.
```
$ git checkout develop
$ git merge --no-ff feature/login
```
* **Étape 4** : Préparation de la release.<br>
Une fois que suffisamment de fonctionnalités ont été développées et validées, une release doit être préparée en créant une nouvelle branche de release à partir de la branche de développement.
```
$ git checkout -b release/1.0.0 develop
```
* **Étape 5** : Validation et correction de la release<br>
La branche de release est utilisée pour valider et corriger les derniers bugs et problèmes avant la sortie de la release. Une fois la validation terminée, la branche de release doit être fusionnée avec la branche de développement et la branche master.
```
$ git checkout develop
$ git merge --no-ff release/1.0.0
$ git checkout master
$ git merge --no-ff release/1.0.0
$ git tag -a 1.0.0 -m "Version 1.0.0"
```
* **Étape 6** : Correction de bugs<br>
Si des bugs sont découverts après la sortie de la release, ils doivent être corrigés dans une branche de hotfix.
```
$ git checkout -b hotfix/1.0.1 master
```
La branche de hotfix est utilisée pour corriger les bugs de la release. Une fois la correction terminée, la branche de hotfix doit être fusionnée avec la branche de développement et la branche master.
```
$ git checkout develop
$ git merge --no-ff hotfix/1.0.1
$ git checkout master
$ git merge --no-ff hotfix/1.0.1
$ git tag -a 1.0.1 -m "Version 1.0.1"
```
* **Étape 7** : Suppression des branches<br>
Une fois que la release ou le hotfix est terminé, les branches associées peuvent être supprimées.
```
$ git branch -d feature/login
$ git branch -d release/1.0.0
$ git branch -d hotfix/1.0.1
```
## Conclusion
Gitflow est une stratégie de branchement efficace pour gérer les versions du logiciel et les releases. Bien que cela puisse sembler complexe au premier abord, une fois maîtrisée, cette stratégie peut aider les développeurs à travailler de manière plus efficace et à maintenir leur code en bon état de fonctionnement.