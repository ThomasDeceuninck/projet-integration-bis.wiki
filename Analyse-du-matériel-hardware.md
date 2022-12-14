# Téléphone mobile

Le téléphone mobile représente une partie importante de notre projet vu que c'est lui qui va effectuer la plupart du traitement de l'information et que c'est lui qui va permettre de paramétrer les bracelets (réveils, seuil de détection des bruits, configuration de sons à détecter, etc.).

## Android

Nous avons décidé de nous consacrer à une version Android pour notre application mobile. Il faut absolument que le téléphone soit assez récent pour pouvoir permettre deux connections bluetooth simultanées. Chaque connexion sera utilisée pour communiquer avec un bracelet, dans un sens ou dans un autre. 

La plupart des téléphones mobiles permettent deux, cinq voir jusqu'à sept connexions bluetooth simultanées. Cela dépends du module qu'il possède et donc de à quel point le téléphone est récent. Les téléphones supportant Bluetooth 5 peuvent avoir jusqu'à 7 connexions simultanées. Pour les téléphones Huawei, ce nombre dépends également du système d'exploitation. La plupart des smartphones modernes peuvent avoir plusieurs connections bluetooth. Il faut juste ne pas avoir un téléphone trop ancien.

Les taches qui doivent être effectuées par le téléphone ne sont pas très lourdes. Il n'y a pas vraiment de nécessités point de vue puissance de calcul.

## IOS

Vu que nous utilisons React Native un portage vers IOS est faisable en reprenant une grande partie du code. Malgré cela nous avons décidé de nous consacrer à la version Android avant d'imaginer une version IOS.

# Bracelets

## Arduino UNO

Nous allons utiliser comme base de nos bracelets des cartes Arduino UNO. Nous n'avons pas en notre possession des cartes de la marque Arduino mais elles sont en tout point pareil (capacités et hardware). La tache principale de l'Arduino sera de récolter les informations du micro et de les communiquer au smartphone via une connexion Bluetooth. Il recevra également des instructions venant du smartphone pour activer un module vibreur indiquant une information au porteur du bracelet. Nous avons ajouté au bracelet une led ayant la même fonctionnalité que le vibreur car la led est plus visible pour observer le fonctionnement. 

![A000066_01 iso_1000x750](https://user-images.githubusercontent.com/94830560/197626279-3eec9ca1-d345-4a83-b71c-2d1ce46d7878.jpg)

On limite au maximum le travail de l'Arduino pour éviter de ralentir le fonctionnement de nos bracelets. Vu que l'Arduino base son fonctionnement sur une boucle, tout traitement de l'information ou action un peu trop lourde risque de la ralentir. Notre projet doit être rapide pour indiquer le porteur du bracelet d'un danger. 

L'Arduino Uno rev3. possède comme microcontroleur un [ATmega328P](http://ww1.microchip.com/downloads/en/DeviceDoc/ATmega48A-PA-88A-PA-168A-PA-328-P-DS-DS40002061A.pdf), utilise une tension de fonctionnement de 5V et une mémoire flash de 32 Kb. Il fonctionne avec une vitesse d'horloge de 16MHz. Il est conseillé d'alimenter l'Arduino avec une tension entre 7 et 12 Volts.

## Micro MAX9814

C'est le micro qui va mesurer l'intensité du bruit qui entoure le porteur du bracelet. Très précis. Connecté à une pin analogique que l'Arduino il pourra renseigner l'intensité du son autour de lui avec 1024 valeurs différentes (valeur écrite sur 10 bits). 

![1 Main_1x_Max9814MikrofonAGCAmplifierVerstarkerModul_800x](https://user-images.githubusercontent.com/94830560/197627750-2e6e362b-e511-4eb4-be1f-da96aa0d067f.jpg)

Nous avions de base opté pour un micro de type KY-037 mais nous nous sommes rendu compte après des tests qu'il s'agissait plutôt d'un capteur sonore plutôt que d'u micro. Il n'était pas du tout adapté à notre utilisation. Il est capable de détecter un fort bruit très proche mais pas de manière précise. Il est plutôt utilisé pour détecter un applaudissement.

## Module Bluetooth HC-05

Module utilisé pour la communication Bluetooth. Il utilise du Bluetooth de classe 2 avec une portée de 10mètres et une puissance maximale de 2,5 mW. On peut accéder à un mode AT en mettant à l'état haut la pin "tenable/key". Le mode AT permets de récupérer et modifier les paramètres du module. On peut par exemple récupérer l'adresse du module, modifier son nom, son PIN, etc.

![1 Main_1x_HC-05BluetoothModule_800x](https://user-images.githubusercontent.com/94830560/197629000-ca553fa5-409c-4ad7-a588-f27dae449248.jpg)

Nous avons également réfléchi à la possibilité d'utiliser un module HC-08 permettant l'utilisation de BLE ("Bluetooth Low Energy"). BLE possède une vitesse de transmission similaire au Bluetooth classique mais consomme dix fois moins d'énergie. Mais avons discrédité cette solution car le BLE envoie des données plus par rafales et n'est pas le meilleur choix pur une communication continue. Vu que nous envoyons constamment des données du bracelet vers le téléphone nous sommes resté sur l'utilisation du Bluetooth classique.

## Alimentation

La carte Arduino doit être alimenté avec une tension entre 7 et 12 Volts de préférence. Un traitement interne baissera cette tension à 5V. L'utilisation d'une batterie 9V est donc une bonne solution dans un premier temps. Une autre solution comme une batterie rechargeable peut être envisagé dans le cas d'une commercialisation


# Bibliographie (à developper)

- https://www.technipages.com/does-android-support-multiple-bluetooth-connections
- https://store.arduino.cc/products/arduino-uno-rev3 (image Arduino UNO + infos)
- az-delivery.de (photos micro, module bluetooth et vibreur + infos)
- https://www.teachmemicro.com/hc-05-bluetooth-command-list/
- https://telefab.fr/documentation/lelectronique-au-telefab/mode-at-des-modules-bluetooth-hc05/
- https://www.lairdconnect.com/support/faqs/what-bluetooth-class
- https://fr.wikipedia.org/wiki/Bluetooth_à_basse_consommation