---
title: Référence des blocs
description: Brèves descriptions de tous les blocs de la palette
published: true
date: 2026-11-29T19:54:17.074Z
tags: 
editor: markdown
dateCreated: 2020-12-16T19:14:28.498Z
---
![](/reference_manual/menus/menu_main_nosel_70p.png)

> Dans toutes les sections **Plus de détails et exemples** ci-dessous, tous les blocs d'exemples de code peuvent être **glissés/déposés** dans la zone de scripts de l'IDE MicroBlocks pour une copie et une exécution immédiates.
{.is-info}

## SORTIE (OUTPUT)

| | [Plus de détails et exemples](/fr/reference_manual/output/) |
| --- | --- |
| [![](/reference_manual/output/setuserled_50p.png)](/fr/reference_manual/output#set-user-led) | Allume ou éteint la LED utilisateur. Sur le micro:bit (et les cartes<br>simulant un affichage micro:bit), la LED utilisateur se trouve au centre<br>de la première ligne de l'affichage. |
| [![](/reference_manual/output/say_50p.png)](/fr/reference_manual/output#say) | Affiche une bulle avec la ou les valeur(s) donnée(s). |
| [![](/reference_manual/output/graph_50p.png)](/fr/reference_manual/output#graph) | Représente graphiquement la ou les valeur(s) donnée(s) dans le panneau d'affichage des données. |
| [![](/reference_manual/output/cleargraph_50p.png)](/fr/reference_manual/output#cleargraph) | Efface la ou les valeur(s) du graphique. |

## ENTRÉE (INPUT)

| | [Plus de détails et exemples](/fr/reference_manual/input/) |
| --- | --- |
| [![](/reference_manual/input/buttona_50p.png)](/fr/reference_manual/input#button-a) | Renvoie l'état du bouton A.<br>true = pressé, false = non pressé. |
| [![](/reference_manual/input/buttonb_50p.png)](/fr/reference_manual/input#button-b) | Renvoie l'état du bouton B.<br>true = pressé, false = non pressé. |
| [![](/reference_manual/input/timer_50p.png)](/fr/reference_manual/input#timer) | Renvoie le nombre de millisecondes depuis la dernière réinitialisation du minuteur. |
| [![](/reference_manual/input/resettimer_50p.png)](/fr/reference_manual/input#reset-timer) | Réinitialise le minuteur à zéro.<br>(les blocs millisecondes et microsecondes ne sont pas affectés) |
| [![](/reference_manual/input/seconds_50p.png)](/fr/reference_manual/input#seconds) | Renvoie le nombre de secondes depuis que la carte a été<br>mise sous tension ou réinitialisée matériellement. |
| [![](/reference_manual/input/millis_50p.png)](/fr/reference_manual/input#milliseconds) | Renvoie le nombre de millisecondes depuis que la carte a été<br>mise sous tension ou réinitialisée matériellement. |
| [![](/reference_manual/input/micros_50p.png)](/fr/reference_manual/input#microseconds) | Renvoie le nombre de microsecondes depuis que la carte a été<br>mise sous tension ou réinitialisée matériellement. |
| [![](/reference_manual/input/boardtype_50p.png)](/fr/reference_manual/input#board-type) | Renvoie le type de cet appareil.<br>ex. : micro:bit, ESP32, ou Clue. |
| [![](/reference_manual/input/connected2ide_50p.png)](/fr/reference_manual/input#connected-to-ide) | Indique si le microcontrôleur est connecté à l'IDE. |
| [![](/reference_manual/input/version_50p.png)](/fr/reference_manual/input#version) | Renvoie la version du micrologiciel (firmware) sur le microcontrôleur. |
| [![](/reference_manual/input/bleid_50p.png)](/fr/reference_manual/input#ble-id) | Renvoie le BLEid à 3 lettres du microcontrôleur. |
| [![](/reference_manual/input/millissince_50p.png)](/fr/reference_manual/input#milliseconds-since) | Renvoie le nombre de millisecondes depuis le temps de référence donné. |
| [![](/reference_manual/input/microssince_50p.png)](/fr/reference_manual/input#microseconds-since) | Renvoie le nombre de microsecondes depuis le temps de référence donné. |

## BROCHES (PINS)

| | [Plus de détails et exemples](/fr/reference_manual/pins/) |
| --- | --- |
| [![](/reference_manual/pins/readdig_50p.png)](/fr/reference_manual/pins#read-digital) | Renvoie la valeur (true ou false) de la broche numérique donnée. |
| [![](/reference_manual/pins/readana_50p.png)](/fr/reference_manual/pins#read-analog) | Renvoie la valeur (0 - 1023) de la broche analogique donnée. |
| [![](/reference_manual/pins/setdig_50p.png)](/fr/reference_manual/pins#set-digital) | Définit la valeur (true ou false) de la broche numérique donnée. |
| [![](/reference_manual/pins/setpin_50p.png)](/fr/reference_manual/pins#set-pin) | Définit la valeur (0 - 1023) de la broche analogique donnée. |
| [![](/reference_manual/pins/analogpins_50p.png)](/fr/reference_manual/pins#analog-pins) | Renvoie le nombre total de broches analogiques supportées par cet appareil. |
| [![](/reference_manual/pins/digitalpins_50p.png)](/fr/reference_manual/pins#digital-pins) | Renvoie le nombre total de broches numériques supportées par cet appareil. |

## COMMUNICATION (COMM)

La catégorie Comm contient des blocs qui communiquent avec des périphériques matériels via un bus Inter-Integrated Circuit (I2C), Serial Peripheral Interface (SPI), ou le port série UART. Ces blocs avancés sont généralement utilisés par des personnes ayant une expérience matérielle pour créer des bibliothèques pour des appareils tels que des capteurs ou le kit de robotique Hummingbird:bit.

Pour utiliser ces blocs, vous devrez étudier la fiche technique (data sheet) du périphérique matériel concerné. De nombreux périphériques I2C et SPI doivent être configurés ou activés avant utilisation. Il est souvent utile de trouver et d'étudier le code source d'une bibliothèque existante pour l'appareil.

> La catégorie **Comm** n'est visible que lorsque "**afficher les blocs avancés**" a été sélectionné.
{.is-info}

| **Avancé** | [Plus de détails et exemples](/fr/reference_manual/comm/) |
| --- | --- |
| [![](/reference_manual/comm/i2cgetreg_50p.png)](/fr/reference_manual/comm#i2c-get-device) | Renvoie la valeur du registre donné (0-255)<br>du périphérique I2C donné (0-127). |
| [![](/reference_manual/comm/i2csetreg_50p.png)](/fr/reference_manual/comm#i2c-set-device) | Écrit un octet (0-255) dans le<br>périphérique I2C et le registre donnés. |
| [![](/reference_manual/comm/i2cread_50p.png)](/fr/reference_manual/comm#i2c-read-list) | Reçoit plusieurs octets du périphérique I2C donné. |
| [![](/reference_manual/comm/i2cwrite_50p.png)](/fr/reference_manual/comm#i2c-write-list) | Envoie plusieurs octets au périphérique I2C donné. |
| [![](/reference_manual/comm/spisend_50p.png)](/fr/reference_manual/comm#spi-send) | Envoie un octet au périphérique SPI. |
| [![](/reference_manual/comm/spirecv_50p.png)](/fr/reference_manual/comm#spi-receive) | Lit un octet du périphérique SPI tout en envoyant<br>un octet nul et renvoie l'octet reçu. |
| [![](/reference_manual/comm/serialopen_50p.png)](/fr/reference_manual/comm#serial-open) | Ouvre le port série au débit en bauds spécifié. |
| [![](/reference_manual/comm/serialclose_50p.png)](/fr/reference_manual/comm#serial-close) | Ferme le port série. |
| [![](/reference_manual/comm/serialread_50p.png)](/fr/reference_manual/comm#serial-read) | Reçoit plusieurs octets du port série. |
| [![](/reference_manual/comm/serialwrite_50p.png)](/fr/reference_manual/comm#serial-write) | Envoie plusieurs octets au port série. |
| [![](/reference_manual/comm/serialwritereporter_50p.png)](/fr/reference_manual/comm#serial-write-starting-at) | Envoie plusieurs octets au port série en commençant à un octet sélectionné. |
| [![](/reference_manual/comm/softserialwrite_50p.png)](/fr/reference_manual/comm#soft-serial-write) | Envoie un octet au port softSerial. |
| [![](/reference_manual/comm/duelinkreceive_50p.png)](/fr/reference_manual/comm#duelink-receive) | Reçoit plusieurs octets de l'appareil Duelink (un tableau d'octets). |
| [![](/reference_manual/comm/duelinksend_50p.png)](/fr/reference_manual/comm#duelink-send) | Envoie plusieurs octets à l'appareil Duelink en commençant à un octet sélectionné. |

## CONTRÔLE (CONTROL)

| | [Plus de détails et exemples](/fr/reference_manual/control/) |
| --- | --- |
| [![](/reference_manual/control/whenstarted_50p.png)](/fr/reference_manual/control#when-started) | Les blocs sous ce bloc chapeau s'exécutent quand la carte est mise sous tension<br>ou quand l'icône verte DÉMARRER est cliquée. |
| [![](/reference_manual/control/whenbutton_50p.png)](/fr/reference_manual/control#when-button-pressed) | Les blocs sous ce bloc chapeau s'exécutent quand les boutons A, B ou A+B<br>sont pressés. |
| [![](/reference_manual/control/forever_50p.png)](/fr/reference_manual/control#forever) | Les blocs dans ce bloc de type C s'exécutent encore et encore, indéfiniment. |
| [![](/reference_manual/control/repeat_50p.png)](/fr/reference_manual/control#repeat) | Les blocs dans ce bloc de type C s'exécutent le nombre de fois donné. |
| [![](/reference_manual/control/waitmillis_50p.png)](/fr/reference_manual/control#wait-millisecs) | Attend le nombre de millisecondes donné avant de continuer. |
| [![](/reference_manual/control/if_50p.png)](/fr/reference_manual/control#if) | Les blocs dans ce bloc de type C ne s'exécutent que si la condition donnée est vraie. |
| [![](/reference_manual/control/when_50p.png)](/fr/reference_manual/control#when) | Les blocs sous ce bloc chapeau s'exécutent quand la<br>condition donnée devient vraie. |
| [![](/reference_manual/control/waituntil_50p.png)](/fr/reference_manual/control#wait-until) | Attend que la condition donnée devienne vraie<br>avant de passer au bloc suivant dans la séquence. |
| [![](/reference_manual/control/return_50p.png)](/fr/reference_manual/control#return) | Arrête l'exécution du script et renvoie la valeur donnée comme résultat. |
| [![](/reference_manual/control/whenreceived_50p.png)](/fr/reference_manual/control#when-received) | Les blocs sous ce bloc chapeau s'exécutent quand un message<br>du nom donné est diffusé. |
| [![](/reference_manual/control/broadcast_50p.png)](/fr/reference_manual/control#broadcast) | Diffuse le message donné. |
| [![](/reference_manual/control/comment_50p.png)](/fr/reference_manual/control#comment) | Ce bloc ne fait rien. Il est utilisé pour ajouter des notes et de la documentation aux scripts. |
| [![](/reference_manual/control/range_50p.png)](/fr/reference_manual/control#range) | Utilisé comme contrôle de plage de paramètres dans la boucle POUR (FOR LOOP). |
| [![](/reference_manual/control/for_50p.png)](/fr/reference_manual/control#for) | Les blocs dans ce bloc de type C s'exécutent le nombre de fois donné.<br>La variable donnée est fixée au numéro d'itération avant chaque itération. |
| [![](/reference_manual/control/repeatuntil_50p.png)](/fr/reference_manual/control#repeat-until) | Les blocs dans ce bloc de type C s'exécutent jusqu'à ce que<br>la condition donnée devienne vraie. |
| [![](/reference_manual/control/stopthis_50p.png)](/fr/reference_manual/control#stop-this-task) | Arrête l'exécution du script dans lequel il apparaît. |
| [![](/reference_manual/control/stopother_50p.png)](/fr/reference_manual/control#stop-other-tasks) | Arrête tous les autres scripts en cours d'exécution,<br>mais le script où apparaît le bloc continue de s'exécuter. |
| **Avancé** | |
| [![](/reference_manual/control/waitmicros_50p.png)](/fr/reference_manual/control#wait-microsecs) | Attend le nombre de microsecondes donné avant de continuer. |
| [![](/reference_manual/control/lastmsg_50p.png)](/fr/reference_manual/control#last-message) | Renvoie le dernier message reçu à la suite d'un bloc de diffusion. |
| [![](/reference_manual/control/range_50p.png)](/fr/reference_manual/control#range) | Renvoie les valeurs de l'argument de fonction sélectionné. |
| [![](/reference_manual/control/call-cmd_50p.png)](/fr/reference_manual/control#call-custom-command) | Appelle le bloc personnalisé nommé (nom de fonction), opt : avec une liste de paramètres. |
| [![](/reference_manual/control/call-rep_50p.png)](/fr/reference_manual/control#call-custom-reporter) | Renvoie le résultat de l'appel du bloc personnalisé nommé (opt : avec une liste de paramètres). |

## OPÉRATEURS (OPERATORS)

| | [Plus de détails et exemples](/fr/reference_manual/operators/) |
| --- | --- |
| [![](/reference_manual/operators/add_50p.png)](/fr/reference_manual/operators#plus) | Plus |
| [![](/reference_manual/operators/sub_50p.png)](/fr/reference_manual/operators#minus) | Moins |
| [![](/reference_manual/operators/mult_50p.png)](/fr/reference_manual/operators#multiply) | Multiplier |
| [![](/reference_manual/operators/div_50p.png)](/fr/reference_manual/operators#divide) | Diviser |
| [![](/reference_manual/operators/mod_50p.png)](/fr/reference_manual/operators#modulus) | Renvoie le reste de la division du premier nombre par le second. |
| [![](/reference_manual/operators/abs_50p.png)](/fr/reference_manual/operators#abs) | Renvoie la magnitude du nombre donné (toujours >= 0). |
| [![](/reference_manual/operators/min_50p.png)](/fr/reference_manual/operators#min) | Renvoie la plus petite des valeurs. |
| [![](/reference_manual/operators/max_50p.png)](/fr/reference_manual/operators#max) | Renvoie la plus grande des valeurs. |
| [![](/reference_manual/operators/rand_50p.png)](/fr/reference_manual/operators#random) | Renvoie un nombre choisi au hasard entre<br>la première et la seconde valeur. |
| [![](/reference_manual/operators/sum_50p.png)](/fr/reference_manual/operators#sum) | Renvoie la somme des valeurs des arguments. |
| [![](/reference_manual/operators/less_50p.png)](/fr/reference_manual/operators#less-than) | Renvoie true si la première valeur est plus petite<br>que la seconde. |
| [![](/reference_manual/operators/lessequal_50p.png)](/fr/reference_manual/operators#less-than-or-equal) | Renvoie true si la première valeur est plus petite<br>ou égale à la seconde. |
| [![](/reference_manual/operators/equal_50p.png)](/fr/reference_manual/operators#equal) | Renvoie true si les deux valeurs sont égales. |
| [![](/reference_manual/operators/unequal_50p.png)](/fr/reference_manual/operators#unequal) | Renvoie true si les deux valeurs ne sont pas égales. |
| [![](/reference_manual/operators/greaterequal_50p.png)](/fr/reference_manual/operators#greater-than-or-equal) | Renvoie true si la première valeur est plus<br>grande ou égale à la seconde. |
| [![](/reference_manual/operators/greater_50p.png)](/fr/reference_manual/operators#greater-than) | Renvoie true si la première valeur est plus<br>grande que la seconde. |
| [![](/reference_manual/operators/bool_tf_50p.png)](/fr/reference_manual/operators#boolean-true/false) | Constante booléenne : true ou false selon<br>la position du sélecteur. |
| [![](/reference_manual/operators/bool_not_50p.png)](/fr/reference_manual/operators#boolean-not) | Renvoie l'inverse logique du booléen donné (ex. "not true" renvoie false). |
| [![](/reference_manual/operators/bool_and_50p.png)](/fr/reference_manual/operators#boolean-and) | Renvoie true seulement si les deux valeurs sont vraies. |
| [![](/reference_manual/operators/bool_or_50p.png)](/fr/reference_manual/operators#boolean-or) | Renvoie true si l'une ou les deux valeurs sont vraies. |
| [![](/reference_manual/operators/tostring_50p.png)](/fr/reference_manual/operators#to-string) | Renvoie l'expression saisie convertie en chaîne de caractères (String). |
| [![](/reference_manual/operators/istype_50p.png)](/fr/reference_manual/operators#is-type) | Renvoie true si la première entrée est une valeur du type de données donné. |
| [![](/reference_manual/operators/convert_50p.png)](/fr/reference_manual/operators#convert) | Renvoie l'expression sur la gauche convertie au<br>type de données sélectionné dans le menu de droite. |
| **Avancé** | |
| [![](/reference_manual/operators/ternaryif_50p.png)](/fr/reference_manual/operators#ternary-if) | Évalue la condition exprimée en première position et<br>renvoie la 2ème expression si VRAI ou la 3ème si FAUX. |
| [![](/reference_manual/operators/rescale_50p.png)](/fr/reference_manual/operators#rescale) | Prend une valeur exprimée dans la première entrée et<br>la met à l'échelle de la plage "de" vers la plage "à". |
| [![](/reference_manual/operators/sqrt_50p.png)](/fr/reference_manual/operators#srqt) | Renvoie la racine carrée du nombre. |
| [![](/reference_manual/operators/arctan_50p.png)](/fr/reference_manual/operators#arctan) | Calcule l'angle à partir des côtés donnés d'un triangle rectangle, et renvoie des degrés, multipliés par 100. x est adjacent, y est opposé. |
| [![](/reference_manual/operators/hex_50p.png)](/fr/reference_manual/operators#hex) | Renvoie la valeur de la chaîne hexadécimale donnée. |
| [![](/reference_manual/operators/binary_50p.png)](/fr/reference_manual/operators#binary) | Renvoie la valeur de la chaîne binaire donnée (max. 30 bits). |
| [![](/reference_manual/operators/bitwise-and_50p.png)](/fr/reference_manual/operators#bitwise-and) | Renvoie le ET bit à bit de deux nombres. |
| [![](/reference_manual/operators/bitwise-or_50p.png)](/fr/reference_manual/operators#bitwise-or) | Renvoie le OU bit à bit de deux nombres. |
| [![](/reference_manual/operators/bitwise-xor_50p.png)](/fr/reference_manual/operators#bitwise-xor) | Renvoie le OU exclusif (XOR) bit à bit de deux nombres. |
| [![](/reference_manual/operators/bitwise-not_50p.png)](/fr/reference_manual/operators#bitwise-not) | Renvoie le NON bit à bit (inverse) du nombre donné. |
| [![](/reference_manual/operators/bitwise-left-shift_50p.png)](/fr/reference_manual/operators#bitwise-left-shift) | Renvoie le DÉCALAGE À GAUCHE du nombre donné d'une quantité donnée. |
| [![](/reference_manual/operators/bitwise-right-shift_50p.png)](/fr/reference_manual/operators#bitwise-right-shift) | Renvoie le DÉCALAGE À DROITE (arithmétique) du nombre donné d'une quantité donnée. |

## VARIABLES (VARIABLES)

| | [Plus de détails et exemples](/fr/reference_manual/variables/) |
| --- | --- |
| [![](/reference_manual/variables/addvar.png)](/fr/reference_manual/variables#add-a-variable) | **[Bouton]** Crée une variable globale utilisable dans tous les scripts. |
| [![](/reference_manual/variables/delvar.png)](/fr/reference_manual/variables#delete-a-variable) | **[Bouton]** Supprime une variable globale. |
| [![](/reference_manual/variables/set_50p.png)](/fr/reference_manual/variables#set-variable) | Assigne la valeur donnée à une variable. |
| [![](/reference_manual/variables/change_50p.png)](/fr/reference_manual/variables#change-variable) | Change la valeur d'une variable du montant donné. |
| **Avancé** | |
| [![](/reference_manual/variables/initlocal_50p.png)](/fr/reference_manual/variables#initialize-local) | Crée une variable locale au script contenant,<br>et l'initialise à la valeur donnée. |

## DONNÉES (DATA)

| | [Plus de détails et exemples](/fr/reference_manual/data/) |
| --- | --- |
| [![](/reference_manual/data/item_50p.png)](/fr/reference_manual/data#item) | Renvoie le Nième élément d'une liste, d'une chaîne ou d'un tableau d'octets. |
| [![](/reference_manual/data/length_50p.png)](/fr/reference_manual/data#length-of) | Renvoie le nombre d'éléments dans une liste, une chaîne ou un tableau d'octets. |
| [![](/reference_manual/data/join_50p.png)](/fr/reference_manual/data#join) | Combine (concatène) des chaînes, des listes ou des tableaux d'octets et renvoie le résultat. |
| [![](/reference_manual/data/list_50p.png)](/fr/reference_manual/data#list) | Renvoie une courte liste contenant les éléments donnés. |
| [![](/reference_manual/data/addlist_50p.png)](/fr/reference_manual/data#add-to-list) | Ajoute un élément à la fin d'une liste. |
| [![](/reference_manual/data/replace_50p.png)](/fr/reference_manual/data#repllace-item) | Remplace le Nième élément d'une liste par la valeur donnée.<br>Peut aussi remplacer tous les éléments par une valeur. |
| [![](/reference_manual/data/delete_50p.png)](/fr/reference_manual/data#delete-item) | Supprime le Nième élément d'une liste. La liste résultante est réduite en taille.<br>Peut aussi supprimer tous les éléments. |
| [![](/reference_manual/data/find_50p.png)](/fr/reference_manual/data#find) | Renvoie l'emplacement d'une sous-chaîne dans une chaîne ou d'un élément dans une liste. Renvoie -1 si non trouvé. |
| [![](/reference_manual/data/copy_50p.png)](/fr/reference_manual/data#copy) | Renvoie une copie d'une liste, d'une chaîne ou d'un tableau d'octets contenant les éléments dans la plage d'index donnée. |
| [![](/reference_manual/data/split_50p.png)](/fr/reference_manual/data#split) | Renvoie une liste en divisant la chaîne spécifiée par un délimiteur. |
| **Avancé** | |
| [![](/reference_manual/data/joinitems_50p.png)](/fr/reference_manual/data#join-items-of-list) | Combine les éléments d'une liste en une chaîne, éventuellement séparés par un délimiteur. |
| [![](/reference_manual/data/unicode_50p.png)](/fr/reference_manual/data#unicode) | Renvoie la valeur numérique Unicode du Nième caractère de la chaîne donnée. |
| [![](/reference_manual/data/stringunicode_50p.png)](/fr/reference_manual/data#string-from-unicode) | Renvoie le caractère Unicode pour le nombre donné. |
| [![](/reference_manual/data/newlist_50p.png)](/fr/reference_manual/data#new-list) | Renvoie une nouvelle liste de la longueur donnée avec tous les éléments réglés à zéro. |
| [![](/reference_manual/data/newbyte_50p.png)](/fr/reference_manual/data#new-byte-array) | Renvoie un nouveau tableau d'octets de la longueur donnée avec tous les octets réglés à zéro. |
| [![](/reference_manual/data/asbytearray_50p.png)](/fr/reference_manual/data#as-byte-array) | Renvoie un tableau d'octets de la chaîne dans la zone d'entrée. |
| [![](/reference_manual/data/freemem_50p.png)](/fr/reference_manual/data#free-memory) | Renvoie une chaîne indiquant le nombre de mots de 32 bits de mémoire dynamique disponible. |

## MES BLOCS (MY BLOCKS)

| | [Plus de détails et exemples](/fr/reference_manual/myblocks/) |
| --- | --- |
| [![](/reference_manual/myblocks/addcommand.png)](/fr/reference_manual/myblocks#add-a-command-block) | **[Bouton]** Crée un bloc de commande (fonction) défini par l'utilisateur. |
| [![](/reference_manual/myblocks/addrep.png)](/fr/reference_manual/myblocks#add-a-reporter-block) | **[Bouton]** Crée un bloc rapporteur (fonction) défini par l'utilisateur. |

> Les catégories de blocs sont codées par couleur pour une identification facile. Les blocs dans les sections marquées **Avancé** ne sont visibles que lorsque "**afficher les blocs avancés**" a été sélectionné.
{.is-info}
