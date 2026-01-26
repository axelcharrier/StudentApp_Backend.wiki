# Base du git flow
Le but est de mettre en place certaines règles sur le repository git.

## Branche par branche
**La branche Master/Main**
On ne peux pas merge directement sur cette branche, seul un 'administrateur du projet' pourra le faire sous certaines conditions. Cette branche représente la version en production.

**La branche Develop**
De cette branche, on peut tirer de nouvelles branches afin de pouvoir développer de nouvelles fonctionnalités. Tous les développeurs y ont accès. C'est uniquement depuis cette branche que l'on peut merge sur la branche 'Master'.

## Développer une nouvelle fonctionnalité
1) Créer une branche depuis la branche develop
2) On développe sur notre nouvelle branche
3) On push notre nouvelle branche
4) Cette branche passe la pipeline
5) On merge la branche via une PR