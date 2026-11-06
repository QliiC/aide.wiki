# Manuel de référence des blocs : Broches

Descriptions courtes et détaillées de tous les blocs de la catégorie **Broches** (*Pins*).

---

## broche numérique

![digital pin](images/digital_pin.png)

### Description

Renvoie la valeur de la broche numérique spécifiée sous la forme `vrai` (*true*) ou `faux` (*false*). Un signal HAUT (*HIGH*) correspond à `vrai` et un signal BAS (*LOW*) correspond à `faux`.

### Exemple

![digital pin example](images/digital_pin_example.png)

Si un signal HAUT est détecté sur la broche 0, un cœur apparaît sur l'affichage matriciel de DEL. Si le signal est BAS, un visage triste est affiché.

---

## broche analogique

![analog pin](images/analog_pin.png)

### Description

Renvoie la valeur analogique lue sur la broche spécifiée sous la forme d'un nombre entier compris entre 0 et 1023 (conversion A/D 10 bits).

### Exemple

![analog pin example](images/analog_pin_example.png)

La valeur lue sur la broche analogique 0 est affichée sous forme de graphique et également envoyée dans la bulle d'affichage du bloc **dire**.

---

## mettre la broche numérique [0] à [vrai]

![set digital pin](images/set_digital_pin.png)

### Description

Définit la broche numérique spécifiée à la valeur logique `vrai` (*true* / HAUT) ou `faux` (*false* / BAS).

### Exemple

![set digital pin example](images/set_digital_pin_example.png)

Allume et éteint une DEL externe branchée sur la broche numérique 0 à des intervalles d'une seconde dans une boucle infinie.

---

## mettre la broche analogique [0] à [1023]

![set analog pin](images/set_analog_pin.png)

### Description

Définit la valeur analogique (PWM / modulation d'impulsion en largeur) de la broche spécifiée à une valeur comprise entre 0 et 1023. Cela permet de varier la puissance fournie à un composant (comme la luminosité d'une DEL ou la vitesse d'un moteur).

### Exemple

![set analog pin example](images/set_analog_pin_example.png)

Fait varier progressivement l'intensité d'une DEL externe branchée sur la broche 0 en augmentant la valeur PWM de 0 à 1023 par pas de 10.

---

## nombre de broches analogiques

![analog pin count](images/analog_pin_count.png)

### Description

Renvoie le nombre total de broches d'entrée analogiques disponibles et prises en charge sur la carte microcontrôleur actuellement connectée.

### Exemple

![analog pin count example](images/analog_pin_count_example.png)

Affiche le nombre de broches analogiques disponibles sur l'appareil.

---

## nombre de broches numériques

![digital pin count](images/digital_pin_count.png)

### Description

Renvoie le nombre total de broches numériques disponibles et prises en charge sur la carte microcontrôleur actuellement connectée.

### Exemple

![digital pin count example](images/digital_pin_count_example.png)

Affiche le nombre de broches numériques disponibles sur l'appareil.