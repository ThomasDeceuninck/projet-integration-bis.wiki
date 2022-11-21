# Electronique

Nos 2 bracelets sont composé de 4 modules et d'un circuit d'alimentation. 

- 1 microprocesseur de type "Arduino Uno" qui servira de plaque tournante et cerveau de notre puce
- 1 module Bluetooth "HC-05" qui permettra d'échanger les samples de sons en continu avec l'application téléphone ainsi que recevoir les instructions qui seront transmises au microprocesseur.
- 1 module vibreur "C-01" qui sera également brancher en série avec une LED (conformément aux US) au niveau du fil de transmission d'information. Il s'activera lors de la réception d'instruction de l'application afin de "communiquer" avec l'utilisateur
- 1 module sound sensor "KY-037" servant à détecter les sons qui seront transmis au téléphone en samples transformés par le microprocesseur et envoyés par le module Bluetooth afin d'être traité

### Connexion du module Bluetooth avec le microprocesseur

![bluetooth_stKw11hoiw](https://user-images.githubusercontent.com/73338107/197655892-20832511-ee53-400a-a574-e0fef691ff41.jpg)

### connexion du module sound sensor avec le microprocesseur

![KY-037-article-image2-1024x695](https://user-images.githubusercontent.com/73338107/197655899-79da49b0-08d0-447b-8173-929b4d1a0931.png)

### connexion du module vibreur

Une LED sera branchée en série au niveau du fil bleu (cathode dirigée vers le microprocesseur)

![801S-arduino-wiring-diagram](https://user-images.githubusercontent.com/73338107/197658633-74976623-a108-4a48-a1b9-3b9ee5b7afee.jpg)

### Pont diviseur de tension

notre circuit doit être alimenté par une pile 9 volts hors notre circuit ne supporte qu'une différence de potentielle de 5 volts. Nous allons donc faire sur breadboard un pont diviseur de tension et le connecter à l'alimentation de notre microprocesseur.

- Ve = 9v
- R1 = 5 Ohms
- R2 = 4 Ohms
- Vs = 5v

![le-pont-diviseur-de-tension-0](https://user-images.githubusercontent.com/73338107/197657166-7eb4356d-b6d5-426a-b374-61282f30de46.jpg)

# DB

Notre application requiert l'enregistrement de samples de sons et de leurs noms dans un tableau servant à l'[US 5](https://github.com/DEVASHISH7777/projet-integration/issues/7) de reconnaissance de sons par les bracelets.

L'autre tableau sert à enregistrer une valeur unique INT qui servira dans l'[US 4](https://github.com/DEVASHISH7777/projet-integration/issues/6) afin de garder la valeur de décibel minimum de détection 

![schema relationnel drawio](https://user-images.githubusercontent.com/73338107/197655923-37d5dd55-5580-411c-8105-7300a31ad4dc.png)
