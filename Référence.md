# Manuel de référence des blocs

Courtes descriptions de tous les blocs de la palette MicroBlocks.

Dans toutes les sections « Plus de détails et exemples » ci-dessous, tous les blocs d'exemples de code peuvent être glissés/déposés sur la zone de script de l'IDE MicroBlocks pour une copie et une exécution immédiates.

---

## SORTIE

![output](images/output.png)

* **mettre la DEL de l'utilisateur à [vrai]** : Allume ou éteint la DEL de l'utilisateur. Sur le micro:bit (et les cartes qui simulent un affichage micro:bit), la DEL de l'utilisateur se trouve au centre de la première ligne de l'affichage.
* **dire [bonjour]** : Affiche une bulle avec la ou les valeurs fournies.
* **tracer le graphique [10]** : Trace la ou les valeurs données dans le panneau d'affichage du graphique de données.
* **effacer le graphique** : Efface les valeurs du graphique.

---

## ENTREE

![input](images/input.png)

* **bouton A** : Renvoie l'état du bouton A. `vrai` = appuyé, `faux` = non appuyé.
* **bouton B** : Renvoie l'état du bouton B. `vrai` = appuyé, `faux` = non appuyé.
* **minuterie** : Renvoie les millisecondes écoulées depuis la dernière réinitialisation de la minuterie.
* **réinitialiser la minuterie** : Réinitialise la minuterie à zéro. (Les blocs millisecondes et microsecondes ne sont pas affectés).
* **temps en secondes** : Renvoie les secondes écoulées depuis la mise sous tension de la carte ou la réinitialisation matérielle.
* **temps en millisecondes** : Renvoie les millisecondes écoulées depuis la mise sous tension de la carte ou la réinitialisation matérielle.
* **temps en microsecondes** : Renvoie les microsecondes écoulées depuis la mise sous tension de la carte ou la réinitialisation matérielle.
* **type de matériel** : Renvoie le type de cet appareil (par exemple : micro:bit, ESP32 ou Clue).
* **est connecté** : Renvoie si le microcontrôleur est connecté à l'IDE.
* **version du microprogramme** : Renvoie la version du microprogramme (*firmware*) présent sur le microcontrôleur.
* **BLEid** : Renvoie l'identifiant BLE (Bluetooth Low Energy) à 3 lettres du microcontrôleur.
* **millisecondes depuis [0]** : Renvoie les millisecondes écoulées depuis le temps de référence donné.
* **microsecondes depuis [0]** : Renvoie les microsecondes écoulées depuis le temps de référence donné.

---

## BROCHES

![pins](images/pins.png)

* **broche numérique [0]** : Renvoie la valeur (`vrai` ou `faux`) de la broche numérique spécifiée.
* **broche analogique [0]** : Renvoie la valeur (0 - 1023) de la broche analogique spécifiée.
* **mettre la broche numérique [0] à [vrai]** : Définit la valeur (`vrai` ou `faux`) de la broche numérique spécifiée.
* **mettre la broche analogique [0] à [1023]** : Définit la valeur (0 - 1023) de la broche analogique spécifiée.
* **nombre de broches analogiques** : Renvoie le nombre total de broches analogiques prises en charge par cet appareil.
* **nombre de broches numériques** : Renvoie le nombre total de broches numériques prises en charge par cet appareil.

---

## COMMUNICATEUR

La catégorie Communicateur (Comm) contient des blocs qui communiquent avec des périphériques matériels via un bus I2C (Inter-Integrated Circuit, prononcé « I-carré-C »), un bus SPI (Serial Peripheral Interface) ou le port série UART. Ces blocs avancés sont généralement utilisés par des personnes ayant de l'expérience en matériel pour créer des bibliothèques destinées à des périphériques tels que des capteurs ou le kit robotique Hummingbird:bit.

Pour utiliser ces blocs, vous devrez étudier la fiche technique (*datasheet*) du composant matériel concerné. De nombreux périphériques I2C et SPI doivent être configurés ou activés avant utilisation. Il est souvent utile de trouver et d'étudier le code source d'une bibliothèque existante pour l'appareil.

