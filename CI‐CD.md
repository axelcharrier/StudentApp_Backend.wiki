# Les grandes lignes du CI/CD

## L'intégration continue (CI)
Le but de l'intégration continue est d'intégrer du code continuellement dans un 'référentiel de code source' (un repo git). Le rôle de cette première étape est de merge automatiquement le nouveau code en le faisant passer certains tests.

### Les différentes étapes de la CI
1) Le développeur push du code sur le repo
2) Une pipeline de CI se lance 
	1) Si la pipeline passe, on peut créer une PR
	2) Sinon, on refuse de créer une PR jusqu'à ce que la pipeline passe
3) On merge la PR créée

Le but est de tester pour chaque branche l'intégration du nouveau code.
(Les paramètres du projet peuvent varier, il s'agit ici d'un exemple.)
## Le déploiement continu (CD)
Le but du déploiement continu lui, est de déployer automatiquement dans les différents environnements de l'application. 