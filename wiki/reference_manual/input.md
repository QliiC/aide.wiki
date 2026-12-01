---
title: Entrée
description: 
published: true
date: 2026-12-01T00:47:57.040Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:50:12.013Z
---
# Entrée {.tabset}

| ![](/images/fr/reference_manual/menus/menu_input_70p.png) | [![](/images/fr/reference_manual/input/buttona_50p.png)](/fr/reference_manual/input#button-a) [![](/images/fr/reference_manual/input/buttonb_50p.png)](/fr/reference_manual/input#button-b) [![](/images/fr/reference_manual/input/timer_50p.png)](/fr/reference_manual/input#timer)<br>[![](/images/fr/reference_manual/input/resettimer_50p.png)](/fr/reference_manual/input#reset-timer) [![](/images/fr/reference_manual/input/seconds_50p.png)](/fr/reference_manual/input#seconds) [![](/images/fr/reference_manual/input/millis_50p.png)](/fr/reference_manual/input#milliseconds)<br>[![](/images/fr/reference_manual/input/micros_50p.png)](/fr/reference_manual/input#microseconds) [![](/images/fr/reference_manual/input/boardtype_50p.png)](/fr/reference_manual/input#board-type)<br>[![](/images/fr/reference_manual/input/connected2ide_50p.png)](/fr/reference_manual/input#connected-to-ide) [![](/images/fr/reference_manual/input/version_50p.png)](/fr/reference_manual/input#version) [![](/images/fr/reference_manual/input/bleid_50p.png)](/fr/reference_manual/input#ble-id)<br>[![](/images/fr/reference_manual/input/millissince_50p.png)](/fr/reference_manual/input#milliseconds-since) [![](/images/fr/reference_manual/input/microssince_50p.png)](/fr/reference_manual/input#microseconds-since) |
| --- | --- |

## button A {.tabset}

### Description

![buttona.png](/images/fr/reference_manual/input/buttona.png)  
 Renvoie l'état du bouton A sur le microcontrôleur sous forme de valeur vraie (true) ou fausse (false).

### Exemple

L'état du bouton A est vérifié dans un bloc IF, et un message texte est affiché. Si le bouton A est pressé, « A pressed » est affiché, sinon « A not pressed ».

![](/images/fr/reference_manual/input/code_buttona.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_buttons.ubp)

## button B {.tabset}

### Description

![](/images/fr/reference_manual/input/buttonb.png)  
 Renvoie l'état du bouton B sur le microcontrôleur sous forme de valeur vraie (true) ou fausse (false).

### Exemple

Voir l'exemple du bouton A ci-dessus.

## timer {.tabset}

### Description

![](/images/fr/reference_manual/input/timer.png)  
 Renvoie le nombre de millisecondes écoulées depuis que le microcontrôleur a été connecté au port USB (à partir de 0 ms).  
 Le chronomètre s'incrémente quel que soit l'état de démarrage ou d'arrêt du programme. Pour obtenir un point de départ à zéro, utilisez le bloc **reset timer**.

### Exemple

Le chronomètre du programme est réinitialisé. Ensuite, le programme affiche la valeur du chronomètre après un certain temps d'attente.  
 ![](/images/fr/reference_manual/input/code_timer.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_timer.ubp)

## reset timer {.tabset}

### Description

![](/images/fr/reference_manual/input/resettimer.png)  
 Réinitialise le chronomètre du programme à zéro.

### Exemple

Voir l'exemple de timer ci-dessus.

## seconds {.tabset}

### Description

![](/images/fr/reference_manual/input/seconds.png)  
 Renvoie le nombre de secondes écoulées depuis la mise sous tension ou la réinitialisation de l'appareil.  
 Les secondes s'incrémentent quel que soit l'état de démarrage ou d'arrêt du programme. Pour obtenir une durée, enregistrez la valeur de départ et soustrayez-la de la valeur de fin.  
 L'horloge revient à zéro lorsqu'elle atteint 1073741823 (2^30), soit environ 298 261 heures, 37 minutes et 3 secondes.

### Exemple

Le programme calcule la durée de 1 000 000 d'additions à l'aide des blocs timer, seconds, milliseconds et microseconds.

![](/images/fr/reference_manual/input/code_secsmillismicros.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_secsmillismicros.ubp)

## milliseconds {.tabset}

### Description

![](/images/fr/reference_manual/input/millis.png)  
 Renvoie le nombre de millisecondes écoulées depuis la mise sous tension ou la réinitialisation de l'appareil.  
 Les millisecondes s'incrémentent quel que soit l'état de démarrage ou d'arrêt du programme. Pour obtenir une durée, enregistrez la valeur de départ et soustrayez-la de la valeur de fin.  
 L'horloge revient à zéro lorsqu'elle atteint 1073741823 (2^30), soit environ 17 896 minutes et 18,2 secondes.

### Exemple

Le programme calcule la durée de 1 000 000 d'additions à l'aide des blocs timer, seconds, milliseconds et microseconds.

![](/images/fr/reference_manual/input/code_secsmillismicros.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_secsmillismicros.ubp)

## microseconds {.tabset}

### Description

![](/images/fr/reference_manual/input/micros.png)  
 Renvoie le nombre de microsecondes écoulées depuis la mise sous tension ou la réinitialisation de l'appareil.  
 Les microsecondes s'incrémentent quel que soit l'état de démarrage ou d'arrêt du programme. Pour obtenir une durée, enregistrez la valeur de départ et soustrayez-la de la valeur de fin.  
 L'horloge revient à zéro lorsqu'elle atteint 1073741823, soit environ 17 minutes et 53 secondes.

### Exemple

Le programme calcule la durée de 1 000 000 d'additions à l'aide des blocs timer, seconds, milliseconds et microseconds.

![](/images/fr/reference_manual/input/code_secsmillismicros.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_secsmillismicros.ubp)

## board type {.tabset}

### Description

![](/images/fr/reference_manual/input/boardtype.png)  
 Renvoie le type de microcontrôleur connecté au port USB.

### Types de cartes

Types de cartes pris en charge à la date du :  
 Version actuelle : 2.0.39  
 Publiée le 26 janvier 2025.

![](/images/fr/reference_manual/input/boardtypes.png)

### Exemple

Le programme affiche le type de microcontrôleur sur lequel il s'exécute.

![](/images/fr/reference_manual/input/code_boardtype.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_boardtype.ubp)

## Connected to IDE {.tabset}

### Description

![](/images/fr/reference_manual/input/connected2ide.png)  
 Renvoie TRUE/FALSE selon que le microcontrôleur est connecté à l'IDE ou non.

### Exemple

![](/images/fr/reference_manual/input/code_connected2ide.png)

## version {.tabset}

### Description

![](/images/fr/reference_manual/input/version.png)  
 Renvoie la version du micrologiciel (firmware) chargée sur le microcontrôleur.

### Exemple

![](/images/fr/reference_manual/input/code_version.png)

## BLE Id {.tabset}

### Description

![](/images/fr/reference_manual/input/bleid.png)  
 Pour les microcontrôleurs qui prennent en charge le BLE, renvoie le code à 3 lettres utilisé comme identifiant BLE (BLE-id). Ce code permet de différencier les différents microcontrôleurs compatibles BLE utilisés dans les projets, et est attribué automatiquement par MicroBlocks. Il apparaît lors de l'analyse des ports de connexion du PC et sert de nom BLE pour l'appareil.

### Exemple

![](/images/fr/reference_manual/input/code_bleid.png)

## milliseconds since {.tabset}

### Description

![](/images/fr/reference_manual/input/millissince.png)  
 Renvoie le nombre de millisecondes écoulées depuis l'instant de départ donné (en millisecondes).  
 Le paramètre optionnel **end time** permet de calculer la différence de temps entre deux instants.

### Exemple

![](/images/fr/reference_manual/input/code_millissince.png)

## microseconds since {.tabset}

### Description

![](/images/fr/reference_manual/input/microssince.png)  
 Renvoie le nombre de microsecondes écoulées depuis l'instant de départ donné (en microsecondes).  
 Le paramètre optionnel **end time** permet de calculer la différence de temps entre deux instants.

### Exemple

![](/images/fr/reference_manual/input/code_microssince.png)

**Remarque :** La différence de temps affichée est légèrement supérieure à la valeur réelle de 1000 microsecondes, en raison du temps de traitement nécessaire au bloc **say**.
