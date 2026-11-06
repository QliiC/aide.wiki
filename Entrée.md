# Manuel de référence des blocs : Entrée

Short descriptions and details for all blocks in the **Input** category.

---

### bouton A

![button_a](images/button_a.png)

#### Description
Renvoie l'état du bouton A sur le micro-appareil sous la forme `vrai` (*true*) ou `faux` (*false*).

#### Exemple
L'état du bouton A est vérifié dans un bloc SI, et un message texte est affiché. Si le bouton A est pressé, "A pressé" est affiché, sinon "A non pressé".

![button_a_example](images/button_a_example.png)

---

### bouton B

![button_b](images/button_b.png)

#### Description
Renvoie l'état du bouton B sur le micro-appareil sous la forme `vrai` (*true*) ou `faux` (*false*).

#### Exemple
Consultez l'exemple du bouton A ci-dessus.

---

### minuterie

![timer](images/timer.png)

#### Description
Renvoie les millisecondes écoulées depuis que le micro-appareil a été connecté au port USB (en commençant à 0 ms). La minuterie s'incrémente indépendamment de l'état de démarrage ou d'arrêt du programme. Pour obtenir un point de départ à zéro, utilisez le bloc **réinitialiser la minuterie**.

#### Exemple
La minuterie du programme est réinitialisée. Ensuite, le programme affiche la valeur de la minuterie après un certain temps d'attente.

![timer_example](images/timer_example.png)

---

### réinitialiser la minuterie

![reset_timer](images/reset_timer.png)

#### Description
Réinitialise la minuterie à zéro.

#### Exemple
Consultez l'exemple de la minuterie ci-dessus.

---

### temps en secondes

![time_seconds](images/time_seconds.png)

#### Description
Renvoie le nombre de secondes écoulées depuis la mise sous tension ou la réinitialisation de l'appareil. Les secondes s'incrémentent indépendamment de l'état du programme. Pour mesurer une durée, enregistrez la valeur initiale et soustrayez-la de la valeur finale.

La horloge repasse à zéro lorsqu'elle atteint 1073741823 (2^30), soit environ 298261 heures, 37 minutes et 3 secondes.

#### Exemple
Le programme calcule la durée de 1 000 000 d'additions à l'aide des blocs de minuterie, secondes, millisecondes et microsecondes.

![time_seconds_example](images/time_seconds_example.png)

---

### temps en millisecondes

![time_milliseconds](images/time_milliseconds.png)

#### Description
Renvoie le nombre de millisecondes écoulées depuis la mise sous tension ou la réinitialisation de l'appareil. Les millisecondes s'incrémentent indépendamment de l'état du programme. Pour obtenir une durée, sauvegardez la valeur de départ et soustrayez-la de la valeur finale.

L'horloge repasse à zéro lorsqu'elle atteint 1073741823 (2^30), soit environ 17896 minutes et 18,2 secondes.

#### Exemple
Le programme calcule la durée de 1 000 000 d'additions à l'aide des blocs de temps.

![time_milliseconds_example](images/time_milliseconds_example.png)

---

### temps en microsecondes

![time_microseconds](images/time_microseconds.png)

#### Description
Renvoie le nombre de microsecondes écoulées depuis la mise sous tension ou la réinitialisation de l'appareil. Les microsecondes s'incrémentent indépendamment de l'état du programme. Pour obtenir une durée, sauvegardez la valeur de départ et soustrayez-la de la valeur finale.

L'horloge repasse à zéro lorsqu'elle atteint 1073741823 (2^30), soit environ 17 minutes et 53 secondes.

#### Exemple
Le programme calcule la durée de 1 000 000 d'additions à l'aide des blocs de temps.

![time_microseconds_example](images/time_microseconds_example.png)

---

### type de matériel

![board_type](images/board_type.png)

#### Description
Renvoie le type de micro-appareil connecté au port USB.

#### Types de cartes pris en charge
Cartes prises en charge selon les versions courantes (par exemple : micro:bit, ESP32, Adafruit CLUE, etc.).

#### Exemple
Le programme affiche le type de micro-appareil sur lequel il s'exécute.

![board_type_example](images/board_type_example.png)

---

### est connecté

![is_connected](images/is_connected.png)

#### Description
Renvoie `vrai` (*VRAI*) ou `faux` (*FAUX*) selon que le microcontrôleur est connecté à l'IDE ou non.

#### Exemple
Affiche l'état de connexion de la carte.

![is_connected_example](images/is_connected_example.png)

---

### version du microprogramme

![firmware_version](images/firmware_version.png)

#### Description
Renvoie le numéro de version du microprogramme (*firmware*) actuellement installé sur le microcontrôleur.

---

### BLEid

![ble_id](images/ble_id.png)

#### Description
Pour les microcontrôleurs qui prennent en charge le Bluetooth Low Energy (BLE), renvoie le code à 3 lettres utilisé comme identifiant BLE (*BLE-id*). Ce code permet de différencier les différents microcontrôleurs compatibles BLE utilisés dans vos projets et est attribué automatiquement par MicroBlocks. Il apparaît lors de la recherche de port de connexion sur l'ordinateur et sert de nom BLE pour l'appareil.

---

### millisecondes depuis

![milliseconds_since](images/milliseconds_since.png)

#### Description
Renvoie les millisecondes écoulées depuis un temps de départ donné (exprimé en millisecondes). Le paramètre optionnel de temps de fin permet de calculer la différence de temps entre deux instants.

#### Exemple
Calcule l'écart de temps en millisecondes entre deux moments.

![milliseconds_since_example](images/milliseconds_since_example.png)

---

### microsecondes depuis

![microseconds_since](images/microseconds_since.png)

#### Description
Renvoie les microsecondes écoulées depuis un temps de départ donné (exprimé en microsecondes). Le paramètre optionnel de temps de fin permet de calculer la différence de temps entre deux instants.

*Note : La différence de temps affichée est légèrement supérieure à la valeur réelle de 1000 microsecondes en raison du temps de traitement nécessaire à l'exécution du bloc d'affichage.*

#### Exemple
Calcule l'écart de temps en microsecondes entre deux moments.

![microseconds_since_example](images/microseconds_since_example.png)