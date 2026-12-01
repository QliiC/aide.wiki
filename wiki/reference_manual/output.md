---
title: Sortie
description: 
published: true
date: 2026-12-01T00:49:17.230Z
tags: 
editor: markdown
dateCreated: 2020-12-17T16:56:21.618Z
---
# Sortie {.tabset}

| ![](/images/fr/reference_manual/menus/menu_output_70p.png) | [![](/images/fr/reference_manual/output/setuserled_50p.png)](/fr/reference_manual/output#set-user-led) [![](/images/fr/reference_manual/output/say_50p.png)](/fr/reference_manual/output#say) [![](/images/fr/reference_manual/output/graph_50p.png)](/fr/reference_manual/output#graph) [![](/images/fr/reference_manual/output/cleargraph_50p.png)](/fr/reference_manual/output#clear-graph) |
| --- | --- |

## set user LED {.tabset}

### Description

![](/images/fr/reference_manual/output/setuserled.png)  
Allume ou éteint la LED du milieu de la première rangée de l'afficheur (ou une LED simulée sur les cartes équipées d'écrans TFT). L'interrupteur booléen sur le bord droit peut être vrai (vert) ou faux (rouge). S'il est vrai, la LED sera allumée (ON), et s'il est faux, la LED sera éteinte (OFF).

### Exemple

La LED utilisateur est allumée et éteinte à intervalles d'une seconde dans une boucle infinie.

![](/images/fr/reference_manual/output/code_setuserled_50p.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_setuserled.ubp)

## say {.tabset}

### Description

![](/images/fr/reference_manual/output/say.png)  
Affiche une bulle contenant la valeur saisie dans le champ. Ce bloc peut être utilisé pour afficher n'importe quel type de données pris en charge par MicroBlocks. En plus de saisir directement des valeurs dans le champ, vous pouvez également y placer un bloc rapporteur de variable. Si vous souhaitez afficher plusieurs données, cliquez simplement sur le triangle blanc pour ouvrir des champs supplémentaires. C'est l'un des principaux moyens d'aider au dépannage du code écrit.

### Exemple

Le résultat de la variable **num** multipliée par 2 est affiché avec SAY.

![](/images/fr/reference_manual/output/code_say_50p.png)

## graph {.tabset}

### Description

![](/images/fr/reference_manual/output/graph.png)  
Trace la valeur saisie dans le panneau d'affichage du graphique de données. Tout type de données peut être tracé : nombres, valeurs de broches numériques et analogiques, sorties de capteurs, etc. Si plusieurs champs de données doivent être tracés, cliquez sur le triangle blanc pour obtenir des champs supplémentaires. Jusqu'à six valeurs simultanées peuvent être tracées avec des couleurs différentes.

REMARQUE : le tracé de graphique n'est pris en charge que dans l'IDE. Il n'est donc possible de tracer un graphique que lorsque le microcontrôleur est connecté à l'ordinateur. Tenter de tracer un graphique sans être connecté au PC entraînera l'affichage du message « Board not connected ».

### Exemple

Le bloc graph affiche un graphique de nombres aléatoires de 1 à 10 tracés en continu. L'axe y du graphique a été ajusté en position basse à l'aide du menu d'options du graphique.

![](/images/fr/reference_manual/output/code_graph.png) ![](/images/fr/reference_manual/output/code_graph2.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_graph.ubp)

### Panneau Graphique

![](/images/fr/reference_manual/output/graphpanel.png)  
Comme mentionné ci-dessus, le panneau de graphique de données affiche les valeurs utilisées avec le bloc graph. L'axe y du panneau peut être mis à l'échelle à l'aide des commandes de zoom, et l'axe x défilera latéralement à mesure que davantage de données sont tracées.

La fenêtre d'affichage du graphique peut être redimensionnée avec la poignée située dans le coin inférieur droit de la fenêtre du graphique. La fenêtre elle-même peut être positionnée n'importe où sur la surface de l'IDE.

Après l'enregistrement de données, la fenêtre d'affichage du graphique peut être fermée et rouverte, si nécessaire, sans perte de données ni de l'image affichée. De plus, il est possible de déconnecter et de reconnecter le microcontrôleur utilisé sans perdre les données du graphique.

Diverses options liées au graphique peuvent être contrôlées via le menu d'options du graphique. Il s'affiche lorsque vous faites un clic droit sur le panneau du graphique.

### Options du panneau Graphique

![](/images/fr/reference_manual/output/graphmenu.png)  
Le menu d'options du graphique permet de contrôler l'affichage des axes, ainsi que l'importation/exportation de données et le réglage de la fréquence d'échantillonnage des données.

**increase range**  
Effectue un zoom arrière sur la zone d'affichage du graphique, montrant moins de détails mais une plus grande étendue du graphique.

**decrease range**  
Effectue un zoom avant sur la zone d'affichage du graphique, montrant plus de détails mais une moindre étendue du graphique.

**zero at bottom**  
Place le point d'origine de l'axe y au bas de la zone d'affichage du graphique.

**export data to csv file**  
Permet d'enregistrer les données du graphique au format csv. Le fichier est enregistré sur le PC sur lequel MicroBlocks s'exécute. Seules les 10 000 dernières valeurs sont exportées.

**import data from csv file**  
Permet de charger des données csv depuis le PC sur lequel MicroBlocks s'exécute. Les données importées sont tracées et affichées dans le panneau du graphique. Seules 10 000 valeurs seront importées.

**copy graph data to clipboard (fonctionnalité avancée)**  
Les données utilisées avec le bloc graph sont copiées dans le presse-papiers. Seules les 10 000 dernières valeurs sont copiées.

**set serial delay (fonctionnalité avancée)**  
Définit la fréquence d'échantillonnage des données entre 1 et 25 ms. Des nombres plus petits entraînent des fréquences d'échantillonnage plus élevées.

## clear graph {.tabset}

### Description

![](/images/fr/reference_manual/output/cleargraph.png)  
Supprime toutes les données du graphique et efface la fenêtre du graphique.
