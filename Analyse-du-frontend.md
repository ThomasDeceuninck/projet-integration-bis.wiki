## Choix des technologie

Pour notre projet nous avons décidé de nous tourner vers du React native pour plusieurs raisons.


 - Nous avions comme but de développer notre application sur android ainsi qu'iOS. React Native nous permettait donc d'avoir un seul code qui fonctionnait sur les deux OS, nous évitant donc d'avoir deux équipes devant chacune rédiger un code adapté à une plateforme. Grace à cela, nous pouvons passer plus de temps sur les fonctionnalités de notre application.

 - React Native a une communauté très active qui développe énormément de modules différents permettant de répondre à un peu près tous les besoins qu'un développeur pourrait avoir grâce aux fréquents ajouts et mis à jours disponibles.

- Plusieurs membres de notre groupe étaient déja familier à React Native et nous ont vendu sa facilité à prendre en main. Ce qui une fois de plus, nous permettrait de gagner du temps. De plus, le côté "composant" du framework nous a fortement plu.



## Fonctionnalités


Notre application est coupé en 3 écrans principaux et un de détails. 


### Ecran de connexion



### Ecran de paramètres

Cet écran permet de paramétrer la sensibilité du bracelet. L'utilisateur choisit à partir de quelle intensité du son il veut que le braceles le notifie du bruit autour de lui. La valeur choisie est envoyée en DB et est ensuite gérée par le backend

### Ecran de sons + détails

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


