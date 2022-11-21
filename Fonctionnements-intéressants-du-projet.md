# // ⚠️ A modifier 

# fonctionnement de bout en bout

Notre projet de bracelet est divisé en plusieurs parties physiques qui interagissent ensemble à savoir les 2 bracelets et le téléphone qui doivent communiquer afin que les US 1 et 5 puissent fonctionner. En effet, ces 2 US principales ne sont pas basées sur un seul support physique car elles ont besoin d'écouter, analyser et agir. hors les microprocesseurs des bracelets sont d'une part incapable de faire toutes ces tâches (puissance, mémoire,...) et d'autre part il y a 2 bracelets. Il est donc nécessaire de centraliser l'analyse et les décisions et de les redistribuer. 

Le fonctionnement mis en place se fait par étapes.

1) Les bracelets captent indépendamment de l'autre les sons avoisinants et les transforment en sample. Ils les envoient en continu par Bluetooth au Gsm qui les récupère afin d'être utilisé par l'application.

2) L'application va traiter les samples venant des 2 bracelets en continu. Lors de la détection d'un sample venant d'un bracelet entrant dans les conditions d'activation d'une fonctionnalité, une instruction est envoyée au bracelet en question après validation afin de le faire vibrer. Cette validation consiste avec la situation, qui sera très fréquente, que les 2 bracelets activent des fonctionnalités similaires venant du même son. Une comparaison entre les samples doit donc être faites afin de déterminer à quel bracelet il est le plus pertinent d'envoyer l'instruction.

3) L'instruction revient au bracelet en question par Bluetooth et est transmise au microprocesseur. 

4) A la réception d'une instruction, l'écoute et l'envoi de sample se met en pause afin d'opérer l'instruction qui consistera à faire vibrer le bracelet selon un schéma prédéfini selon la fonctionnalité activée.

![schema Bluetooth drawio](https://user-images.githubusercontent.com/73338107/197661413-41c9bbb6-e541-4ddf-97ac-1c1e331df4fe.png)
