## scripts traitements de données
### choix des technologies et amélioration
### script de création de DB
lors de l'installation de l'application, un script de création automatique de base de donnée SQLite va se lancer. Ce script contiendra les deux "CREATE TABLE", ainsi que un "INSERT INTO" pour la table d'amplitude vu que seul des updates sont dans l'application (une seule valeur est présente dans le tableau). Pour plus de précision sur ce que cela crée, voir l'onglet base de donnée
### script de traitement de signal
Le script de traitement de signal possède plusieurs rôle et se réfèrent principalement aux US 3.2 et US 5. Ce script possède des fonctions de calcul permettant de déterminer quels signaux sonores passant dans le bracelet susceptible de déclencher une requête de vibration du bracelet. Ces fonctions ont plusieurs rôles:

- Une fonction "Listener" et "promise" qui écoute en continu et récupère les données reçues par Bluetooth. Elle les stock dans un tableau et une fois le tableau rempli (taille prédéfinie) elle appelle les fonctions de traitements de signaux. Elle supprime après ca la moitié la plus ancienne du tableau et garde la récente l'intérêt étant de ne pas avoir un signal important à cheval sur 2 tableaux.
-  une fonction de traitement de signal "amplitude_sup" qui détermine si un son dépasse une certaine amplitude (amplitude implémentée en DB grâce à une option frontend). appelle la fonction qui envoie une requête particulière "requete_max" au bracelet si le tableau de valeur entré en paramètre possède au moins une valeur supérieur au plafond.
- une autre fonction de traitement de signal "reconnaissance_mot" qui appelle différentes fonction qui de bout en bout ira chercher les transformées de Fourier des mot enregistré en DB et les comparera avec les transformées de Fourier du tableau de donnée du micro. Si un mot prononcé se trouve dans les mots enregistrés en DB, alors il y aura un appel à la fonction "requète_mot" pour envoyer une requête particulière au bracelet.  Dans ce bout en bout, il y a une fonction "tranformee_fourier" qui renvoie un tableau d'objet avec les valeurs de la transformée de Fourier d'un signal prit en paramètre. Il y a également la fonction "comparaison_fourier" qui compare les transformées de Fourier de 2 signaux reçus en paramètre (un normal et un déja transformé) et qui déduit si ils sont identique ou non. C'est dans cette dernière que l'appel à "requete_mot" se fait.


### script microprocesseur
### connectivité bluetooth

## base de donnée
### choix de SQLite
### Les tables et utilité 