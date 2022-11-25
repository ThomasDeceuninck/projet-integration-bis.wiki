## scripts traitements de données
### choix des technologies et amélioration
### script de création de DB
lors de l'installation de l'application, un script de création automatique de base de donnée SQLite va se lancer. Ce script contiendra les deux "CREATE TABLE", ainsi que un "INSERT INTO" pour la table d'amplitude vu que seul des updates sont dans l'application (une seule valeur est présente dans le tableau). Pour plus de précision sur ce que cela crée, voir l'onglet base de donnée
### script de traitement de signal
Le script de traitement de signal possède plusieurs rôle et se réfèrent principalement aux US 3.2 et US 5. Ce script possède des fonctions de calcul permettant de déterminer quels signaux sonores passant dans le bracelet susceptible de déclencher une requête de vibration du bracelet. Ces fonctions ont plusieurs rôles:

- Une fonction "Listener" et "promise" qui écoute en continu et récupère les données reçues par Bluetooth. Elle les stock dans un tableau et une fois le tableau rempli (taille prédéfinie) elle appelle les fonctions de traitements de signaux. Elle supprime après ca la moitié la plus ancienne du tableau et garde la récente l'intérêt étant de ne pas avoir un signal important à cheval sur 2 tableaux.
-  une fonction de traitement de signal "amplitude_sup" qui détermine si un son dépasse une certaine amplitude (amplitude implémentée en DB grâce à une option frontend). renvoie true si le tableau de valeur entré en paramètre possède au moins une valeur supérieur au plafond, false sinon.


### script microprocesseur
### connectivité bluetooth

## base de donnée
### choix de SQLite
### Les tables et utilité 