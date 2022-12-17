# La cible et ses besoins

## Description des cibles, ses besoins, motivations et freins

Nos utilisateurs cibles ont déjà été définis de manière complète dans la partie ["Description des utilisateurs cibles"](https://github.com/AlexandreDoneux/projet-integration-bis/wiki/Description-des-utilisateurs-cibles) du wiki.

Pour résumer, notre projet cible les personnes en situation de déficience auditive, qu'elle soit de transmission ou de perception. Notre projet sera surtout utile aux malentendants sévère pour les prévenir d'un danger qui les entoure où les prévenir de l'occurrence d'un certain son, d'un certain mot prononcé autour d'eux.

Il est donc évident que notre projet doit prendre en compte, d'un point de vue accessibilité, les difficultés des malentendants. 

## Préoccupations environnementale ou sociétale des cibles

Nos cibles n'ont pas vraiment de préoccupations propres. Elles peuvent en avoir mais ce n'est pas forcément quelque chose qui leur est propre.

# Démarche RSE 

## ODD

Notre projet peut répondre à trois Objectifs de développement durable : 
- 3 : Bonne santé et bien être
- 10 : Inégalités réduites
- 12 : Consommation et production durable

### Bonne santé et bien être / Inégalités réduites

Le but de base de ce projet est d'aider les personnes malentendantes dans la vie de tous les jours. Ce projet permettrai de faciliter leur vie et les protéger de dangers potentiels.

### Consommation et production durable

Cet aspect est plutôt lié à l'utilisation et la production des bracelets dans notre projet. Cet aspect sera développé plus bas dans les sections ["Économie circulaire"](https://github.com/AlexandreDoneux/projet-integration-bis/wiki/Déontologie-et-RSE-:-Réflexions,-analyses-et-actions#économie-circulaire) et ["Green IT"](https://github.com/AlexandreDoneux/projet-integration-bis/wiki/Déontologie-et-RSE-:-Réflexions,-analyses-et-actions#green-it) mais l'idée principale est de limiter les déchets dans la vie des bracelets. On voudrions faire en sorte que les bracelets soient vendus en tant que service plutôt que bien. Cela permettrait à quelqu'un d'autre des les utiliser lorsqu'un utilisateur n'en a plus besoin. Nous voudrions également faire en sorte que un problème matériel sur un bracelet soit facilement repérable et réparable.

 
![arton5677](https://user-images.githubusercontent.com/94830560/206867814-78e30573-3ec7-43cc-afec-4ed7de786d77.jpg)


## Économie circulaire

Notre projet peut correspondre à deux boucles de l'économie circulaire : **réparer** et **réutiliser**.

### Réparer

Comme énoncé précédemment, nous aimerions mettre en pouvoir détecter un problème hardware sur les bracelets et faire en sorte qu'ils soient le plus possible réparable. 

Nous avons déjà pensé à deux possible manières de détecter un problème hardware : 
- Mécanisme hardware 
- Conception permettant une vérification plus aisée de la détection des problèmes

Ajouter des mécanismes de vérification en utilisant du hardware supplémentaire entrainera obligatoirement plus de déchets. Modifier la conception changera peut être également la quantité de matériel nécessaire mais moins selon nos estimations. Ce sont des données à calculer dans le futur. 

Pouvoir déterminer où se trouve le composant défectueux d'un matériel ne sert à rien si on ne rend pas ce matériel réparable. C'est pour cela que nous souhaitons également faire en sorte que que les bracelets soient facilement réparable. Nous pouvons faire en sorte qu'un maximum de composants sont indépendants les uns des autres au niveau de la construction. et donc, que si on doit remplacer un composant on ne doive pas en remplacer d'autres dû au fait qu'ils sont trop soudés ensemble.

Pouvoir détecter le matériel hardware défectueux et améliorer la réparabilité sert aussi un autre objectif : réutiliser.

### Réutiliser

Au lieu de vendre les bracelets comme un produit on peut les vendre comme un service. Cela permettrait de donner une vie plus longue aux bracelets qui ne serviraient plus à quelqu'un. (Nous pouvons penser aux personnes qui n'auront pas besoin des bracelets éternellement.)


## Green-IT

En plus de limiter les déchets en encourageant la réutilisabilité et la réparabilité (voir [Économie circulaire](https://github.com/AlexandreDoneux/projet-integration-bis/wiki/Déontologie-et-RSE-%3A-Réflexions%2C-analyses-et-actions#economie-circulaire)), on aimerait dans le futur améliorer notre projet pour limiter ses dépenses énergétiques. Cela peut passer par : 
1. L'optimisation du traitement des données et des calculs au niveau du téléphone mobile. Diminuer la charge de travail permets de dépenser moins d'énergie et peut même être bénéfique aux capacités de notre produit.
2. La modification de la communication entre le téléphone et les bracelets. Nous envoyons pour le moment de manière continue des données enregistrées par les bracelets vers le téléphone. Cette communication peut être gourmande et il est possible de modifier des choses pour diminuer cette consommation (modification de la vitesse et fréquence de transfert, utilisation de BLE au lieu de Bluetooth classique, etc.)

Bien évidemment des études sont nécessaires pour estimer si ces solutions sont faisables.

## Accessibilité numérique

### Malvoyance

Nous aimerions dans le futur ajoutera une fonctionnalité permettant de modifier la taille de caractère utilisé dans notre application. Pour éviter de devoir passer par une page de paramètres nous aimerions mettre en place cette modifications via les boutons de volume de l'appareil. Vu que ce sont des boutons physiques on peut y accéder directement et ça ne posera pas de problème point de vue son car nous n'en utiliseront pas. Cette fonctionnalité est possible et déjà utilisée sur de nombreux appareils mobiles pour permettre aux utilisateurs de modifier la taille de caractère dans leur messagerie par exemple.

Nous ne pouvons malheureusement pas vraiment mettre en place des solutions pour les personnes atteintes de cécité sévère voir complète. En général on communique avec ces utilisateurs soit via une surface générant du morse, ce qui est très peu pratique sur une application mobile, soit via le son. Sauf qu'ici la cible est spécifiquement les personnes souffrantes de problèmes auditifs. Cette deuxième solution n'est donc pas possible.

### Autres (Daltonisme, trouble de l'attention, ...)

Nous visons à garder une UI simple et facile à utiliser en évitant des animations et structures pouvant perturber certaines personnes. Notre UI étant simple et relativement limité, on aura d'office un environnement ne posant aucun problème aux utilisateurs atteint de daltonisme.

## Accessibilité du site web

En dehors de notre projet à proprement parler nous aurons dans le futur un site présentant notre produit et permettant d'acquérir notre service. Il faut pour ce site aussi respecter des règles d'accessibilité. Nous voulions respecter les éléments suivants : 

- **Limiter la complexité du site** : Au plus le site est simple, au mieux l'expérience utilisateur sera et au plus facile l'utilisateur aura pour utiliser notre site. 

- **Eviter des animations et designs distrayants** : Un design distrayant, voir des animations peuvent être très embêtants pour certaines personnes. Notamment les personnes atteintes de troubles de l'attention. Limiter ces éléments améliorera grandement leur expérience utilisateur.

- **Sous-titrage en plusieurs langues de potentiels vidéo informatives** : Cette élément peut être bénéfique au personnes malentendantes (la cible de notre projet), ainsi qu'aux personnes n'étant pas familier avec la langue des vidéos utilisées.

- **Bien structurer la page web en utilisant des balises et notations adaptées** : HTML possède de nombreuses balises et outils à ajouter dans la structure du site web. Leur présence peut faciliter leur utilisation avec des outils d'accessibilité pour personnes malvoyantes comme par exemple ses outils lisant la structure d'une page web, ainsi que l'accès aux éléments d'une page web à l'aide de la touche ``Tab``.

- **Choix des couleurs/représentations en prenant en compte les problèmes de daltonisme** : Une personne souffrant de Daltonisme peut avoir des problèmes pour distinguer différentes couleurs. Nous voulons donc faire attention lors de l'utilisation des couleurs ou du type de représentations utilisées dans notre site. Le cas connu est celui des graphiques où les différentes couleurs ne sont pas distinguables pour une personne Daltonienne.



