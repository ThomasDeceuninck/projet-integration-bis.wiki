## Frontend

### App.js

Sur cette page se trouve la centralisation de notre projet. Il sert d'une part à appeler et afficher les différents composants react décrit dans le point suivant, mais également de centre "d'écoute" du bracelet et d'appels des différentes fonctions stockées en backend. La classe principale de la fonction possède également des informations relatives à l'envoi, la réception et le traitement des données et requêtes relatives au bracelet. 

### Component

les fichier Component possède 3 fichiers: 
- blocBoutons.js
- BoutonConnectDevice.js
- BoutonScanBluetooth.js


### assets

le fichier asset permet de stocker les différentes images relative à notre application en frontend. Toutes ces images sont en format PNG

### Node.js et packages

Node.js est un fichier par défaut qui stocke tout les packages utilisés par notre application. Les plus marquant sont:
- **React** et **React-native**, Les packages classiques pour notre application frontend.
- **React-Native-SQlite-storage**, ce package nous permettra de créer et gérer une base de donnée sans api ni serveur directement à partir de notre application, que ce soit à l'installation ou l'utilisation.
- **fft-js**, ce package nous permettra de faire des transformées de Fourier essentiels pour notre traitement de signux en lien avec la reconnaissance de mots. Ce package à longtemps été en concurrence avec d'autre dont celui de **fourier-transform** mais moins utilisable que notre choix final pour cause de lisibilité des retours.
- **react-native-bluetooth-classic**, ce paquet apporte tout ce qu'il nous faut pour gérer les protocoles bluetooth avec le bracelet. il inclut également beaucoup de sécurités déja implémentées avec ce paquet. pour plus de renseignment consultez la partie sur la sécurité. 
- **expo**, ce paquet nous permet de simuler l'application sur notre téléphone en temp réel selon l'état de notre code le temp que les 2 appareils sont sur le même sous-réseau ipv4. Ce paquet par contre ne s'occupe pas de la partie hébergement qui sera un fichier téléchargeable.



## Backend

### tds.js



### DBCreation.js

## Microprocesseur