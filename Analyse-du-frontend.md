# Choix des technologie

## Choix final

Pour notre projet nous avons décidé de nous tourner vers du **React native** pour plusieurs raisons.


 - React Native permets d'avoir un même code qui peut être utilisé par Android et IOS. On limite le code spécifique aux systèmes d'exploitation. On s'est cependant, pour ce projet, focalisé sur l'implémentation de la solution sur Android. On voit à l'avenir la possibilité de créer une application mobile hybride.

 - React Native a une communauté très active qui développe énormément de modules différents permettant de répondre à un peu près tous les besoins qu'un développeur pourrait avoir grâce aux fréquents ajouts et mis à jours disponibles.

- Plusieurs membres de notre groupe étaient déja familier à React JS et nous ont vendu sa facilité à prendre en main. Ce qui une fois de plus, nous permettrait de gagner du temps. De plus, le côté "composant" du framework nous a fortement plu. React Native est une couche supérieure à React JS pour pouvoir l'utiliser dans le développement mobile.



## Outils supplémentaires

Tester notre code en créant un fichier .apk à installer à chaque fois est clairement impossible. Il faut d'abord build le fichier, le télécharger et ensuite installer l'application. La manipulation peut facilement prendre un quart d'heure ce qui est très contraignant.

Nous voulions donc dans un premier temps utiliser l'outil expo qui permets de faire tourner l'application sur notre ordinateur et d'y accéder sur un réseau local depuis l'application "Expo Go". L'utilisation est très simple et nous permets d'éviter le build du fichier apk. Un gros problème cependant est le fait qu'on ne peut pas utiliser n'importe quelle librairie. Seulement une certaine quantité déjà prévues par Expo Go. Nous ne pouvions par exemple pas utiliser la communication Bluetooth de notre téléphone, qui est la base de notre projet.

Nous avons contourné ce problème en créant un client de développement expo. L'idée est de recréer une application Expo Go personnalisée avec les librairies qu'on veut. Nous abordons les étapes à suivre dans le point [manuel d'installation](https://github.com/AlexandreDoneux/projet-integration-bis/wiki/Installation#installation-de-lapplication-de-développement) du wiki.

## Retrospective

En rétrospective notre choix n'était pas le plus adapté dû au coté traitement de signaux de notre projet pour la reconnaissance de mot. Nous devons traiter des informations rapidement et en grand nombre. Dan ce genre de cas l'utilisation du language python aurait plus efficace au vu de sa vitesse de calcul et de traitement de grand nombre de données. Nous ne pouvons dans notre cas pas utiliser de python pour traiter les données. Voilà pourquoi nous aurions du chercher une technologie permettant l'utilisation de python, ou alors, basé sur python.

# Fonctionnalités


Notre application est coupé en 3 écrans principaux et un de détails. 


## Ecran de connexion

 l'écran qui va permettre à l'utilisateur de se connecter à ces bracelets. L'idée de base est de faire un Scan Bluetooth et d'afficher une liste des appareils disponibles à proximité et qui pourraient être un bracelet. Nous avons pour le moment hardcodé un nom de module Bluetooth à pré-sélectionner.

Nous avons donc deux boutons : 
- Un bouton effectuant un Scan des appareils Bluetooth disponible aux alentours.
- Un bouton permettant de se connecter à l'appareil Bluetooth qu'on a pré-sélectionné, le bracelet Bluetooth.

## Ecran de paramètres

Cet écran permet de paramétrer la sensibilité du bracelet. L'utilisateur choisit à partir de quelle intensité du son il veut que le braceles le notifie du bruit autour de lui. La valeur choisie est envoyée en DB et est ensuite gérée par le backend

## Ecran de sons + détails

L'écran de sons liste les différents sons enregistrés par l'utilisateur.
Lors de la première utilisation de l'application, seul un bouton "Ajouter" se trouve sur cette page. Il permet d'aller vers la fenêtre de détails de sons afin de créer le son souhaité.

Sur cette nouvelle page ouverte, l'utilisateur arrive sur les caractéristiques du son qu'il veut créer. Il a la possibilité de : 

 - Ajouter une description au son

 - Enregistrer, écouter et supprimer le son

 - Choisir parmi les vibrations proposées pour en lier une à son mot, les vibrations sont stockées dans la DB

Une fois terminé, l'utilisateur doit appuyer sur le bouton confirmer afin d'envoyer toutes ces valeurs en DB. Le son enregistré sera ensuite récupéré et utilisé par le backend au niveau de la reconnaissance vocale.

Les sons enregistrés sont donc affichés.
 - Appuyer simplement sur un des "boutons son" permet de sélecitonner/désélecionner. Ce qui met un boolean à true ou false, en fonction de ça, l'utilisateur sera notifié, ou pas, quand ce son sera détecté par le bracelet.

 - Appuyer longuement rouvrira la page comme lors de la création du son afin de le modifier ou le supprimer 


