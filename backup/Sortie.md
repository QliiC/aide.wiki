# Sortie

![menu_output_70p.png](images/menu_output_70p.png)

## allumer la LED

### Description

![set_user_led.png](images/set_user_led.png)

Allume ou éteint la DEL centrale de la première rangée de l'affichage (or une DEL simulée sur les cartes dotées d'un écran TFT). L'interrupteur booléen situé à l'extrémité droite peut être vrai (*true*, en vert) ou faux (*false*, en rouge). S'il est vrai, la DEL s'allume, et s'il est faux, la DEL s'éteint.

### Exemple

![set_user_led_example.png](images/set_user_led_example.png)

La DEL de l'utilisateur est allumée et éteinte à des intervalles d'une seconde dans une boucle infinie.

[Télécharger l'exemple](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20350%2082%20%7B%0AwhenStarted%0Aforever%20%7B%0A%20%20setUserLED%20true%0A%20%20waitMillis%201000%0A%20%20setUserLED%20false%0A%20%20waitMillis%201000%0A%7D%0A%7D%0A%0A)

## dire

### Description

![say.png](images/say.png)

Affiche une bulle d'information contenant la valeur saisie dans le champ. 

Ce bloc peut être utilisé pour afficher n'importe quel type de données pris en charge par MicroBlocks. En plus de saisir directement des valeurs dans le champ, vous pouvez également y placer un bloc de variable. Si vous souhaitez afficher plusieurs données, cliquez simplement sur le triangle blanc pour ouvrir des champs supplémentaires. 

C'est l'un des principaux moyens d'aider au débogage du code.

### Exemple

![say_example.png](images/say_example.png)

Le résultat de la variable `nombre` multipliée par 2 est affiché à l'aide du bloc **dire**.

[Télécharger l'exemple](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20377%20102%20%7B%0AwhenStarted%0Anombre%20%3D%20100%0AsayIt%20%27Le%20r%C3%A9sultat%20est%27%20%28nombre%20%2A%202%29%0A%7D%0A%0A)

## graphique

### Description

![graph.png](images/graph.png)

Affiche sous forme de graphique la valeur saisie dans le panneau d'affichage des graphiques. Tout type de données peut être tracé : nombres, valeurs de broches numériques et analogiques, sorties de capteurs, etc. Si plusieurs champs de données doivent être tracés, cliquez sur le triangle blanc pour ajouter des champs supplémentaires. Jusqu'à six valeurs simultanées peuvent être tracées avec des couleurs différentes.

> **REMARQUE :** Le tracé graphique n'est pris en charge que dans l'IDE. Par conséquent, il n'est possible de tracer un graphique que lorsque la carte est connectée à l'ordinateur. Si vous tentez de tracer un graphique alors que la carte n'est pas connectée au PC, le message "Board not connected" (Carte non connectée) s'affichera.

### Exemple

![graph_example.png](images/graph_example.png)

Le bloc **tracer** affiche un graphique de nombres aléatoires de 1 à 10 tracés en continu. L'axe Y du graphique a été ajusté en position basse à l'aide du menu des options du graphique.

[Télécharger l'exemple](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20367%2070%20%7B%0AwhenStarted%0Aforever%20%7B%0A%20%20nombre%20%3D%20%28random%201%20100%29%0A%20%20graphIt%20nombre%0A%7D%0A%7D%0A%0A)

### Panneau du graphique

![graphing_display_panel.png](images/graphing_display_panel.png)

Comme mentionné ci-dessus, le panneau de données graphiques affiche les valeurs utilisées avec le bloc **tracer**. L'axe Y du panneau peut être mis à l'échelle à l'aide des commandes de zoom, et l'axe X défile latéralement au fur et à mesure que d'autres données sont tracées.

La fenêtre d'affichage du graphique peut être redimensionnée à l'aide de la commande située dans le coin inférieur droit de la fenêtre. La fenêtre elle-même peut être positionnée n'importe où sur la surface de l'IDE.

Après l'enregistrement de données, la fenêtre d'affichage du graphique peut être fermée et rouverte, si nécessaire, sans perte de données ou de l'image affichée. De plus, il est possible de déconnecter et de reconnecter la carte utilisée sans perdre les données du graphique.

### Options du panneau de graphique

![graph_options.png](images/graph_options.png)

Diverses options relatives au graphique peuvent être contrôlées via le menu des options du graphique. Il s'affiche lorsque vous effectuez un clic droit sur le panneau du graphique.

Le menu des options du graphique permet de contrôler l'affichage des axes, d'importer/exporter des données et de définir le taux d'échantillonnage des données.

* **augmenter la plage (*increase range*)** : Réduit le zoom de la zone d'affichage du graphique, montrant moins de détails mais une plus grande étendue du graphique.

* **réduire la plage (*decrease range*)** : Agrandit le zoom de la zone d'affichage du graphique, montrant plus de détails mais une moins grande étendue du graphique.

* **zéro en bas (*zero at bottom*)** : Place le point d'origine de l'axe Y au bas de la zone d'affichage du graphique.

* **exporter les données vers un fichier CSV (*export data to csv file*)** : Permet de sauvegarder les données du graphique au format CSV. Le fichier est enregistré sur le PC sur lequel MicroBlocks s'exécute. Seules les 10 000 dernières valeurs sont exportées.

* **importer des données à partir d'un fichier CSV (*import data from csv file*)** : Permet de charger des données CSV depuis le PC sur lequel MicroBlocks s'exécute. Les données importées sont tracées et affichées dans le panneau. Seules 10 000 valeurs seront importées.

* **copier les données du graphique dans le presse-papiers (*copy graph data to clipboard*) \[fonction avancée\]** : Les données utilisées avec le bloc de graphique sont copiées dans le presse-papiers. Seules les 10 000 dernières valeurs sont copiées.

* **définir le délai série (*set serial delay*) \[fonction avancée\]** : Définit le taux d'échantillonnage des données entre 1 et 25 ms. Des nombres plus bas entraînent des taux d'échantillonnage plus élevés.

## effacer le graphique

### Description

![clear_graph.png](images/clear_graph.png)

Supprime toutes les données du graphique et efface la fenêtre du graphique.

### Exemple

![clear_graph_example.png](images/clear_graph_example.png)

[Télécharger l'exemple](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20369%2041%20%7B%0AwhenStarted%0Aforever%20%7B%0A%20%20repeat%20100%20%7B%0A%20%20%20%20nombre%20%3D%200%0A%20%20%20%20graphIt%20%280%20%2B%20%28random%201%2050%29%29%20%2850%20%2B%20%28random%201%2050%29%29%20%28100%20%2B%20%28random%201%2050%29%29%0A%20%20%7D%0A%20%20%27%5Bmisc%3AclearGraph%5D%27%0A%20%20waitMillis%201000%0A%7D%0A%7D%0A%0A)