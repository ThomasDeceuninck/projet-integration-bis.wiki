# Branches

## main

La branche main sert à accueillir des versions fonctionnelles et finales de notre projet. Une fois une version finie on va merge la branche dev avec la branche main à l'aide d'un rebase et d'un fast forward.

## dev

La branche dev accueille des versions non finies de notre projet. Elle comporte toutes les fonctionnalités qu'on considère comme finie.

## branches de features

On créera une branche par feature définie par une US. Dès qu'une feature est terminée on émergera sa branche Ave la branche dev à l'aide d'un rebase et d'un fast forward. Chaque branche doit avoir un nom commençant par "feat_" pour comprendre qu'il s'agisse bien d'une branche feature.


# Messages de commit

## Forme du commit

Chaque commit doit avoir la même forme : 

1. premier paragraphe (titre) : comporte le type de commit (voir plus bas) et décrit brièvement le changement.
2. deuxième paragraphe : indique pourquoi le changement a été fait (bug, amélioration, etc.) et décrit plus précisément le changement.
3. troisième paragraphe : indique à quelle US et quelle issue le commit fait référence. Si il ferme l'issue on le note aussi.

## Types de commits 

- [FEAT] : ajout/modification d'une feature
- [FIX] : correction d'un bug 
- [REFACTOR] : refactoring d'un code
- [DOCS] : changement apportés dans des fichiers de documentations (README ou autre fichiers Markdown)
- [STYLE] : changements dans le code ne changent pas son fonctionnement/réorganisation (restructure, ajout d'espaces, etc.)
- [TEST] : ajout et/ou modifications de tests
- [REVERT] : On repart vers un ancien commit
- [FILE] : changement dans l'organisation des fichiers

Ces types sont inspirés de l'article de [freecodecamp.org](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/). Nous les avons un peu adaptés à notre sauce.

## Autres bonnes pratiques

- Le premier paragraphe ne devrait pas faire plus de 50 caractères. Le deuxième plus de 72 caractères.
- Être direct dans les messages en éliminant le plus possible des mots inutiles.
- Écrire à l'impératif, comme si on donnait un ordre ou on faisait une demande.
- ....
