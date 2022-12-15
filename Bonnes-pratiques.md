# Ecriture du code

nous avons défini un ensemble de règles à suivre pour améliorer la qualité du code. Que ce soit d'un point de vue lisibilité et fonctionnalité.

- Utilisation de commentaires adéquats expliquant des parties de codes pouvant être complexe à comprendre.
- Utilisation de commentaires pour décrire le but, les paramètres et les valeurs renvoyées par une fonction.
- Utilisation de 4 espaces au lieu d'un Tab pour l'indentation.
- Mettre en place des vérifications sur les valeurs traitées.
- Mettre en place des systèmes de try-catch pour détecter un maximum d'erreur et y répondre le plus efficacement possible.
- Utiliser des noms de variables, fonctions, etc. de manière adéquate pour que leur but dans le code soit compréhensible.
- Import des paquets au début des fichiers.
- Import uniquement de ce dont on a besoin dans une librairie. Pas d'import superflu.
- Séparation des imports en paragraphes en fonction de leur type (import d'un composant d'un autre fichier, d'une librairie, d'un composant externe, etc.).
- Bloquer les versions des paquets pour éviter des problèmes de compatibilité.
- Utiliser des classes pour définir des composant React et non des fonctions.

Nous nous efforçons à respecter ces règles le plus possible pour garder un code de qualité.


# Outils

## Expo

Comme indiqué dans l'analyse des technologie nous utilisons l'outil Expo pour faire tourner notre application sur un ordinateur et y accéder grâce à une application sur le téléphone mobile. Après avoir testé l'application Expo Go qui permets cela nous sommes parti sur l'utilisation d'un client de développement. C'est une application similaire à Expo Go mais qui permets l'utilisation de n'importe quelle librairie, à où Expo Go ne permets l'utilisation que de celles prédéfinies.

## Outils que nous aurions voulu mettre en place

Des complications au sein du groupe nous ont fortement freiné sur le projet. Il y a plein de choses que nous aurions voulu mettre en place mais qui nous était impossible pour une question de temps. Voici un ensemble de solutions auxquelles nous avons pensé : 

- Utilisation de [**Typescript**](https://www.typescriptlang.org) : c'est un language de programmation basé sur Javascript qui permets de typer les variables qu'on utilise. Cela ajoute une sécurité en plus des notre code car une variable ne peut pas changer de type. On doit le prendre en compte mais cela permets de repérer les erreurs et bugs plus facilement.
- Utilisation d'un **Lint** (ex : [ESlint](https://eslint.org) ) : Un Lint est un outil permettant la vérification automatique d'un code en fonction des règles de codage qu'on lui définit. On peut indiquer au Lint l'ensemble des règles que nous avons décidé de mettre en place et celui-ci nous préviendra dans le cas où elle ne sont as respectées.
- Utilisation de Babel

## Utilisation de [**Babel**](https://babeljs.io) : c'est un transpilateur qui transforme du Javascript moderne en Javascript supporte par les systèmes plus anciens. Pour certains anciens systèmes et browser certaines fonctionnalités ne vont pas correctement fonctionner. Elle va transformer les fonctionnalités au de ES6 ou plus en code Javascript ES5 équivalent. Par exemple les fonctions fléchées et les classes les ont pas forcément supportés par tous les systèmes. Babel transpilera le code pour qu'il soit compréhensible par ceux-ci.



# Accessibilité 
Le point sur l'accessibilité est abordé dans la partie [déontologie et RSE](https://github.com/AlexandreDoneux/projet-integration-bis/wiki/Déontologie-et-RSE-%3A-Réflexions%2C-analyses-et-actions) du wiki.