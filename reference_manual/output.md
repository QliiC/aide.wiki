---
title: Sortie (Output)
description: 
published: true
date: 2026-11-29T19:34:30.390Z
tags: 
editor: markdown
dateCreated: 2020-12-17T16:56:21.618Z
---
# Sortie (Output) {.tabset}

| ![](/reference_manual/menus/menu_output_70p.png) | [![](/reference_manual/output/setuserled_50p.png)](/fr/reference_manual/output#set-user-led) [![](/reference_manual/output/say_50p.png)](/fr/reference_manual/output#say) [![](/reference_manual/output/graph_50p.png)](/fr/reference_manual/output#graph) [![](/reference_manual/output/cleargraph_50p.png)](/fr/reference_manual/output#clear-graph) |
| --- | --- |

## set user LED {.tabset}

### Description

![](/reference_manual/output/setuserled.png)  
 Allume ou éteint la LED centrale de la première ligne de l'affichage (ou une LED simulée sur les cartes équipées d'écrans TFT). L'interrupteur booléen sur le bord droit peut être réglé sur vrai (vert) ou faux (rouge). S'il est sur vrai, la LED sera allumée (ON), et s'il est sur faux, la LED sera éteinte (OFF).

### Exemple

La LED utilisateur est allumée et éteinte à intervalles d'une seconde dans une boucle infinie.

![](/reference_manual/output/code_setuserled_50p.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_setuserled.ubp)

## say {.tabset}

### Description

![](/reference_manual/output/say.png)  
 Affiche une bulle contenant la valeur saisie dans le champ. Il peut être utilisé pour afficher tout type de données supporté par MicroBlocks. En plus de saisir directement des valeurs dans le champ, vous pouvez y placer un bloc rapporteur de variable. Si vous souhaitez afficher plus d'une donnée, cliquez simplement sur le triangle blanc pour ouvrir des champs supplémentaires. C'est l'un des principaux moyens pour faciliter le dépannage du code écrit.

### Exemple

Le résultat de la variable **num** multipliée par 2 est affiché avec le bloc SAY.

![](/reference_manual/output/code_say_50p.png)

## graph {.tabset}

### Description

![](/reference_manual/output/graph.png)  
 Affiche sous forme de graphique la valeur saisie, dans le panneau d'affichage graphique. Tout type de données peut être représenté graphiquement : nombres, valeurs des broches numériques et analogiques, sorties de capteurs, etc. Si vous souhaitez représenter plusieurs champs de données, cliquez sur le triangle blanc pour ajouter des champs. Jusqu'à six valeurs simultanées peuvent être représentées avec des couleurs différentes.

REMARQUE : la représentation graphique n'est supportée que dans l'IDE. Par conséquent, il n'est possible d'afficher un graphique que lorsque le microcontrôleur est connecté à l'ordinateur. Tenter d'utiliser ce bloc sans être connecté au PC affichera le message "Board not connected".

### Exemple

Le bloc graph affiche un graphique de nombres aléatoires entre 1 et 10 tracés en continu. L'axe Y du graphique a été ajusté en position basse via le menu des options du graphique.

![](/reference_manual/output/code_graph.png) ![](/reference_manual/output/code_graph2.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_graph.ubp)

### Panneau Graphique

![](/reference_manual/output/graphpanel.png)  
 Comme mentionné ci-dessus, le panneau de données graphiques affiche les valeurs utilisées avec le bloc graph. L'axe Y du panneau peut être mis à l'échelle à l'aide des commandes de zoom, et l'axe X défilera latéralement à mesure que de nouvelles données sont ajoutées.

La fenêtre d'affichage graphique peut être redimensionnée avec la commande située dans le coin inférieur droit de la fenêtre. La fenêtre elle-même peut être positionnée n'importe où sur la surface de l'IDE.

Après l'enregistrement de données, la fenêtre graphique peut être fermée et rouverte si nécessaire, sans perte de données ou de l'image affichée. Il est également possible de déconnecter et reconnecter la carte en cours d'utilisation sans perdre les données du graphique.

Diverses options liées au graphique peuvent être contrôlées via le menu d'options, accessible par un clic droit sur le panneau graphique.

### Options du panneau graphique

![](/reference_manual/output/graphmenu.png)  
 Le menu d'options du graphique permet de contrôler l'affichage des axes, l'import/export de données, ainsi que le réglage du taux d'échantillonnage des données.

**increase range (augmenter la plage)**  
 Dézoome la zone d'affichage du graphique, montrant moins de détails mais une plus grande étendue du graphique.

**decrease range (diminuer la plage)**  
 Zoome sur la zone d'affichage du graphique, montrant plus de détails mais une étendue plus réduite du graphique.

**zero at bottom (zéro en bas)**  
 Place le point d'origine de l'axe Y en bas de la zone d'affichage du graphique.

**export data to csv file (exporter les données vers un fichier csv)**  
 Permet d'enregistrer les données du graphique au format CSV. Le fichier est sauvegardé sur le PC sur lequel MicroBlocks est exécuté. Seules les 10 000 dernières valeurs sont exportées.

**import data from csv file (importer les données d'un fichier csv)**  
 Permet de charger des données CSV depuis le PC sur lequel MicroBlocks est exécuté. Les données importées sont représentées graphiquement dans le panneau. Seules 10 000 valeurs seront importées.

**copy graph data to clipboard (copier les données du graphique dans le presse-papier) (fonction avancée)**  
 Les données utilisées avec le bloc graph sont copiées dans le presse-papier. Seules les 10 000 dernières valeurs sont copiées.

**set serial delay (définir le délai série) (fonction avancée)**  
 Règle le taux d'échantillonnage des données entre 1 et 25 ms. Des nombres plus faibles entraînent des taux d'échantillonnage plus élevés.

## clear graph {.tabset}

### Description

![](/reference_manual/output/cleargraph.png)  
 Supprime toutes les données du graphique et vide la fenêtre graphique.
