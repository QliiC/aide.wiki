---
title: Référence des blocs
description: Brèves descriptions de tous les blocs de la palette
published: true
date: 2026-12-01T00:46:40.887Z
tags: 
editor: markdown
dateCreated: 2020-12-16T19:14:28.498Z
---
![](/fr/reference_manual/menus/menu_main_nosel_70p.png)

> Dans toutes les sections **Plus de détails et d'exemples** ci-dessous, tous les blocs d'exemple de code peuvent être **glissés-déposés** dans la zone de scripts de l'IDE MicroBlocks pour une copie et une exécution immédiates.
{.is-info}

## SORTIE

|  | [Plus de détails et d'exemples](/fr/reference_manual/output/) |
| --- | --- |
| [![](/fr/reference_manual/output/setuserled_50p.png)](/fr/reference_manual/output#set-user-led) | Allume ou éteint la LED utilisateur. Sur la micro:bit (et les cartes<br>qui simulent un écran micro:bit), la LED utilisateur se trouve au centre<br>de la première rangée de l'écran. |
| [![](/fr/reference_manual/output/say_50p.png)](/fr/reference_manual/output#say) | Affiche une bulle avec la ou les valeurs données. |
| [![](/fr/reference_manual/output/graph_50p.png)](/fr/reference_manual/output#graph) | Trace la ou les valeurs données dans le panneau d'affichage graphique des données. |
| [![](/fr/reference_manual/output/cleargraph_50p.png)](/fr/reference_manual/output#cleargraph) | Efface la ou les valeurs du graphique. |

## ENTRÉE

|  | [Plus de détails et d'exemples](/fr/reference_manual/input/) |
| --- | --- |
| [![](/fr/reference_manual/input/buttona_50p.png)](/fr/reference_manual/input#button-a) | Renvoie l'état du bouton A.<br>true = appuyé, false = relâché. |
| [![](/fr/reference_manual/input/buttonb_50p.png)](/fr/reference_manual/input#button-b) | Renvoie l'état du bouton B.<br>true = appuyé, false = relâché. |
| [![](/fr/reference_manual/input/timer_50p.png)](/fr/reference_manual/input#timer) | Renvoie les millisecondes écoulées depuis la dernière réinitialisation du chronomètre. |
| [![](/fr/reference_manual/input/resettimer_50p.png)](/fr/reference_manual/input#reset-timer) | Réinitialise le chronomètre à zéro.<br>(les blocs millisecondes et microsecondes ne sont pas affectés) |
| [![](/fr/reference_manual/input/seconds_50p.png)](/fr/reference_manual/input#seconds) | Renvoie les secondes écoulées depuis la mise sous tension<br>ou la réinitialisation matérielle de la carte. |
| [![](/fr/reference_manual/input/millis_50p.png)](/fr/reference_manual/input#milliseconds) | Renvoie les millisecondes écoulées depuis la mise sous tension<br>ou la réinitialisation matérielle de la carte. |
| [![](/fr/reference_manual/input/micros_50p.png)](/fr/reference_manual/input#microseconds) | Renvoie les microsecondes écoulées depuis la mise sous tension<br>ou la réinitialisation matérielle de la carte. |
| [![](/fr/reference_manual/input/boardtype_50p.png)](/fr/reference_manual/input#board-type) | Renvoie le type de cet appareil.<br>ex. : micro:bit, ESP32 ou Clue. |
| [![](/fr/reference_manual/input/connected2ide_50p.png)](/fr/reference_manual/input#connected-to-ide) | Indique si le microcontrôleur est connecté à l'IDE. |
| [![](/fr/reference_manual/input/version_50p.png)](/fr/reference_manual/input#version) | Renvoie la version du micrologiciel (firmware) sur le microcontrôleur. |
| [![](/fr/reference_manual/input/bleid_50p.png)](/fr/reference_manual/input#ble-id) | Renvoie l'identifiant BLE à 3 lettres du microcontrôleur. |
| [![](/fr/reference_manual/input/millissince_50p.png)](/fr/reference_manual/input#milliseconds-since) | Renvoie les millisecondes écoulées depuis le temps de référence donné. |
| [![](/fr/reference_manual/input/microssince_50p.png)](/fr/reference_manual/input#microseconds-since) | Renvoie les microsecondes écoulées depuis le temps de référence donné. |

## BROCHES

|  | [Plus de détails et d'exemples](/fr/reference_manual/pins/) |
| --- | --- |
| [![](/fr/reference_manual/pins/readdig_50p.png)](/fr/reference_manual/pins#read-digital) | Renvoie la valeur (true ou false) de la broche numérique donnée. |
| [![](/fr/reference_manual/pins/readana_50p.png)](/fr/reference_manual/pins#read-analog) | Renvoie la valeur (0 - 1023) de la broche analogique donnée. |
| [![](/fr/reference_manual/pins/setdig_50p.png)](/fr/reference_manual/pins#set-digital) | Définit la valeur (true ou false) de la broche numérique donnée. |
| [![](/fr/reference_manual/pins/setpin_50p.png)](/fr/reference_manual/pins#set-pin) | Définit la valeur (0 - 1023) de la broche analogique donnée. |
| [![](/fr/reference_manual/pins/analogpins_50p.png)](/fr/reference_manual/pins#analog-pins) | Renvoie le nombre total de broches analogiques prises en charge par cet appareil. |
| [![](/fr/reference_manual/pins/digitalpins_50p.png)](/fr/reference_manual/pins#digital-pins) | Renvoie le nombre total de broches numériques prises en charge par cet appareil. |

## COMM

La catégorie Comm contient des blocs qui communiquent avec des périphériques matériels via un bus Inter-Integrated Circuit (I2C, prononcé « I deux C »), Serial Peripheral Interface (SPI) ou le port série UART. Ces blocs avancés sont généralement utilisés par des personnes ayant une expérience matérielle pour créer des bibliothèques pour des périphériques tels que des capteurs ou le kit robotique Hummingbird:bit.

Pour utiliser ces blocs, vous devrez étudier la fiche technique (data sheet) du périphérique matériel concerné. De nombreux périphériques I2C et SPI doivent être configurés ou activés avant utilisation. Il est souvent utile de trouver et d'étudier le code source d'une bibliothèque existante pour ce périphérique.

> La catégorie **Comm** n'est visible que lorsque l'option **Afficher les blocs avancés** a été sélectionnée.
{.is-info}

| **Avancé** | [Plus de détails et d'exemples](/fr/reference_manual/comm/) |
| --- | --- |
| [![](/fr/reference_manual/comm/i2cgetreg_50p.png)](/fr/reference_manual/comm#i2c-get-device) | Renvoie la valeur du registre donné (0-255)<br>du périphérique I2C donné (0-127). |
| [![](/fr/reference_manual/comm/i2csetreg_50p.png)](/fr/reference_manual/comm#i2c-set-device) | Écrit un octet de 8 bits (0-255) dans le<br>périphérique et le registre I2C donnés. |
| [![](/fr/reference_manual/comm/i2cread_50p.png)](/fr/reference_manual/comm#i2c-read-list) | Reçoit plusieurs octets depuis le périphérique I2C donné. |
| [![](/fr/reference_manual/comm/i2cwrite_50p.png)](/fr/reference_manual/comm#i2c-write-list) | Envoie plusieurs octets au périphérique I2C donné. |
| [![](/fr/reference_manual/comm/spisend_50p.png)](/fr/reference_manual/comm#spi-send) | Envoie un octet au périphérique SPI. |
| [![](/fr/reference_manual/comm/spirecv_50p.png)](/fr/reference_manual/comm#spi-receive) | Lit un octet depuis le périphérique SPI tout en envoyant<br>un octet nul et renvoie l'octet reçu. |
| [![](/fr/reference_manual/comm/serialopen_50p.png)](/fr/reference_manual/comm#serial-open) | Ouvre le port série au débit en bauds spécifié. |
| [![](/fr/reference_manual/comm/serialclose_50p.png)](/fr/reference_manual/comm#serial-close) | Ferme le port série. |
| [![](/fr/reference_manual/comm/serialread_50p.png)](/fr/reference_manual/comm#serial-read) | Reçoit plusieurs octets depuis le port série. |
| [![](/fr/reference_manual/comm/serialwrite_50p.png)](/fr/reference_manual/comm#serial-write) | Envoie plusieurs octets au port série. |
| [![](/fr/reference_manual/comm/serialwritereporter_50p.png)](/fr/reference_manual/comm#serial-write-starting-at) | Envoie plusieurs octets au port série à partir d'un octet sélectionné. |
| [![](/fr/reference_manual/comm/softserialwrite_50p.png)](/fr/reference_manual/comm#soft-serial-write) | Envoie un octet au port softSerial. |
| [![](/fr/reference_manual/comm/duelinkreceive_50p.png)](/fr/reference_manual/comm#duelink-receive) | Reçoit plusieurs octets depuis le périphérique Duelink (un tableau d'octets). |
| [![](/fr/reference_manual/comm/duelinksend_50p.png)](/fr/reference_manual/comm#duelink-send) | Envoie plusieurs octets au périphérique Duelink à partir d'un octet sélectionné. |

## CONTRÔLE

|  | [Plus de détails et d'exemples](/fr/reference_manual/control/) |
| --- | --- |
| [![](/fr/reference_manual/control/whenstarted_50p.png)](/fr/reference_manual/control#when-started) | Les blocs sous ce bloc chapeau s'exécutent lorsque la carte est mise sous tension<br>ou lorsque l'icône verte RUN est cliquée. |
| [![](/fr/reference_manual/control/whenbutton_50p.png)](/fr/reference_manual/control#when-button-pressed) | Les blocs sous ce bloc chapeau s'exécutent lorsque les boutons A, B ou A+B<br>sont appuyés. |
| [![](/fr/reference_manual/control/forever_50p.png)](/fr/reference_manual/control#forever) | Les blocs dans ce bloc en C s'exécutent en boucle, indéfiniment. |
| [![](/fr/reference_manual/control/repeat_50p.png)](/fr/reference_manual/control#repeat) | Les blocs dans ce bloc en C s'exécutent le nombre de fois indiqué. |
| [![](/fr/reference_manual/control/waitmillis_50p.png)](/fr/reference_manual/control#wait-millisecs) | Attend le nombre de millisecondes indiqué avant de continuer. |
| [![](/fr/reference_manual/control/if_50p.png)](/fr/reference_manual/control#if) | Les blocs dans ce bloc en C ne s'exécutent que si la condition donnée est vraie. |
| [![](/fr/reference_manual/control/when_50p.png)](/fr/reference_manual/control#when) | Les blocs sous ce bloc chapeau s'exécutent lorsque la<br>condition donnée devient vraie. |
| [![](/fr/reference_manual/control/waituntil_50p.png)](/fr/reference_manual/control#wait-until) | Attend que la condition donnée devienne vraie<br>avant que l'exécution ne passe au bloc suivant dans la séquence. |
| [![](/fr/reference_manual/control/return_50p.png)](/fr/reference_manual/control#return) | Arrête l'exécution du script et renvoie la valeur donnée comme résultat. |
| [![](/fr/reference_manual/control/whenreceived_50p.png)](/fr/reference_manual/control#when-received) | Les blocs sous ce bloc chapeau s'exécutent lorsqu'un message<br>du nom donné est diffusé. |
| [![](/fr/reference_manual/control/broadcast_50p.png)](/fr/reference_manual/control#broadcast) | Diffuse le message donné. |
| [![](/fr/reference_manual/control/comment_50p.png)](/fr/reference_manual/control#comment) | Ce bloc ne fait rien. Il sert à ajouter des notes et de la documentation aux scripts. |
| [![](/fr/reference_manual/control/range_50p.png)](/fr/reference_manual/control#range) | Utilisé comme contrôle de plage de paramètres dans la boucle FOR. |
| [![](/fr/reference_manual/control/for_50p.png)](/fr/reference_manual/control#for) | Les blocs dans ce bloc en C s'exécutent le nombre de fois indiqué.<br>La variable donnée est définie sur le numéro d'itération avant chaque itération. |
| [![](/fr/reference_manual/control/repeatuntil_50p.png)](/fr/reference_manual/control#repeat-until) | Les blocs dans ce bloc en C s'exécutent jusqu'à ce que<br>la condition donnée devienne vraie. |
| [![](/fr/reference_manual/control/stopthis_50p.png)](/fr/reference_manual/control#stop-this-task) | Arrête l'exécution du script dans lequel il apparaît. |
| [![](/fr/reference_manual/control/stopother_50p.png)](/fr/reference_manual/control#stop-other-tasks) | Arrête tous les autres scripts en cours d'exécution à ce moment-là,<br>mais le script dans lequel le bloc apparaît continue de s'exécuter. |
| **Avancé** |  |
| [![](/fr/reference_manual/control/waitmicros_50p.png)](/fr/reference_manual/control#wait-microsecs) | Attend le nombre de microsecondes indiqué avant de continuer. |
| [![](/fr/reference_manual/control/lastmsg_50p.png)](/fr/reference_manual/control#last-message) | Renvoie le dernier message reçu à la suite d'un bloc de diffusion. |
| [![](/fr/reference_manual/control/range_50p.png)](/fr/reference_manual/control#range) | Renvoie les valeurs de l'argument de fonction sélectionné. |
| [![](/fr/reference_manual/control/call-cmd_50p.png)](/fr/reference_manual/control#call-custom-command) | Appelle le bloc personnalisé nommé (nom de fonction), opt. : avec une liste de paramètres. |
| [![](/fr/reference_manual/control/call-rep_50p.png)](/fr/reference_manual/control#call-custom-reporter) | Renvoie le résultat de l'appel du bloc personnalisé nommé (opt. : avec une liste de paramètres). |

## OPÉRATEURS

|  | [Plus de détails et d'exemples](/fr/reference_manual/operators/) |
| --- | --- |
| [![](/fr/reference_manual/operators/add_50p.png)](/fr/reference_manual/operators#plus) | Plus |
| [![](/fr/reference_manual/operators/sub_50p.png)](/fr/reference_manual/operators#minus) | Moins |
| [![](/fr/reference_manual/operators/mult_50p.png)](/fr/reference_manual/operators#multiply) | Multiplier |
| [![](/fr/reference_manual/operators/div_50p.png)](/fr/reference_manual/operators#divide) | Diviser |
| [![](/fr/reference_manual/operators/mod_50p.png)](/fr/reference_manual/operators#modulus) | Renvoie le reste de la division du premier nombre par le second. |
| [![](/fr/reference_manual/operators/abs_50p.png)](/fr/reference_manual/operators#abs) | Renvoie la valeur absolue du nombre donné (toujours >= 0). |
| [![](/fr/reference_manual/operators/min_50p.png)](/fr/reference_manual/operators#min) | Renvoie la plus petite des valeurs. |
| [![](/fr/reference_manual/operators/max_50p.png)](/fr/reference_manual/operators#max) | Renvoie la plus grande des valeurs. |
| [![](/fr/reference_manual/operators/rand_50p.png)](/fr/reference_manual/operators#random) | Renvoie un nombre choisi aléatoirement entre<br>la première et la seconde valeur. |
| [![](/fr/reference_manual/operators/sum_50p.png)](/fr/reference_manual/operators#sum) | Renvoie la somme des valeurs des arguments. |
| [![](/fr/reference_manual/operators/less_50p.png)](/fr/reference_manual/operators#less-than) | Renvoie true si la première valeur est plus petite<br>que la seconde. |
| [![](/fr/reference_manual/operators/lessequal_50p.png)](/fr/reference_manual/operators#less-than-or-equal) | Renvoie true si la première valeur est plus petite<br>ou égale à la seconde. |
| [![](/fr/reference_manual/operators/equal_50p.png)](/fr/reference_manual/operators#equal) | Renvoie true si les deux valeurs sont égales. |
| [![](/fr/reference_manual/operators/unequal_50p.png)](/fr/reference_manual/operators#unequal) | Renvoie true si les deux valeurs ne sont pas égales. |
| [![](/fr/reference_manual/operators/greaterequal_50p.png)](/fr/reference_manual/operators#greater-than-or-equal) | Renvoie true si la première valeur est<br>plus grande ou égale à la seconde. |
| [![](/fr/reference_manual/operators/greater_50p.png)](/fr/reference_manual/operators#greater-than) | Renvoie true si la première valeur est plus grande<br>que la seconde. |
| [![](/fr/reference_manual/operators/bool_tf_50p.png)](/fr/reference_manual/operators#boolean-true/false) | Constante booléenne : true ou false selon<br>la position du sélecteur. |
| [![](/fr/reference_manual/operators/bool_not_50p.png)](/fr/reference_manual/operators#boolean-not) | Renvoie l'inverse logique du booléen donné (ex. : « not true » renvoie false) |
| [![](/fr/reference_manual/operators/bool_and_50p.png)](/fr/reference_manual/operators#boolean-and) | Renvoie true uniquement si les deux valeurs sont vraies. |
| [![](/fr/reference_manual/operators/bool_or_50p.png)](/fr/reference_manual/operators#boolean-or) | Renvoie true si l'une ou les deux valeurs sont vraies. |
| [![](/fr/reference_manual/operators/tostring_50p.png)](/fr/reference_manual/operators#to-string) | Renvoie l'expression d'entrée convertie en chaîne de caractères (String). |
| [![](/fr/reference_manual/operators/istype_50p.png)](/fr/reference_manual/operators#is-type) | Renvoie true si la première entrée est une valeur du type de données indiqué. |
| [![](/fr/reference_manual/operators/convert_50p.png)](/fr/reference_manual/operators#convert) | Renvoie l'expression d'entrée à gauche convertie dans le<br>type de données sélectionné dans le menu à droite. |
| **Avancé** |  |
| [![](/fr/reference_manual/operators/ternaryif_50p.png)](/fr/reference_manual/operators#ternary-if) | Évalue la condition exprimée en première position et<br>renvoie la 2e expression si TRUE ou la 3e expression si FALSE. |
| [![](/fr/reference_manual/operators/rescale_50p.png)](/fr/reference_manual/operators#rescale) | Prend une valeur exprimée dans le premier emplacement d'entrée et<br>la met à l'échelle de la plage « from » vers la plage « to ». |
| [![](/fr/reference_manual/operators/sqrt_50p.png)](/fr/reference_manual/operators#srqt) | Renvoie la racine carrée du nombre. |
| [![](/fr/reference_manual/operators/arctan_50p.png)](/fr/reference_manual/operators#arctan) | Calcule l'angle à partir des côtés donnés d'un triangle rectangle et renvoie des degrés multipliés par 100. x est le côté adjacent, y est le côté opposé. |
| [![](/fr/reference_manual/operators/hex_50p.png)](/fr/reference_manual/operators#hex) | Renvoie la valeur de la chaîne hexadécimale donnée. |
| [![](/fr/reference_manual/operators/binary_50p.png)](/fr/reference_manual/operators#binary) | Renvoie la valeur de la chaîne binaire donnée (max. 30 bits). |
| [![](/fr/reference_manual/operators/bitwise-and_50p.png)](/fr/reference_manual/operators#bitwise-and) | Renvoie le ET bit à bit de deux nombres. |
| [![](/fr/reference_manual/operators/bitwise-or_50p.png)](/fr/reference_manual/operators#bitwise-or) | Renvoie le OU bit à bit de deux nombres. |
| [![](/fr/reference_manual/operators/bitwise-xor_50p.png)](/fr/reference_manual/operators#bitwise-xor) | Renvoie le OU exclusif (XOR) bit à bit de deux nombres. |
| [![](/fr/reference_manual/operators/bitwise-not_50p.png)](/fr/reference_manual/operators#bitwise-not) | Renvoie le NON (inverse) bit à bit du nombre donné. |
| [![](/fr/reference_manual/operators/bitwise-left-shift_50p.png)](/fr/reference_manual/operators#bitwise-left-shift) | Renvoie le DÉCALAGE À GAUCHE du nombre donné de la quantité indiquée. |
| [![](/fr/reference_manual/operators/bitwise-right-shift_50p.png)](/fr/reference_manual/operators#bitwise-right-shift) | Renvoie le DÉCALAGE À DROITE (arithmétique) du nombre donné de la quantité indiquée. |

## VARIABLES

|  | [Plus de détails et d'exemples](/fr/reference_manual/variables/) |
| --- | --- |
| [![](/fr/reference_manual/variables/addvar.png)](/fr/reference_manual/variables#add-a-variable) | **[Bouton]** Crée une variable globale utilisable dans tous les scripts. |
| [![](/fr/reference_manual/variables/delvar.png)](/fr/reference_manual/variables#delete-a-variable) | **[Bouton]** Supprime une variable globale. |
| [![](/fr/reference_manual/variables/set_50p.png)](/fr/reference_manual/variables#set-variable) | Attribue la valeur donnée à une variable. |
| [![](/fr/reference_manual/variables/change_50p.png)](/fr/reference_manual/variables#change-variable) | Modifie la valeur d'une variable de la quantité indiquée. |
| **Avancé** |  |
| [![](/fr/reference_manual/variables/initlocal_50p.png)](/fr/reference_manual/variables#initialize-local) | Crée une variable locale au script contenant,<br>et l'initialise à la valeur donnée. |

## DONNÉES

|  | [Plus de détails et d'exemples](/fr/reference_manual/data/) |
| --- | --- |
| [![](/fr/reference_manual/data/item_50p.png)](/fr/reference_manual/data#item) | Renvoie le N-ième élément d'une liste, d'une chaîne ou d'un tableau d'octets. |
| [![](/fr/reference_manual/data/length_50p.png)](/fr/reference_manual/data#length-of) | Renvoie le nombre d'éléments dans une liste, une chaîne ou un tableau d'octets. |
| [![](/fr/reference_manual/data/join_50p.png)](/fr/reference_manual/data#join) | Combine (concatène) des chaînes, des listes ou des tableaux d'octets et renvoie le résultat. |
| [![](/fr/reference_manual/data/list_50p.png)](/fr/reference_manual/data#list) | Renvoie une courte liste contenant les éléments donnés. |
| [![](/fr/reference_manual/data/addlist_50p.png)](/fr/reference_manual/data#add-to-list) | Ajoute un élément à la fin d'une liste. |
| [![](/fr/reference_manual/data/replace_50p.png)](/fr/reference_manual/data#repllace-item) | Remplace le N-ième élément d'une liste par la valeur donnée.<br>Peut également remplacer tous les éléments par une valeur. |
| [![](/fr/reference_manual/data/delete_50p.png)](/fr/reference_manual/data#delete-item) | Supprime le N-ième élément d'une liste. La liste résultante est réduite en taille.<br>Peut également supprimer tous les éléments. |
| [![](/fr/reference_manual/data/find_50p.png)](/fr/reference_manual/data#find) | Renvoie la position d'une sous-chaîne dans une chaîne ou d'un élément dans une liste. Renvoie -1 si non trouvé. |
| [![](/fr/reference_manual/data/copy_50p.png)](/fr/reference_manual/data#copy) | Renvoie une copie d'une liste, d'une chaîne ou d'un tableau d'octets contenant les éléments dans la plage d'indices donnée. |
| [![](/fr/reference_manual/data/split_50p.png)](/fr/reference_manual/data#split) | Renvoie une liste en découpant la chaîne spécifiée selon le délimiteur. |
| **Avancé** |  |
| [![](/fr/reference_manual/data/joinitems_50p.png)](/fr/reference_manual/data#join-items-of-list) | Combine les éléments d'une liste en une chaîne, éventuellement séparés par un délimiteur. |
| [![](/fr/reference_manual/data/unicode_50p.png)](/fr/reference_manual/data#unicode) | Renvoie la valeur numérique Unicode du N-ième caractère de la chaîne donnée. |
| [![](/fr/reference_manual/data/stringunicode_50p.png)](/fr/reference_manual/data#string-from-unicode) | Renvoie le caractère Unicode correspondant au nombre donné. |
| [![](/fr/reference_manual/data/newlist_50p.png)](/fr/reference_manual/data#new-list) | Renvoie une nouvelle liste de la longueur donnée avec tous les éléments définis à zéro. |
| [![](/fr/reference_manual/data/newbyte_50p.png)](/fr/reference_manual/data#new-byte-array) | Renvoie un nouveau tableau d'octets de la longueur donnée avec tous les octets définis à zéro. |
| [![](/fr/reference_manual/data/asbytearray_50p.png)](/fr/reference_manual/data#as-byte-array) | Renvoie un tableau d'octets de la chaîne dans la zone d'entrée. |
| [![](/fr/reference_manual/data/freemem_50p.png)](/fr/reference_manual/data#free-memory) | Renvoie une chaîne indiquant le nombre de mots de 32 bits de mémoire dynamique disponibles. |

## MES BLOCS

|  | [Plus de détails et d'exemples](/fr/reference_manual/myblocks/) |
| --- | --- |
| [![](/fr/reference_manual/myblocks/addcommand.png)](/fr/reference_manual/myblocks#add-a-command-block) | **[Bouton]** Crée un bloc d'instruction défini par l'utilisateur (fonction). |
| [![](/fr/reference_manual/myblocks/addrep.png)](/fr/reference_manual/myblocks#add-a-reporter-block) | **[Bouton]** Crée un bloc rapporteur défini par l'utilisateur (fonction). |

> Les catégories de blocs sont codées par couleur pour faciliter leur identification. Les blocs des sections marquées **Avancé** ne sont visibles que lorsque l'option « **Afficher les blocs avancés** » a été sélectionnée.
{.is-info}
