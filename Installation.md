# Installation de l'application

Nous nous concentrons sur la création d'une application disponible pour Android. Une amélioration future sera de également le rendre utilisable sur IOS.

Bien que mettre notre application disponible sur un store (par exemple Google play store) est une bonne idée, il faudra aussi le rendre accessible dans ces versions test. Pour cela on va mettre à disposition un fichier .apk sur notre Github qui permettra de télécharger l'application sur un Android.

# Fichier apk et comment le créer

## Qu'est-ce qu'est un fichier apk

Un fichier avec l'extension .apk est un exécutable Android (Android Package) qui permets de lancer toutes les actions permettant l'installation d'une application mobile. C'est un peu un équivalent à un fichier .exe sur windows ou .dmg sur Mac. Quand on l'exécute, le fichier app va placer tous les fichiers importants où il faut puis va se refermer. Quand on télécharge une application d'un store, celui-ci télécharge en fait un fichier app et le lance. Attention cependant aux fichier app qu'on peut trouver sur internet, certains peuvent être malveillant. 

## Créer un fichier apk

Dans le cadre du test de la communication Bluetooth on sera obligé de tester l'application directement sur un smartphone en le téléchargeant vu qu'il est très complexe de faire fonctionner le Bluetooth sur expo Go. On le mettra dans le Github pour le stage de développement mais il est intéressant de le mettre ensuite sur le playstore.


1. Installer expo-cli et eas-cli en global. 
```
npm install --global expo-cli eas-cli
```

2. Créez vous un compte expo à [cette adresse](https://expo.dev). C'est sur votre compte expo que vous pourrez visualiser votre projet et récupérer l'apk.

3. Connectez vus avec ``expo login``et vérifiez que vous êtes connecté avec ``expo whoami``.
```
expo login
expo whoami
```

4. Un build eas donnes de base build file pour le play store. Pour avoir un .apk créez un fichier une fichier eas.json qui paramètres un build. Le paramètre ``"buildType": "apk"``indique qu'on veut un fichier .apk. On peut obtenir une forme de base du fichier ``eas.json`` en tapant la commande ``eas build:configure`` dans le terminal.
```
{
  "build": {
    "preview": {
      "android": {
        "buildType": "apk"
      }
    },
    "preview2": {
      "android": {
        "gradleCommand": ":app:assembleRelease"
      }
    },
    "preview3": {
      "developmentClient": true
    },
    "production": {}
  }
}
```

5. Lancez le build de l'apk.
```
eas build --platform android --profile preview
```
Le flag ``--platform`` indique pour quelle plateforme on veut build. Sa valeur peut être android, ios ou all. On se concentre sur Android dans on va mettre la première option. Le flag ``--profile`` indique quel profile de build on veut utiliser du fichier ``eas.json``. Ici on utilise le profile preview. 

Acceptez les différentes propositions données (création d'un projet, création d'une keystore) et attendez. Le build peut prendre quelques minutes.

6. Allez chercher l'apk sur votre compte expo.





## Mettre à disposition l'app sur un store

On crée un fichier apk capable d'être envoyé à un store.

// à compléter plus tard :

# Installation de l'application de développement

Pendant le développement du projet nous voulions utiliser Expo qui utilise une application, Expo Go, pour faire tourner à distance notre application mobile. C'est très utile car on ne dois pas build le fichier .apk et télécharger l'application à chaque fois qu'on veut tester quelque chose. Le problème est qu'on ne peut pas faire tourner n'importe quelle librairie et utiliser n'importe quelle fonctionnalité du smartphone sur lequel on fait tourner Expo Go. On ne peut par exemple pas faire fonctionner le bluetooth.

Nous sommes tombé sur une solution : le client dev Expo. L'idée est d'avoir une application comme Expo Go mais on ne la build qu'une seule fois. On est pas limité aux bibliothèque utilisées par Expo Go mais on peut utiliser les bibliothèques que l'on veut.

## Installer expo-dev-client et configuration du build EAS

Dans un premier temps il faut installer expo-dev-client. La documentation officielle de Expo propose cette commande : 
```
npx expo install expo-dev-client
```

_rem_ : cette commande mets expo-dev-client comme dependency dans ``package.json``. On en a besoin uniquement pour le développement. Il faut tester de le mettre dans la section devDependencies.

On fera ensuite un build EAS comme dans l'explication plus haut (installation de l'application). Mais il faut d'abord le paramétrer. On va ajouter un type de build dans ``eas.json``. On ajoutera dans ``build``: 
```
"development": {
        "developmentClient": true,
        "distribution": "internal"
      }
```

_rem_ : ``"developmentClient": true `` indique que le build sera utilisé pour un client dev Expo. Ces deux paramètres sont les paramètres par défaut de development. Donc tant que vous avez un type de build appelé "development" dans la liste de build de ``eas.json`` ça devrais fonctionner. Ce sont aussi les paramètres présent lorsqu'on crée un fichier de base avec la commande ``eas build:configure`` en terminal.

## Build EAS et installation de l'application

Comme dans le point précédent vous avez besoin d'un compte Expo et vous devez faire un build EAS. On utilise la même commande excepté qu'on utilise le build "development" : 
```
eas build --profile development --platform android
```

Vous devrez ensuite vous rendre sur votre compte où accéder à l'url fournie après le build et vous connecter. De là vous devrez télécharger le fichier .apk et installer l'application. On vient en quelque sortes de créer un Expo Go personnalisé avec les modules qu'on veut.

⚠️ Attention : à chaque fois que vous avez besoin d'un nouveau module il faudra refaire un build et retélécharger l'application.

## Lancement du projet et initialisation de l'application de développement

Pour faire tourner l'application il faut taper la commande : 
```
expo start --dev-client
```

En allant sur l'application dev qu'on vient de téléchargé (Expo Go personnalisé) on peut taper l'url pour faire tourner notre application. On peut aussi, et c'est plus facile, scanner le QR code fourni par le terminal suite au lancement de l'app dans l'application Expo Go (la vraie). Expo Go se chargera de fournir l'url à notre application dev. On a alors accès à notre application en développement depuis l'application dev.


# Bibliographie (à développer)
https://www.phonandroid.com/qu-est-ce-qu-un-fichier-apk-android.html

https://www.frandroid.com/comment-faire/tutoriaux/184151_comment-installer-un-fichier-apk-sur-son-terminal-android

https://dev.to/chinmaymhatre/how-to-generate-apk-using-react-native-expo-kae

https://instamobile.io/android-development/generate-react-native-release-build-android/

https://docs.expo.dev/build/setup/

https://docs.expo.dev/development/getting-started/

https://docs.expo.dev/development/build/

https://docs.expo.dev/build/eas-json/
