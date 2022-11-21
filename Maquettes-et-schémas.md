# Maquettes générales

![schéma_général](https://user-images.githubusercontent.com/94830560/201360486-115b729f-7e1a-4df7-8bd7-96ff0bb91443.png)

# Maquettes électroniques

<img width="1026" alt="Capture d’écran 2022-11-03 à 21 56 25" src="https://user-images.githubusercontent.com/94830560/201360550-586908f1-5152-4ec7-a30a-26a82425a1bc.png">

Le micro présent sur ce schéma n'est pas correct, nous utilisons un micro MAX9814. Le branchement est tout de même similaire.


# Maquettes de l'application

Nous avons pensé à plusieurs pages dans notre applications. Chacune est accessible en cliquant sur la tuile correspondante dans le menu en bas de l'écran.

1. Page d'accueil/d'appareillage des bracelets. Cliquer sur un bracelet demandera à l'utilisateur d'introduire un mot de passe pour permettre la connexion. La sécurité doit encore être discutée donc cet aspect sera peut-être modifié.

![écran_appareillage](https://user-images.githubusercontent.com/94830560/201357684-619a2226-bb89-47a6-8537-ff4a5b303207.png)

2. Page pour paramétrer la sensibilité du micro.

![écran_paramètre_micro](https://user-images.githubusercontent.com/94830560/201357688-13800fbb-e842-4191-8e28-4d4382707140.png)

3. Page de sélection du son à détecter. Nous nous focaliseront dans un premier temps sur un seul son à détecter. La liste de sons présente sera fixe dans un premier temps.

![écran_param_son](https://user-images.githubusercontent.com/94830560/201357702-9b02280a-69b2-434a-b98c-7d25bdccbeb1.png)

## Lorsque un bracelet n'est pas connecté

Lorsqu'un bracelet n'est pas connecté on ne peut pas avoir accès aux fonctionnalité du projet. OOn bloquera donc les autres pages avec un message approprié.

![erreur_connexion_bracelet](https://user-images.githubusercontent.com/94830560/201360330-b6f34946-b8b6-44c3-9a69-4df6c15dec67.png)
