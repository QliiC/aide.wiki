---
title: Broches
description: 
published: true
date: 2026-11-29T19:45:48.651Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:52:06.201Z
---
# Broches {.tabset}

| ![](/reference_manual/menus/menu_pins_70p.png) | [![](/reference_manual/pins/readdig_50p.png)](/fr/reference_manual/pins#read-digital-pin) [![](/reference_manual/pins/readana_50p.png)](/fr/reference_manual/pins#read-analog-pin) [![](/reference_manual/pins/setdig_50p.png)](/fr/reference_manual/pins#set-digital-pin)<br>[![](/reference_manual/pins/setpin_50p.png)](/fr/reference_manual/pins#set-pin) [![](/reference_manual/pins/analogpins_50p.png)](/fr/reference_manual/pins#analog-pins) [![](/reference_manual/pins/digitalpins_50p.png)](/fr/reference_manual/pins#digital-pins) |
| --- | --- |

## read digital pin {.tabset}

### Description

![](/reference_manual/pins/readdig.png)  
Renvoie la valeur de la broche numérique spécifiée sur la carte sous forme de vrai (true) ou faux (false). Un réglage de pullup (résistance de tirage) vrai/faux est accessible en cliquant sur le triangle blanc à l'extrémité droite du bloc. Le réglage du pullup force le signal à l'état haut en cas de fluctuations de tension sur la broche.

### Exemple

La broche numérique 0 est lue en continu et les résultats sont affichés et tracés sous forme de graphique. Le pullup est activé, ce qui signifie que l'état normal de la ligne est Haut.

![](/reference_manual/pins/code_readdig.png) ![](/reference_manual/pins/graph_readdig.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_readdig.ubp)

## read analog pin {.tabset}

### Description

![](/reference_manual/pins/readana.png)  
Renvoie la valeur de la broche analogique spécifiée sur la carte sous forme d'un nombre compris entre 0 et 1023. Un réglage de pullup vrai/faux est accessible en cliquant sur le triangle blanc à l'extrémité droite du bloc. Le réglage du pullup force le signal à l'état haut en cas de fluctuations de tension sur la broche.

### Exemple

La broche analogique 0 est lue en continu et les résultats sont affichés et tracés sous forme de graphique. La broche 0 n'est connectée à rien pendant le test. Le pullup n'est PAS activé, ce qui signifie que l'état du signal de la ligne fluctue constamment, comme on peut le voir sur le graphique.

![](/reference_manual/pins/code_readana.png) ![code_readana2.png](/reference_manual/pins/graph_readana.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_readana.ubp)

## set digital pin {.tabset}

### Description

![](/reference_manual/pins/setdig.png)  
Définit l'état de la broche numérique spécifiée comme vrai (haut) ou faux (bas). Sur un appareil 3,3V, un réglage haut appliquera 3,3V et un réglage bas appliquera 0V sur la broche.

### Exemple

Deux boucles sont codées. Celle de gauche fait basculer la broche 0 trois fois entre les états haut et bas. Comme la lecture de l'état de la broche pendant qu'elle est modifiée pourrait affecter son état, la broche 0 est connectée à la broche 2 avec un simple câble. Dans la boucle de droite, la broche 2 est lue (elle devrait refléter les mêmes valeurs que la broche 0) et tracée sur un graphique. Le graphique montre la broche 0 basculant trois fois.

![](/reference_manual/pins/code_setdig.png) ![](/reference_manual/pins/graph_setdig.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_setdig.ubp)

## set pin (analog) {.tabset}

### Description

![](/reference_manual/pins/setpin.png)  
Génère un signal de modulation de largeur d'impulsion (PWM) sur la broche donnée, qui correspond à un niveau de puissance de 0 à 1023. Le PWM fonctionne en activant et désactivant la broche très rapidement. La puissance est contrôlée en faisant varier le **cycle de service** (duty cycle) : le pourcentage de temps pendant chaque cycle où la broche est active. Une valeur de 0 signifie que la broche est éteinte, tandis qu'une valeur de 1023 signifie une pleine puissance (c'est-à-dire que la broche est allumée 100 % du temps). Une valeur de 512 donne un cycle de service de 50 % ; la broche est allumée la moitié du temps et éteinte l'autre moitié. Le PWM peut être utilisé pour contrôler la luminosité d'une LED ou la vitesse d'un moteur.

Certaines cartes possèdent une ou deux broches équipées de convertisseurs numérique-analogique (DAC). Lorsque ce bloc est utilisé avec de telles broches, la broche délivre une tension stable au lieu d'un signal PWM. Une valeur de zéro signifie 0 volt, une valeur de 1023 signifie la pleine tension d'alimentation (3,3V ou 5V), et 512 correspond à la moitié de la tension totale.

### Exemple

Le programme lit la broche analogique 2 dans une boucle continue et définit la broche analogique 0 à la valeur lue. C'est un exemple typique d'un moteur contrôlé par un potentiomètre, comme le montre l'image.

Note : Cette simulation est simplifiée pour plus de clarté. Les moteurs réels nécessitent plus de puissance que ce qu'une broche de sortie de microcontrôleur peut fournir. Ainsi, dans les applications pratiques, le signal PWM du microcontrôleur est connecté à un transistor ou à une puce de contrôle de moteur qui pilote le moteur.

Pour voir une vidéo de l'exemple en cours d'exécution, consultez l'onglet vidéo.

| ![](/reference_manual/pins/code_setpin_50p.png) | ![](/reference_manual/pins/demo_setpin.png) |
| --- | --- |

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_setpin.ubp)

### Vidéo

<video controls>
  <source type="video/mp4" src="/reference_manual/pins/microbit_pwmloop.mp4">
</video>

## analog pins {.tabset}

### Description

![](/reference_manual/pins/analogpins.png)  
Renvoie le nombre de broches analogiques présentes sur la carte connectée.

### Exemple

Le programme affiche le type de l'appareil connecté ainsi que le type et le nombre de broches qu'il prend en charge.

![](/reference_manual/pins/code_pincounts.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_pincounts.ubp)

## digital pins {.tabset}

### Description

![](/reference_manual/pins/digitalpins.png)  
Renvoie le nombre de broches numériques présentes sur la carte connectée.

### Exemple

Voir l'exemple des **analog pins** ci-dessus.