La catégorie Communicateur n'est visible que lorsque l'option **afficher les blocs avancés** a été sélectionnée.

![comm](images/comm.png)

### Avancé

* **lecture I2C du registre [0] sur l'appareil [0]** : Renvoie la valeur du registre donné (0-255) du périphérique I2C indiqué (0-127).
* **écriture I2C de la valeur [0] au registre [0] sur l'appareil [0]** : Écrit un octet de 8 bits (0-255) sur le périphérique et le registre I2C spécifiés.
* **recevoir [1] octets en I2C de l'appareil [0]** : Reçoit plusieurs octets en provenance du périphérique I2C indiqué.
* **envoyer les octets [données] en I2C à l'appareil [0]** : Envoie plusieurs octets au périphérique I2C spécifié.
* **envoyer l'octet SPI [0]** : Envoie un octet au périphérique SPI.
* **lire l'octet SPI tout en envoyant [0]** : Lit un octet à partir du périphérique SPI tout en envoyant un octet zéro, puis renvoie l'octet reçu.
* **ouvrir le port série au débit [115200]** : Ouvre le port série au débit en bauds spécifié.
* **fermer le port série** : Ferme le port série.
* **recevoir des octets du port série** : Reçoit plusieurs octets depuis le port série.
* **envoyer les octets [données] sur le port série** : Envoie plusieurs octets sur le port série.
* **envoyer des octets du port série à partir de l'index [1]** : Envoie plusieurs octets sur le port série à partir d'un octet sélectionné.
* **envoyer un octet [0] sur softSerial broche TX [0]** : Envoie un octet vers le port logiciel softSerial.
* **recevoir des octets Duelink** : Reçoit plusieurs octets depuis le périphérique Duelink (un tableau d'octets).
* **envoyer des octets Duelink à partir de l'index [1]** : Envoie plusieurs octets au périphérique Duelink à partir de l'octet sélectionné.

---

## CONTRÔLE

![control](images/control.png)

* **quand le programme démarre** : Les blocs situés sous ce chapeau s'exécutent au démarrage de la carte ou lorsque l'icône verte DÉMARRER est cliquée.
* **quand le bouton [A] est pressé** : Les blocs situés sous ce chapeau s'exécutent lorsque les boutons A, B ou A+B sont pressés.
* **répéter indéfiniment** : Les blocs contenus dans ce bloc en C s'exécutent indéfiniment en boucle.
* **répéter [10] fois** : Les blocs contenus dans ce bloc en C s'exécutent le nombre de fois spécifié.
* **attendre [1000] ms** : Attend le nombre de millisecondes spécifié avant de continuer.
* **si <condition> alors** : Les blocs contenus dans ce bloc en C ne s'exécutent que si la condition donnée est vraie.
* **quand <condition>** : Les blocs situés sous ce chapeau s'exécutent lorsque la condition donnée devient vraie.
* **attendre jusqu'à <condition>** : Attend que la condition spécifiée devienne vraie avant de passer à l'exécution du bloc suivant.
* **retourner [valeur]** : Arrête l'exécution du script et renvoie la valeur spécifiée comme résultat.
* **quand je reçois le message [message]** : Les blocs situés sous ce chapeau s'exécutent lorsqu'un message du nom donné est diffusé.
* **envoyer le message [message] à tous** : Diffuse le message spécifié.
* **remarque [note]** : Ce bloc ne fait rien. Il est utilisé pour ajouter des notes et de la documentation aux scripts.
* **de [1] à [10]** : Utilisé comme contrôle de plage de paramètres dans la boucle POUR.
* **pour [i] dans la plage de [1] à [10]** : Les blocs contenus dans ce bloc en C s'exécutent le nombre de fois spécifié. La variable donnée est définie sur le numéro de l'itération avant chaque passage.
* **répéter jusqu'à <condition>** : Les blocs contenus dans ce bloc en C s'exécutent jusqu'à ce que la condition donnée devienne vraie.
* **arrêter ce script** : Arrête l'exécution du script dans lequel il apparaît.
* **arrêter les autres scripts** : Arrête tous les autres scripts en cours d'exécution à ce moment-là, mais le script contenant ce bloc continue de s'exécuter.

### Avancé

* **attendre [100] µs** : Attend le nombre de microsecondes spécifié avant de continuer.
* **dernier message reçu** : Rapport le dernier message reçu à la suite d'un bloc de diffusion.
* **valeur de l'argument [nom]** : Rapport les valeurs de l'argument de fonction sélectionné.
* **appeler la fonction [nom]** : Appelle le bloc personnalisé nommé (nom de fonction), optionnellement avec une liste de paramètres.
* **résultat de l'appel [nom]** : Rapport le résultat de l'appel du bloc personnalisé nommé (optionnellement avec une liste de paramètres).

---

## OPÉRATEURS

![operators](images/operators.png)

* **[ ] + [ ]** : Addition.
* **[ ] - [ ]** : Soustraction.
* **[ ] * [ ]** : Multiplication.
* **[ ] / [ ]** : Division.
* **reste de [ ] / [ ]** : Renvoie le reste de la division du premier nombre par le second (modulo).
* **valeur absolue de [ ]** : Renvoie la valeur absolue du nombre donné (toujours >= 0).
* **minimum de [ ] et [ ]** : Renvoie la plus petite des deux valeurs.
* **maximum de [ ] et [ ]** : Renvoie la plus grande des deux valeurs.
* **nombre aléatoire entre [1] et [10]** : Renvoie un nombre choisi au hasard entre la première et la seconde valeur.
* **somme [ ] [ ]** : Renvoie la somme des valeurs passées en argument.
* **[ ] < [ ]** : Renvoie vrai si la première valeur est inférieure à la seconde.
* **[ ] <= [ ]** : Renvoie vrai si la première valeur est inférieure ou égale à la seconde.
* **[ ] = [ ]** : Renvoie vrai si les deux valeurs sont égales.
* **[ ] != [ ]** : Renvoie vrai si les deux valeurs ne sont pas égales.
* **[ ] >= [ ]** : Renvoie vrai si la première valeur est supérieure ou égale à la seconde.
* **[ ] > [ ]** : Renvoie vrai si la première valeur est supérieure à la seconde.
* **constante booléenne [vrai]** : Renvoie `vrai` ou `faux` selon la position du sélecteur.
* **non <condition>** : Renvoie l'inverse logique du booléen donné (par ex. « non vrai » renvoie `faux`).
* <condition> **et** <condition> : Renvoie vrai uniquement si les deux valeurs sont vraies.
* <condition> **ou** <condition> : Renvoie vrai si au moins l'une des deux valeurs est vraie.
* **convertir [valeur] en texte** : Renvoie l'expression d'entrée convertie en chaîne de caractères (String).
* **[valeur] est de type [nombre]** : Renvoie vrai si la première entrée est une valeur du type de données spécifié.
* **convertir [valeur] au type [nombre]** : Renvoie l'expression d'entrée de gauche convertie selon le type de données sélectionné dans le menu de droite.

### Avancé

* **si <condition> alors [valeur1] sinon [valeur2]** : Évalue la condition en première position et renvoie la 2ème expression si VRAI, ou la 3ème expression si FAUX.
* **échelonner [valeur] de [min1]..[max1] vers [min2]..[max2]** : Prend une valeur exprimée dans la plage d'origine et la rééchelonne vers la plage de destination.
* **racine carrée de [ ]** : Renvoie la racine carrée du nombre.
* **atan2 x [ ] y [ ]** : Calcule l'angle à partir des côtés adjacents et opposés d'un triangle rectangle, et renvoie des degrés multipliés par 100 (x est l'adjacent, y est l'opposé).
* **valeur hexadécimale [ ]** : Renvoie la valeur numérique de la chaîne hexadécimale fournie.
* **valeur binaire [ ]** : Renvoie la valeur numérique de la chaîne binaire fournie (max. 30 bits).
* **[ ] ET bit à bit [ ]** : Renvoie le ET logique bit à bit de deux nombres.
* **[ ] OU bit à bit [ ]** : Renvoie le OU logique bit à bit de deux nombres.
* **[ ] XOR bit à bit [ ]** : Renvoie le OU exclusif (XOR) bit à bit de deux nombres.
* **NON bit à bit [ ]** : Renvoie le NON logique bit à bit (inverse) du nombre donné.
* **décalage à gauche [ ] de [ ] bits** : Renvoie le décalage vers la gauche du nombre donné du nombre de bits spécifié.
* **décalage à droite [ ] de [ ] bits** : Renvoie le décalage vers la droite (arithmétique) du nombre donné du nombre de bits spécifié.

---

## VARIABLES

![variables](images/variables.png)

* **[Créer une variable]** : Crée une variable globale utilisable dans tous les scripts.
* **[Supprimer une variable]** : Supprime une variable globale.
* **mettre [variable] à [valeur]** : Attribue la valeur spécifiée à une variable.
* **ajouter [1] à [variable]** : Modifie la valeur d'une variable de la quantité spécifiée.

### Avancé

* **variable locale [nom] = [valeur]** : Crée une variable locale au script englobant et l'initialise à la valeur donnée.

---

## DONNÉES

![data](images/data.png)

* **élément [1] de [liste]** : Renvoie le N-ième élément d'une liste, chaîne ou tableau d'octets.
* **taille de [liste]** : Renvoie le nombre d'éléments dans une liste, chaîne ou tableau d'octets.
* **joindre [élément1] [élément2]** : Combine (concatène) des chaînes, listes ou tableaux d'octets et renvoie le résultat.
* **liste [élément1] [élément2]** : Renvoie une courte liste contenant les éléments spécifiés.
* **ajouter [valeur] à [liste]** : Ajoute un élément à la fin d'une liste.
* **remplacer l'élément [1] de [liste] par [valeur]** : Remplace le N-ième élément d'une liste par la valeur spécifiée. Peut également remplacer tous les éléments par une valeur.
* **supprimer l'élément [1] de [liste]** : Supprime le N-ième élément d'une liste. La liste résultante est réduite en taille. Peut également supprimer tous les éléments.
* **position de [élément] dans [liste]** : Renvoie l'emplacement d'une sous-chaîne dans une chaîne ou d'un élément dans une liste. Renvoie -1 s'il n'est pas trouvé.
* **copier de [1] à [5] de [liste]** : Renvoie une copie d'une liste, d'une chaîne ou d'un tableau d'octets contenant les éléments de la plage d'index spécifiée.
* **séparer [texte] par [séparateur]** : Renvoie une liste en découpant la chaîne spécifiée par le séparateur.

### Avancé

* **joindre la liste [liste] avec le séparateur [ ]** : Combine les éléments d'une liste en une chaîne de caractères, optionnellement séparés par un délimiteur.
* **code Unicode du caractère [1] de [texte]** : Renvoie la valeur numérique Unicode du N-ième caractère de la chaîne donnée.
* **caractère Unicode [65]** : Renvoie le caractère Unicode correspondant au nombre spécifié.
* **nouvelle liste de taille [10]** : Renvoie une nouvelle liste de la taille spécifiée avec tous les éléments initialisés à zéro.
* **nouveau tableau d'octets de taille [10]** : Renvoie un nouveau tableau d'octets de la taille spécifiée avec tous les octets initialisés à zéro.
* **tableau d'octets de [texte]** : Renvoie un tableau d'octets correspondant à la chaîne de texte fournie.
* **mémoire disponible** : Renvoie une chaîne indiquant le nombre de mots de 32 bits de mémoire dynamique disponibles.

---

## MES BLOCS

![my_blocks](images/my_blocks.png)

* **[Créer un bloc de commande]** : Crée un bloc de commande personnalisé par l'utilisateur (fonction).
* **[Créer un bloc rapporteur]** : Crée un bloc rapporteur de valeur personnalisé par l'utilisateur (fonction).

---

*Les catégories de blocs utilisent des codes couleur pour faciliter leur identification. Les blocs des sections marquées « Avancé » ne sont visibles que lorsque l'option « afficher les blocs avancés » est activée.*