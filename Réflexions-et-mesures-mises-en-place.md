# Gestion des données au sein de notre projet

Notre projet est particulier car notre produit n'utilise aucune connexion à internet et ne stocke aucune information dans une base de donnée distante. Les seules données stockées sont faites en local sur le téléphone mobile de l'utilisateur. De plus ces données sont peu nombreuses et parfois très éphémères.

## Données enregistrées par le micro du bracelet

Les données enregistrées par le micro placé sur notre bracelet sont directement envoyé au téléphone mobile de l'utilisateur. Elle ne sont pas stockées dans une base de données mais dans un tableau d'éléments qui sera traité puis supprimé très rapidement au fur et à mesure. De plus vu que les données sont stockées dans un tableau d'éléments elles ne sont plus stockées lorsque l'application est fermée.

## Valeur seuil

La valeur seuil utilisé pour détecter une amplitude d'un bruit à signaler est stockée dans une base de donnée présente sur le téléphone. Cette donnée est obligatoire au bon fonctionnement de notre produit car elle est utilisé pour une des deux fonctionnalités principales de notre produit.

## Sons à détecter

Les sons que notre bracelet doit détecter se trouvent également dans notre base de données sur le téléphone. Et tou comme la valeur seuil ce sont des données essentielles au fonctionnement d'une de nos deux fonctionnalités principales.


# Gestion de données au sein de notre site web

Bien que notre produit en lui-même n'est pas forcément affecté par le GDPR, le site web que nous utiliseront pour promouvoir et vendre notre service le sera déjà un peu plus. Nous devrons en outre stocker : 
- les utilisateurs utilisant ce service
- une adresse pour leur faire parvenir le bracelet
- leur contact (mail, numéro de téléphone) pour leur faire parvenir des informations concernant leur payements, les améliorations du produit (mise à jour de l'application, nouvelles versions du bracelet, etc.).
- l'état de leurs payement

Ces données nous semblent rentrer dans le cas des données nécessaires au bon fonctionnement de notre entreprise. Nous avons besoin des ces informations pour fournir notre produit aux utilisateurs et les assister et prévenir des diverses informations importantes.

Ces informations peuvent aussi être utilisées à d'autres fins dans le cas où l'utilisateur les autorisent. Comme par exemple l'envoi de mails promotionnels concernant d'autre de nos offres. L'utilisateur doit indiquer son accord explicite sur son profil utilisateur ou lors de la confirmation de son achat. 

Nous avons également envisagé la possibilité de stocker des informations telles que l'âge, la langue utilisée par l'utilisateur et d'autres informations pertinentes pouvant êtres utilisées pour améliorer notre produit et nos services. N'étant pas des juristes il nous faut cependant nous entourer vu que ces données peuvent êtres sensibles.