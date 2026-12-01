---
title: Guide des cartes
description: Sélection de cartes à microcontrôleur compatibles avec MicroBlocks
published: true
date: 2026-12-01T00:54:29.284Z
tags: 
editor: markdown
dateCreated: 2021-02-24T00:08:41.623Z
---
MicroBlocks fonctionne sur plus de quatre-vingts cartes à microcontrôleur (et ce nombre ne cesse d'augmenter !). La prise en charge de ces cartes se répartit en trois catégories : des cartes sélectionnées pour l'éducation dont le micrologiciel (firmware) est intégré à l'éditeur MicroBlocks, des cartes dont le micrologiciel (firmware) peut être installé facilement depuis le site web de MicroBlocks, et des cartes destinées aux utilisateurs avancés prêts à compiler eux-mêmes le micrologiciel (firmware).

Des informations techniques supplémentaires sur de nombreuses cartes (par exemple, les broches à usage spécifique) sont disponibles [ici](/fr/boards/pinouts).

# Cartes pour l'éducation (intégrées)

Le micrologiciel (firmware) MicroBlocks pour ces cartes est intégré et peut être installé directement depuis l'éditeur MicroBlocks.

Ces cartes sont conçues pour les débutants n'ayant aucune expérience préalable des microcontrôleurs et sont largement utilisées dans les écoles et les fablabs du monde entier. Le micrologiciel (firmware) MicroBlocks pour ces cartes est entièrement pris en charge et régulièrement testé par l'équipe MicroBlocks.

Un micrologiciel (firmware) MicroBlocks précompilé pour plusieurs autres cartes éducatives est également disponible au téléchargement.

## BBC micro:bit (18 $)

[micro:bit](http://microbit.org)

![](/images/fr/boards/microbit.png) ![](/images/fr/boards/microbitv2.png)

La carte micro:bit est l'une des cartes à microcontrôleur les plus populaires pour l'éducation. Plus de cinq millions de cartes micro:bit ont été distribuées dans plus de soixante pays ([ACM 2020](https://cacm.acm.org/magazines/2020/3/243028-the-bbc-microbit-from-the-u-k-to-the-world/fulltext)) et la [micro:bit Educational Foundation](https://microbit.org/about/) indiquait que plus de vingt millions d'élèves avaient utilisé des micro:bit en 2019. Ce nombre est encore plus élevé aujourd'hui.

La carte micro:bit dispose d'un riche ensemble de fonctionnalités, notamment deux boutons, une matrice de LED 5x5 capable d'afficher des graphiques et du texte, une radio prenant en charge la messagerie pair-à-pair, ainsi que des capteurs de lumière, de mouvement et de température. Elle possède également un connecteur latéral permettant de brancher des périphériques supplémentaires si nécessaire, mais l'ajout de composants n'est pas indispensable. Les nombreuses fonctionnalités intégrées de la micro:bit permettent aux débutants de réaliser immédiatement des projets intéressants sans câblage. Cette simplicité permet à la micro:bit d'être utilisée aussi bien par des élèves du primaire (CE2-CM2) que par des adolescents et des adultes. La micro:bit offre un [seuil d'entrée bas et un plafond élevé](http://www.wismath.org/Resources/Documents/Annual%20Conference/210JMetke-Low%20Floor%20High%20Ceiling%20Handouts.pdf).

MicroBlocks prend en charge à la fois la micro:bit d'origine et la nouvelle micro:bit v2, qui ajoute un haut-parleur, un microphone, un capteur tactile et d'autres améliorations au modèle initial.

**Remarque : la micro:bit v1 ne prend pas en charge le Bluetooth Low Energy. En raison de limitations de mémoire, certains logiciels qui fonctionnent sur la micro:bit v2 peuvent ne pas fonctionner sur la micro:bit v1.**

## Calliope mini (50 $)

[Calliope mini](https://calliope.cc/en/calliope-mini/features)

![](/images/fr/boards/calliope.png)

![](/images/fr/boards/calliopev3.png)

La Calliope mini est une variante allemande de la micro:bit, avec quelques modifications et extensions. Le changement le plus évident est la forme de la carte, optimisée pour une utilisation avec des pinces crocodiles. La Calliope mini dispose également d'un haut-parleur intégré, d'un microphone et d'une LED RGB. Bien qu'elle ne possède pas le connecteur latéral de la micro:bit, elle dispose de deux connecteurs Grove pour brancher des composants supplémentaires.

Aux États-Unis, la Calliope mini est disponible chez [Adafruit](https://www.adafruit.com/product/4071).

MicroBlocks prend en charge à la fois la Calliope mini d'origine (v1 et v1.3) et la Calliope mini V3.

**Remarque : les Calliope mini v1 et v1.3 ne prennent pas en charge le Bluetooth Low Energy. En raison de limitations de mémoire, certains logiciels qui fonctionnent sur la Calliope mini V3 peuvent ne pas fonctionner sur les versions antérieures.**

## Citilab ED1 (38,50 € - 45,00 €)

[Citilab ED1](https://market.citilab.eu/ca/producte/placa-ed1/)

![](/images/fr/boards/ed1.png)

La carte ED1 et le [kit robotique](https://market.citilab.eu/ca/producte/kit-robotica-ed1/) associé ont été développés par le Citilab Cornellà EduLab spécifiquement pour l'enseignement primaire et secondaire. EduLab a animé des ateliers pour des milliers d'écoliers utilisant MicroBlocks sur l'ED1.

Au cours des dernières années, la carte ED1 et son kit robotique ont traversé plusieurs cycles de conception et de test, et cela se voit. Leur robot utilise des moteurs pas à pas (le contrôleur moteur est intégré à la carte) pour plus de précision. Par conséquent, il peut tourner et se déplacer selon des valeurs exactes et, lorsqu'il entraîne un stylo, il est capable de tracer des figures géométriques avec précision.

L'ED1 dispose d'un écran couleur 128x128 pouvant afficher du texte et des graphiques. Il existe même une bibliothèque Logo Turtle pour celui-ci. L'écran peut simuler l'affichage LED 5x5 de la micro:bit, ce qui permet à l'ED1 d'exécuter des programmes micro:bit. La carte comprend un bon haut-parleur intégré, six boutons tactiles, des capteurs de mouvement, de lumière et de température, un récepteur IR et un ensemble de broches GPIO pour connecter des périphériques supplémentaires.

Enfin, l'ED1 prend en charge le WiFi. Grâce aux bibliothèques MicroBlocks, vous pouvez créer un serveur HTTP simple afin de contrôler l'ED1 à distance depuis un navigateur web ou depuis un programme [Snap!](https://snap.berkeley.edu/).

## CoCube

[CoCube](https://shop.innovadidactic.com/es/cocube/1711-cocube-robot.html) 90 € (environ 100 $-115 $)

![](/images/fr/boards/cocube.png)

Le CoCube est un minuscule « robot de table » conçu pour fonctionner dans le peu d'espace disponible sur un bureau, à côté de l'ordinateur de l'utilisateur. Il dispose d'un écran couleur, d'un buzzer, de deux boutons, d'une batterie rechargeable, d'une connexion sans fil et d'un port pour des accessoires tels qu'une pince.

Cependant, ce qui distingue **vraiment** le CoCube est un système de détection optique innovant qui lui permet de détecter sa position et son orientation lorsqu'il évolue sur des tapis spéciaux encodés optiquement. Cette fonctionnalité permet un positionnement absolu précis, idéal pour l'apprentissage des mathématiques (par exemple les coordonnées cartésiennes et les angles) ainsi que pour des activités ludiques multi-robots comme le football robotique.

Le CoCube est récemment devenu disponible à la vente dans l'UE et devrait être disponible aux États-Unis pour un peu plus de 100 $, selon les droits de douane.

[Site web de CoCube](https://cocuberobot.com/?lang=en)  
 [Wiki de CoCube](https://wiki.cocube.fun/en/)

## KidsIOT

[KidsIOT](https://kidsbits.cc/products/kidsbits-stem-electronic-building-blocks-development-board-for-esp32?VariantsId=10124) 16 $

![](/images/fr/boards/kidsiot.jpg)

La carte KidsIOT dispose de capacités sans fil, d'un écran OLED monochrome 128x64, de deux ports pour servomoteurs et de neuf prises pour des [modules externes](https://kidsbits.cc/collections/stem-sensors). Les modules à code couleur se connectent à l'aide de câbles modulaires fiables et faciles à utiliser. La prise en charge de la carte KidsIOT et de ses modules est assurée par la bibliothèque MicroBlocks **KidsIOT**.

[Tutoriel MicroBlocks pour KidsIOT](https://wiki.kidsbits.cc/projects/KD2124/en/latest/docs/MicroBlocksTutorial/MicroBlocks1.html)

## Foxbit

[Foxbit](https://www.keyestudio.com/products/keyestudio-foxbit-stem-education-esp32-development-board
