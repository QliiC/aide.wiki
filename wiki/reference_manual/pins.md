---
title: Broches
description: 
published: true
date: 2026-12-01T00:49:26.644Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:52:06.201Z
---
# Broches {.tabset}

| ![](/images/fr/reference_manual/menus/menu_pins_70p.png) | [![](/images/fr/reference_manual/pins/readdig_50p.png)](/fr/reference_manual/pins#read-digital-pin) [![](/images/fr/reference_manual/pins/readana_50p.png)](/fr/reference_manual/pins#read-analog-pin) [![](/images/fr/reference_manual/pins/setdig_50p.png)](/fr/reference_manual/pins#set-digital-pin)<br>[![](/images/fr/reference_manual/pins/setpin_50p.png)](/fr/reference_manual/pins#set-pin) [![](/images/fr/reference_manual/pins/analogpins_50p.png)](/fr/reference_manual/pins#analog-pins) [![](/images/fr/reference_manual/pins/digitalpins_50p.png)](/fr/reference_manual/pins#digital-pins) |
| --- | --- |

## read digital pin {.tabset}

### Description

![](/images/fr/reference_manual/pins/readdig.png)  
 Renvoie la valeur de la broche numérique spécifiée sur le microcontrôleur sous forme de booléen (`true` ou `false`). Un paramètre de résistance de tirage (pullup) `true`/`false` est accessible en cliquant sur le triangle blanc à l'extrémité droite. Le réglage `pullup` force le signal à l'état haut en cas de tensions fluctuantes sur la broche.

### Exemple

La broche numérique 0 est lue en continu et les résultats sont affichés et tracés sous forme de graphique. La résistance de tirage (`pullup`) est activée, ce qui signifie que l'état normal de la ligne est Haut (`High`).

![](/images/fr/reference_manual/pins/code_readdig.png) ![](/images/fr/reference_manual/pins/graph_readdig.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_readdig.ubp)

## read analog pin {.tabset}

### Description

![](/images/fr/reference_manual/pins/readana.png)  
 Renvoie la valeur de la broche analogique spécifiée sur le microcontrôleur sous forme d'un nombre compris entre 0 et 1023. Un paramètre de résistance de tirage (pullup) `true`/`false` est accessible en cliquant sur le triangle blanc à l'extrémité droite. Le réglage `pullup` force le signal à l'état haut en cas de tensions fluctuantes sur la broche.

### Exemple

La broche analogique 0 est lue en continu et les résultats sont affichés et tracés sous forme de graphique. La broche 0 n'est connectée à rien pendant le test. La résistance de tirage (`pullup`) n'est PAS activée, ce qui signifie que l'état du signal sur la ligne fluctue constamment, comme on peut le voir sur le graphique.

![](/images/fr/reference_manual/pins/code_readana.png) ![code_readana2.png](/images/fr/reference_manual/pins/graph_readana.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_readana.ubp)

## set digital pin {.tabset}

### Description

![](/images/fr/reference_manual/pins/setdig.png)  
 Définit l'état de la broche numérique spécifiée à `true` ou `false`. Sur une carte fonctionnant en 3,3 V, un état haut appliquera 3,3 V et un état bas appliquera 0 V sur la broche.

### Exemple

Deux boucles sont programmées. Celle de gauche fait basculer la broche 0 trois fois entre les états haut et bas. Comme lire l'état d'une broche pendant qu'elle est modifiée pourrait affecter son état, la broche 0 est reliée à la broche 2 par un simple câble. Dans la boucle de droite, la broche 2 est lue (elle doit refléter les mêmes valeurs que la broche 0) et tracée sur le graphique. Le graphique montre la broche 0 basculant trois fois.

![](/images/fr/reference_manual/pins/code_setdig.png) ![](/images/fr/reference_manual/pins/graph_setdig.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_setdig.ubp)

## set pin (analog) {.tabset}

### Description

![](/images/fr/reference_manual/pins/setpin.png)  
 Génère un signal de modulation de largeur d'impulsion (PWM) sur la broche donnée qui approxime un niveau de puissance de 0 à 1023. Le PWM fonctionne en allumant et en éteignant la broche rapidement. La puissance est contrôlée en faisant varier le **rapport cyclique** (*duty cycle*) : le pourcentage du temps pendant chaque cycle durant lequel la broche est allumée. Une valeur de 0 signifie que la broche est éteinte, tandis qu'une valeur de 1023 signifie la pleine puissance (c'est-à-dire que la broche est allumée 100 % du temps). Une valeur de 512 donne un rapport cyclique de 50 % ; la broche est allumée la moitié du temps et éteinte l'autre moitié. Le PWM peut être utilisé pour contrôler la luminosité d'une LED ou la vitesse d'un moteur.

Certaines cartes disposent d'une ou deux broches équipées de convertisseurs numérique-analogique (DAC). Lorsque ce bloc est utilisé avec ces broches, la broche délivre une tension continue stable au lieu d'un signal PWM. Une valeur de zéro correspond à 0 volt, une valeur de 1023 correspond à la tension d'alimentation complète (3,3 V ou 5 V), et 512 correspond à la moitié de la tension maximale.

### Exemple

Le programme lit la broche analogique 2 dans une boucle continue et définit la broche analogique 0 sur la valeur lue. C'est un exemple typique d'un moteur contrôlé par un potentiomètre, comme illustré sur l'image.

Remarque : cette simulation est simplifiée pour plus de clarté. Les vrais moteurs nécessitent plus de puissance que ce que la broche de sortie d'un microcontrôleur peut fournir. Ainsi, dans les applications pratiques avec moteur, le signal PWM du microcontrôleur est connecté à un transistor ou à un circuit de commande de moteur qui alimente le moteur.

Pour voir une vidéo de l'exemple en fonctionnement, consultez l'onglet Vidéo.

| ![](/images/fr/reference_manual/pins/code_setpin_50p.png) | ![](/images/fr/reference_manual/pins/demo_setpin.png) |
| --- | --- |

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_setpin.ubp)

### Vidéo

<video controls>
  <source type="video/mp4" src="/images/fr/reference_manual/pins/microbit_pwmloop.mp4">
</video>

## analog pins {.tabset}

### Description

![](/images/fr/reference_manual/pins/analogpins.png)  
 Renvoie le nombre de broches analogiques présentes sur le microcontrôleur connecté.

### Exemple

Le programme affiche le type de carte connectée ainsi que le type et le nombre de broches qu'elle prend en charge.

![](/images/fr/reference_manual/pins/code_pincounts.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_pincounts.ubp)

## digital pins {.tabset}

### Description

![](/images/fr/reference_manual/pins/digitalpins.png)  
 Renvoie le nombre de broches numériques présentes sur le microcontrôleur connecté.

### Exemple

Voir l'exemple **analog pins** ci-dessus.
