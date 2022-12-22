## scripts traitements de données
### choix des technologies et amélioration
Nous avons pour la partie backend dirigé nos choix vers du javascript suite à la décision d'utiliser React en temps que technologie frontend. Seulement après réflexion, nous nous rendons compte que javascript possède très peu de librairie de traitement de signal notamment dans les packages de transformée de Fourier ainsi que du traitement audio. Javascript n'étant pas prédestiné à ce genre d'utilisation, il aurait été plus judicieux de se diriger vers une technologie tel que du python pour notre application et un RasperyPy pour notre microprocesseur bracelet. Python ayant une puissance de calcul bien plus élevé et il existe beaucoup plus de package bien plus simple et optimisé d'utilisation que ce que nous tentons de mettre en place. Cependant suite aux aléas du déroulement de notre projet, nous ne changerons pas de technologie dan un soucis de timing, et d'envie de mener ce projet à bien.
### script de création de DB
lors de l'installation de l'application, un script de création automatique de base de donnée SQLite va se lancer. Ce script contiendra les deux "CREATE TABLE", ainsi que un "INSERT INTO" pour la table d'amplitude vu que seul des updates sont dans l'application (une seule valeur est présente dans le tableau). Pour plus de précision sur ce que cela crée, voir l'onglet base de donnée
### script de traitement de signal
Le script de traitement de signal possède plusieurs rôle et se réfèrent principalement aux US 3.2 et US 5. Ce script possède des fonctions de calcul permettant de déterminer quels signaux sonores passant dans le bracelet susceptible de déclencher une requête de vibration du bracelet. Ces fonctions ont plusieurs rôles:

- Une fonction "Listener" et "promise" qui écoute en continu et récupère les données reçues par Bluetooth. Elle les stock dans un tableau et une fois le tableau rempli (taille prédéfinie) elle appelle les fonctions de traitements de signaux. Elle supprime après ca la moitié la plus ancienne du tableau et garde la récente l'intérêt étant de ne pas avoir un signal important à cheval sur 2 tableaux.
-  une fonction de traitement de signal "amplitude_sup" qui détermine si un son dépasse une certaine amplitude (amplitude implémentée en DB grâce à une option frontend). appelle la fonction qui envoie une requête particulière "requete_max" au bracelet si le tableau de valeur entré en paramètre possède au moins une valeur supérieur au plafond.
- une autre fonction de traitement de signal "reconnaissance_mot" qui appelle différentes fonction qui de bout en bout ira chercher les transformées de Fourier des mot enregistré en DB et les comparera avec les transformées de Fourier du tableau de donnée du micro. Si un mot prononcé se trouve dans les mots enregistrés en DB, alors il y aura un appel à la fonction "requète_mot" pour envoyer une requête particulière au bracelet.  Dans ce bout en bout, il y a une fonction "tranformee_fourier" qui renvoie un tableau d'objet avec les valeurs de la transformée de Fourier d'un signal prit en paramètre. Il y a également la fonction "comparaison_fourier" qui compare les transformées de Fourier de 2 signaux reçus en paramètre (un normal et un déja transformé) et qui déduit si ils sont identique ou non. C'est dans cette dernière que l'appel à "requete_mot" se fait.



## base de donnée
### choix de SQLite
lors du choix de notre DB, n'ayant pas beaucoup de tables ni le besoin de centraliser nos informations sur un serveur distant, nous nous sommes directement dirigé vers SQLite qui permet l'utilisation de base de donnée sans devoir installer un système de gestion de base de donnée ni requérir à un administrateur de base de donnée. 

Après réflexion il nous a également été proposé de plutôt partir sur du NOSQL tel que MariaDB. Nous avons donc fait des recherches et tirés des conclusions quant à la technologie que nous devrions choisir.

#### avantages NoSQL intéressant dans le cadre de notre projet
- Capable de gérer un volume important de données structurées, semi-structurées et non structurées.
- Il offre des performances rapides et une évolutivité horizontale.
- Les bases de données NoSQL n’ont pas besoin d’un serveur dédié hautes performances.
- Simple à mettre en œuvre que d’utiliser un SGBDR (base de donnée relationnelle).
- Offre une conception de schéma flexible qui peut facilement être modifiée sans interruption de service.
- pour MariaDB, Il fournit un remplacement direct pour SQLite.
- capacité à gérer des types de données particulières et facilite leurs traitements

#### avantages SQLite intéressant dans le cadre de notre projet
- SQLite ne nécessite pas de serveur pour fonctionner. Il peut par conséquent se trouver sur la même machine.
- Fort documenté et simple à mettre en œuvre.
- Rapidité d'exécution des requêtes dû à la "proximité" avec le code.

#### en conclusion
Le NoSQL possède plus d'avantage quant à la capacité de gestion de donnée non structurées, son traitement de grands volumes et le fait qu'il ne soit pas relationnel (inutile pour nous). Seulement il demande de développer un serveur distant ors dans notre contexte de groupe et vu le temp qu'il nous reste nous n'avons pas la possibilité de réadapter notre projet pour ca.

NoSQL parait donc être un meilleur choix à therme pour notre projet, mais SQLite possède grâce aux avantages développé ci-dessus tout aussi adapté à notre projet. Sa rapidité d'exécution (besoin de cycler des fonctions toute les secondes), sa forte documentation et la possibilité de se passer de serveur en font un candidat tout à fait cohérent et rentre tout aussi bien dans le cadre de notre projet. Son plus gros défaut réside dans son faible choix de type de donnée qui nous oblige à faire de la "gymnastique" de traduction mais nous y avons déjà résolu ce problème. 


### Les tables et utilité 

Nous avons deux tables  différentes.

La première, "settings" contient deux colonnes: "name" et "valeur". Cette table contient simplement la valeur du seuil minimum de notification de bruit par les micros. Cette valeur est modifiée via le slider sur la page settings. Elle sert à ce que les bracelets ne réagissent pas au bruit tant que celui-ci n'est pas supérieur au seuil choisi par l'utilisateur.


La deuxième, "specialwords". Celle-ci comporte les champs "Id", description, isChecked, audio, vibration

- id(primary key autoincrémenté): permet de distinguer chacun des mots
- description(text): Une description du mot/bruit enregistré
- isChecked(boolean): Indique si le mot doit être reconnu par les bracelets ou pas -> Possibilité de désactiver la reconnaissance de certains mots enregistrés
- audio(blob): fichier audio enregistré
- vibration(int): Numéro de la séquence de vibration qui est reliée au mot ( pas implémenté)

Cette table sert donc à stocker les mots spécifiques que les bracelets doivent reconnaitre ainsi que ses "paramètres"