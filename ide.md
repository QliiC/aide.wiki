---
title: "Guide de l'utilisateur"
description: "Comment utiliser l'éditeur MicroBlocks"
published: true
date: 2026-11-29T19:55:01.761Z
tags: 
editor: markdown
dateCreated: 2021-01-11T07:44:04.325Z
---
# Vue d'ensemble

L'image ci-dessous montre les zones principales de l'éditeur MicroBlocks.

![](/ide_user_guide/menu_layout.png)

L'IDE est organisé en six zones principales :

- Catégories de blocs en haut à gauche
- Bibliothèques en bas à gauche
- Palette de blocs au centre
- Zone de scripts sur la droite
- Zone d'informations sur les blocs et d'aide en bas de l'écran
- Icônes de menu et de contrôle tout en haut

De plus, des commandes de redimensionnement des blocs sont placées en bas à droite de la zone de scripts de l'IDE.

## Catégories de blocs

Cette zone contient toutes les catégories de blocs utilisées pour programmer dans MicroBlocks. Elles sont regroupées en neuf groupes codés par couleur. Lorsque des catégories sont sélectionnées, les blocs correspondants sont listés dans la palette de blocs située juste à côté.

Pour une description détaillée de tous les blocs, veuillez consulter la [**Référence des blocs**](/fr/reference_manual).

## Liste des bibliothèques

Le contenu de cette zone reflète les différentes bibliothèques chargées en fonction des besoins des scripts utilisateur et des micro-appareils. Elle peut aller de totalement vide à assez remplie. Pour une description détaillée, voir la section Bibliothèques ci-dessous.

## Palette de blocs

À mesure que vous effectuez des sélections dans la zone des catégories de blocs, les blocs ayant ces fonctionnalités spécifiques sont listés dans cette zone. C'est à partir d'ici que les blocs sont glissés-déposés dans la zone de scripts pour écrire des programmes.

Si les blocs présents dans la zone de scripts doivent être supprimés, il suffit de les faire glisser dans cette zone. Une icône de corbeille est visible en bas de cette zone pour indiquer cette possibilité.

![](/ide_user_guide/icon_trashcan.png)

![](/ide_user_guide/icon_trashcan_onpalette.png)

Si une **définition de bloc personnalisé présente dans la zone de scripts est déplacée dans cette zone**, elle ne sera pas supprimée, mais masquée.

## Zone de scripts

Il s'agit de la surface principale de l'environnement MicroBlocks où se déroulent toutes les activités de codage. Les blocs sont glissés-déposés dans cette zone pour construire des scripts utilisateur et des blocs personnalisés (fonctions).

## Zone d'informations sur les blocs / Aide

Lorsque la souris survole les différents blocs et zones de l'IDE mis en évidence en jaune, cette zone affiche le type du bloc et une courte aide à son sujet, ainsi que la fonctionnalité des différentes zones. Des informations d'**aide** détaillées sur les blocs sont disponibles via le menu contextuel (clic droit) de chaque bloc.

## Commandes de taille des blocs

Ces trois commandes permettent de redimensionner les blocs vers le haut (+), vers le bas (-) ou de les définir à leur taille par défaut (=).

# Barre de menu

Située tout en haut de la zone d'affichage, elle affiche les icônes Langue, MicroBlocks (roue dentée) et Fichier. Le nom du projet s'affiche lorsqu'il est chargé. L'indicateur de synchronisation, les icônes de graphique et de connexion sont suivis des commandes Démarrer et Arrêter. Celles-ci sont décrites en détail ci-dessous.

La sélection du **mode avancé** dans le menu MicroBlocks (roue dentée) fait apparaître des blocs supplémentaires dans la palette. Cela active également des fonctionnalités et des options de menu supplémentaires nécessaires aux utilisateurs avancés.

L'image ci-dessous affiche les menus du **mode normal** et du **mode avancé** pour ces trois icônes réunis.

![](/ide_user_guide/menus_composite.png)

## Descriptions des menus

Les sections ci-dessous décrivent en détail tout le contenu et les fonctionnalités des menus.
Les trois premières icônes présentent des menus déroulants lorsqu'on clique dessus.

![](/ide_user_guide/menu_iconbar_first3.png)

## Langue
![](/ide_user_guide/icon_lang.png)

| ![](/ide_user_guide/menu_lang_zoom.png) | Cet élément de menu permet à l'utilisateur de sélectionner l'une des nombreuses langues dans lesquelles l'éditeur MicroBlocks est traduit. Une fois défini, tous les menus, messages et blocs de code seront présentés dans cette langue. |
| --- | --- |

## MicroBlocks ("roue dentée")
![](/ide_user_guide/icon_opts.png)

Dans le réglage normal, ce menu contrôle les éléments suivants :

![](/ide_user_guide/menu_opts_zoom.png)

### **about... (à propos...)**

Affiche des informations sur l'éditeur MicroBlocks et les versions du micrologiciel (Firmware) de la machine virtuelle pour le micro-appareil.

![](/ide_user_guide/menu_opts_about.png)

### update firmware on board (mettre à jour le micrologiciel sur la carte)

Cet élément permet à l'utilisateur de charger la dernière version du micrologiciel sur le micro-appareil connecté.

Selon les conditions, un menu de sélection de périphérique peut être présenté pour permettre à l'utilisateur de choisir.

![](/ide_user_guide/menu_opts_boardtypes.png)

Après la sélection, différents messages invitant à effectuer d'autres actions s'afficheront.

MicroBlocks prend en charge de nombreuses cartes microcontrôleurs. Voir la section [**Cartes**](/fr/boards) pour des informations détaillées.

Voici quelques exemples d'invites pour le périphérique Adafruit CLUE :

![](/ide_user_guide/menu_opts_updfw.png)

![](/ide_user_guide/menu_opts_updfw2.png)

![](/ide_user_guide/menu_opts_updfw3.png)

Pendant la mise à jour du micrologiciel, l'icône USB verte sera éteinte. Une fois la mise à jour terminée, la connectivité entre le micro-appareil et le port USB doit être rétablie. Voir la section USB.

> MicroBlocks prend en charge de nombreux périphériques, mais beaucoup ne figurent pas encore dans la liste des périphériques internes. Si votre périphérique n'est pas répertorié ici, consultez l'une des autres options de mise à jour du micrologiciel listées ci-dessous.
{.is-info}

### dark mode (mode sombre)

Permet à l'utilisateur de choisir entre les thèmes clair et sombre pour l'interface de l'IDE. Un exemple des deux est fourni ci-dessous.

![](/ide_user_guide/menu_opts_light.png) ![](/ide_user_guide/menu_opts_dark.png)

### advanced mode (mode avancé)

Lorsqu'il est sélectionné, les options avancées des menus ainsi que les blocs avancés dans les catégories de blocs sont activés.

Si le mode avancé est activé, l'élément de menu affichera une coche à côté de son nom.

## MicroBlocks ("roue dentée") Avancé
![](/ide_user_guide/icon_opts.png)

Dans le réglage du mode avancé, ce menu contrôle les éléments suivants :

![](/ide_user_guide/menu_optsadv_zoom.png)

### show program size on board (afficher la taille du programme sur la carte)

![](/ide_user_guide/programsizeonboard.jpg)

Affiche la quantité de mémoire occupée par le programme lorsqu'il est chargé sur la carte.
La carte doit être connectée à l'IDE et un programme doit être chargé dans l'IDE pour que cette option apparaisse dans les menus avancés.

Le code stocké est la mémoire persistante sur la carte qui contient votre programme. Cette commande compacte également le code stocké et imprime la quantité d'espace utilisé et disponible dans la console Javascript. Cela peut prendre quelques secondes.

Lorsqu'on travaille avec de gros programmes et bibliothèques, il est parfois utile de savoir combien d'espace est utilisé. Cela peut vous guider si vous souhaitez réduire votre programme pour diminuer le temps de chargement ou libérer de l'espace pour du code supplémentaire.

Le stockage de code est automatiquement compacté au fur et à mesure que vous travaillez, cette commande n'est donc nécessaire que si vous avez besoin de savoir combien d'espace votre programme consomme.

### show implementation blocks (afficher les blocs d'implémentation)

Lorsqu'il est sélectionné, les **variables** et les **blocs personnalisés** commençant par "_" (underscore) seront affichés dans la palette de blocs. Habituellement, ces éléments sont destinés à un usage avancé ou sont utilisés en interne par les scripts qui les définissent.

### autoload board libraries (chargement automatique des bibliothèques de la carte)

L'une des particularités de l'éditeur MicroBlocks est qu'il essaie toujours de simplifier les choses pour les utilisateurs. Comme chaque micro-appareil possède des caractéristiques, des fonctionnalités et des capacités différentes, MicroBlocks tente automatiquement de compléter les fonctionnalités de base en chargeant diverses bibliothèques.

Voici, par exemple, deux bibliothèques chargées pour l'appareil micro:bit :

![](/ide_user_guide/menu_opts_libautoload.png)

Lorsqu'il n'est pas sélectionné, cet élément désactive cette fonctionnalité ; il appartient alors à l'utilisateur de charger les bibliothèques requises.

### open VM folder on microblocks.fun (ouvrir le dossier VM sur microblocks.fun)

Cette option de menu affiche la page de téléchargement du micrologiciel de la VM sur la page web microblocks.fun.

![](/ide_user_guide/openvmfolder.jpg)

MicroBlocks prend en charge de nombreux périphériques, mais beaucoup ne figurent pas encore dans la liste des périphériques internes. N'importe lequel des fichiers de micrologiciel VM listés ici peut être récupéré et téléchargé sur le PC de l'utilisateur. De là, il peut être transféré vers le micro-appareil connecté par glisser-déposer, mettant ainsi à jour le micrologiciel de cet appareil.

### Install ESP firmware from URL (installer le micrologiciel ESP depuis une URL)

MicroBlocks prend en charge de nombreux périphériques ESP, mais beaucoup ne figurent pas encore dans la liste des périphériques pris en charge. Chaque fois que quelqu'un crée une VM personnalisée pour l'un d'entre eux et la stocke sur Internet, cette fonctionnalité peut être utilisée pour la récupérer et la charger sur l'appareil connecté.

![](/ide_user_guide/menu_opts_updfwurl.png)

Une fois l'URL saisie et OK cliqué, le micrologiciel sera téléchargé et installé sur l'appareil.

Une fois la mise à jour terminée, vous devrez peut-être rétablir la connectivité USB. Voir la section USB.

### Install ESP firmware from microblocks.fun (installer le micrologiciel ESP depuis microblocks.fun)

Le site web de MicroBlocks propose plusieurs VM précompilées pour divers micro-appareils. Celles-ci peuvent être téléchargées et installées à l'aide de cette option.

![](/ide_user_guide/menu_opts_updfwmbsite.png) ![](/ide_user_guide/espfwfromwebsite.jpg)

Un menu de sélection de VM pour les cartes ESP est présenté. Une fois la sélection effectuée, la mise à jour du micrologiciel démarre. Un affichage graphique informe de la progression.

Une fois la mise à jour terminée, vous devrez peut-être rétablir la connectivité USB. Voir la section USB.

### erase flash and update firmware on ESP board (effacer la mémoire flash et mettre à jour le micrologiciel sur la carte ESP)

Cette commande ne fonctionne que sur les cartes dotées de puces ESP8266 et ESP32 d'Espressif. Elle efface la mémoire flash de la carte, y compris le système de fichiers et tout programme MicroBlocks existant, puis charge le dernier micrologiciel.

Un menu de sélection de cartes ESP est présenté. Une fois la sélection effectuée, la mise à jour du micrologiciel démarre. Un affichage graphique informe de la progression.

![](/ide_user_guide/menu_opts_esp32types.png) ![](/ide_user_guide/espfwfromwebsite.jpg)

Une fois la mise à jour terminée, vous devrez peut-être rétablir la connectivité USB. Voir la section USB.

### enable or disable BLE (activer ou désactiver le BLE)

Les cartes dotées de capacités de communication BLE peuvent utiliser la connexion BLE pour faciliter la modification du code sans fil. Cependant, dans des cas particuliers, comme l'utilisation de MicroBlocks lors de compétitions de grands groupes, l'accès aux micro-appareils via BLE peut être difficile, voire contraire aux règles de l'événement. Cette option permet de contrôler cette fonctionnalité en autorisant l'utilisateur à désactiver la fonctionnalité BLE.

> Cette fonctionnalité se trouve dans le menu des paramètres avancés et ne sera visible que lorsque la carte est connectée via une connexion USB.
>
> Le réglage de cette option active / désactive l'annonce BLE utilisée par le micro-appareil. Ainsi, lorsque le paramètre de désactivation est actif, il n'y aura aucune annonce BLE émise par l'appareil. Par conséquent, lors de l'utilisation de l'option de menu "connecter BLE", il est possible que vous ne voyiez aucune adresse BLE annoncée s'il n'y a pas d'autres périphériques BLE à proximité du PC utilisé pour l'édition.
{.is-warning}

## Fichier
![](/ide_user_guide/icon_file.png)

Le menu Fichier permet à l'utilisateur de gérer l'enregistrement et le chargement des projets de différentes manières.

Bien que la méthode standard consiste à écrire un script puis à l'enregistrer sur le PC, MicroBlocks prend également en charge la récupération de scripts précédemment chargés depuis les micro-appareils connectés, ainsi que l'enregistrement et le chargement de scripts depuis/vers des URL.

![](/ide_user_guide/menu_file.png)

### Save (Enregistrer)

Cette option ouvre une boîte de dialogue de fichier du système d'exploitation pour sélectionner un nom de fichier et un emplacement sur le disque afin d'enregistrer le programme. L'extension de programme standard est .UBP. Si le programme a déjà été enregistré, cet emplacement sera sélectionné automatiquement et le nom de fichier sera défini sur celui utilisé précédemment.

Dans les cas où le nom du programme correspond à un nom de programme existant à l'emplacement du répertoire, un message confirmant l'écrasement du fichier existant s'affichera.

L'opération d'enregistrement ne peut pas être utilisée pour modifier le nom d'un programme déjà existant sur le disque. Si le nom du programme est modifié pendant l'opération d'enregistrement, une NOUVELLE copie du programme avec le nouveau nom sera créée sur le disque. Le seul moyen de changer le nom d'un programme déjà enregistré sur le disque est de modifier le nom existant à l'aide des fonctions de fichier du système d'exploitation.

### New (Nouveau)

Utilisé pour commencer à écrire un nouveau programme. S'il y a un programme chargé dans la zone de travail, un message s'affichera, demandant confirmation pour effacer le projet actif.

![](/ide_user_guide/menu_file_new_discard.png)

Après confirmation positive, une nouvelle zone de script propre s'ouvre :

![](/ide_user_guide/menu_file_new.png)

La zone de scripts est nettoyée des blocs de script précédents. Toutes les bibliothèques ajoutées par l'utilisateur sont effacées. Selon le type de micro-appareil et le réglage de l'option **chargement automatique des bibliothèques de la carte**, certaines bibliothèques peuvent être chargées.

### Open (Ouvrir)

C'est ainsi que les projets précédemment enregistrés sur le PC de l'utilisateur sont chargés dans la zone de travail. En plus des propres projets de l'utilisateur, d'autres projets exemples dans diverses catégories peuvent être chargés.

S'il y a un projet actif dans la zone de scripts, un message de confirmation s'affiche. Voir **Fichier Nouveau** ci-dessus.

Une boîte de dialogue d'ouverture de fichier est présentée :

![](/ide_user_guide/menu_file_open.png)

Le premier affichage est concentré sur la catégorie **Exemples**, où de nombreux projets MicroBlocks pour différents micro-appareils et options matérielles sont présentés.

Les propres répertoires du PC de l'utilisateur peuvent être atteints en passant à l'onglet **Ordinateur** sur la gauche. Cela présentera la boîte de dialogue standard d'ouverture de fichier du système, où l'on peut sélectionner les projets précédemment enregistrés.

### Open from board (Ouvrir depuis la carte)

Une autre SUPER fonctionnalité de l'éditeur MicroBlocks est qu'il chargera un projet depuis le micro-appareil connecté, s'il n'y a aucun autre projet chargé dans l'éditeur. Pour s'assurer que l'éditeur est exempt de tout bloc de projet, sélectionnez **Nouveau** dans le menu Fichier avant d'utiliser cette fonctionnalité.

Si l'**icône de connexion n'est pas verte**, alors cette option sera visible dans le menu Fichier. Elle ne sera pas visible si la connectivité USB est établie et que l'icône de connexion est verte.

S'il y a un projet actif dans la zone de scripts, un message de confirmation s'affiche. Voir **Fichier Nouveau** ci-dessus.

En supposant que les conditions ci-dessus soient remplies, un message pour connecter l'appareil s'affiche :

![](/ide_user_guide/menu_file_openboard.png)

Lorsque la connexion est établie, MicroBlocks lira et chargera le projet depuis le micro-appareil connecté.

Voici un message de progression depuis un appareil micro:bit, lisant un projet depuis la carte :

![](/ide_user_guide/readingprojfromboard.jpg)

Si le projet est volumineux, vous pouvez également voir un message indiquant le chargement du projet.

> **Notez** que les projets chargés de cette manière :
> - ne contiendront pas les informations de **nom de projet** et de **commentaires** qui auraient pu figurer dans la version source originale,
> - ne restaureront pas les blocs à leurs emplacements d'origine sur l'IDE,
> - ne restaureront pas toutes les bibliothèques utilisées dans le programme original si aucun de leurs blocs n'était utilisé.
>
> Le seul moyen de préserver ces informations est d'enregistrer réellement le fichier de projet sur son PC au moment de la création.
{.is-info}

### Options alternatives de chargement de programme / script

En plus de la commande Ouvrir un fichier décrite ci-dessus, il existe plusieurs autres façons de charger des programmes ou des scripts individuels dans l'IDE.

- **En tant qu'URL :**
 Lorsqu'un programme est copié dans le presse-papiers en tant qu'URL, le lien résultant est copié dans le presse-papiers. Ce lien URL peut être utilisé comme référence de programme dans un document ou sur une page web. Cliquer sur ce lien URL entraîne l'exécution de l'IDE MicroBlocks avec le programme référencé chargé et prêt à être modifié ou exécuté.

 Voici un lien vers le [programme BLINK](https://microblocks.fun/run/microblocks.html#project=projectName%20%27Blink%27%0A%0Amodule%20main%0Aauthor%20unknown%0Aversion%201%200%20%0Adescription%20%27%27%0A%0Ascript%2050%2050%20%7B%0AwhenStarted%0A%27%5Bdisplay%3AmbDisplayOff%5D%27%0Aforever%20%7B%0A%20%20setUserLED%20true%0A%20%20waitMillis%20200%0A%20%20setUserLED%20false%0A%20%20waitMillis%20200%0A%7D%0A%7D%0A%0A) au format URL.

 Lorsque vous cliquez dessus, une session de navigateur MicroBlocks avec le programme Blink chargé sera démarrée. Vous pouvez alors modifier ou exécuter le programme. Cliquez et essayez !

> **Soyez prudent :**
> Chaque fois que vous travaillez avec des projets enregistrés sous forme de liens URL, le lien inclut le type de version de MicroBlocks (version stable ou version pilote). Lorsque le lien lance une nouvelle session MicroBlocks et charge le code du projet, il sera dans le même type de session que celui dans lequel il a été enregistré. Cela peut être différent de ce avec quoi vous travailliez au début du projet. Comme les versions stable et pilote contiennent des ensembles de fonctionnalités différents, vous pouvez rencontrer des fonctionnalités différentes.
{.is-warning}

- **En tant que fragment de script depuis le presse-papiers :**
 N'importe lequel des scripts individuels sur l'IDE peut être enregistré dans le presse-papiers via les options du menu clic droit **copier dans le presse-papiers**, **copier dans le presse-papiers en tant qu'URL**, **copier tous les scripts dans le presse-papiers** et **copier tous les scripts dans le presse-papiers en tant qu'URL**.
 Ces fragments peuvent ensuite être COLLÉS dans l'IDE et retravaillés.

 Voici un fragment de script pour le script Blink : Copiez-le et collez-le dans l'IDE.

 `GP Script script 454 51 { whenStarted '[display:mbDisplayOff]' forever { setUserLED true waitMillis 200 setUserLED false waitMillis 200 } }`

- **En tant que fichier image au format PNG, intégrant le programme ou le script :**
 Les fichiers PNG prennent en charge une option d'en-tête intégrée, dans laquelle le corps d'un programme ou d'un script individuel peut être placé. Cela se fait en sélectionnant les options du menu clic droit **enregistrer une image du script** ou **enregistrer une image de tous les scripts visibles**. Les fichiers PNG résultants peuvent ensuite être glissés/déposés dans l'IDE. Cela chargera le programme intégré, prêt à être retravaillé.
 Voici une image du programme Blink qui intègre le code réel. Faites-la glisser vers l'IDE.
 ![](/ide_user_guide/code_blinkprogram.png)

**NOTE :** Toutes les options ci-dessus préserveront toutes les bibliothèques utilisées par les programmes et les restaureront lors du chargement.

> **Programmes intégrés dans des images PNG :**
> Certains logiciels de manipulation d'images/multimédia ne préservent pas toujours le formatage interne des fichiers PNG. Ils peuvent supprimer ou effacer les sections d'en-tête intégrées contenant le code du programme, ce qui entraîne une restauration infructueuse des programmes / scripts.
{.is-warning}

### Save (Enregistrer)

Une fois qu'un projet est prêt, il doit être enregistré sur le PC de l'utilisateur.

La sélection de **Enregistrer** affichera une boîte de dialogue de fichier système, où l'utilisateur pourra donner un nom au programme, choisir un emplacement et l'enregistrer sur son PC.

![](/ide_user_guide/menu_file_save_75p.png)

> Il n'y a pas d'emplacement ou d'option d'enregistrement de fichier préconfiguré dans MicroBlocks.
> La désignation des emplacements de fichiers sur le PC est la responsabilité de l'utilisateur.
> Une fois qu'un emplacement d'enregistrement ou de chargement a été spécifié, il sera mémorisé lors des sessions d'édition suivantes.
{.is-warning}

## Fichier Avancé
![](/ide_user_guide/icon_file.png)

![](/ide_user_guide/menu_fileadv_zoom.png)

### Copy project URL to clipboard (Copier l'URL du projet dans le presse-papiers)

L'un des moyens d'enregistrer ou de transférer le projet vers un autre environnement d'édition / publication consiste à l'exporter sous forme d'URL.

Lorsque cette option est sélectionnée, une copie du projet au format URL est placée dans le presse-papiers. Voici un exemple du programme BLINK.UBP enregistré sous forme d'URL :

`https://microblocks.fun/run/microblocks.html#project=projectName%20%27Blink%27%0A%0Amodule%20main%0Aauthor%20unknown%0Aversion%201%200%20%0Adescription%20%27%27%0A%0Ascript%2050%2050%20%7B%0AwhenStarted%0A%27%5Bdisplay%3AmbDisplayOff%5D%27%0Aforever%20%7B%0A%20%20setUserLED%20true%0A%20%20waitMillis%20200%0A%20%20setUserLED%20false%0A%20%20waitMillis%20200%0A%7D%0A%7D%0A%0A`

Le format URL peut être décomposé en plusieurs parties :

1. Protocole (https) : Cela indique que la connexion au site web est sécurisée et chiffrée.
2. Domaine (microblocks.fun) : Il s'agit de l'adresse du site web qui héberge l'application MicroBlocks.
3. Chemin (/run/microblocks.html) : Cela spécifie l'emplacement d'un fichier spécifique sur le site web. Dans ce cas, il pointe vers le répertoire "run" puis vers le fichier "microblocks.html". Ce fichier contient la fonctionnalité principale de l'éditeur en ligne MicroBlocks.
 Différentes versions de l'IDE MicroBlocks (version stable vs versions pilote) ont des chemins différents pour l'IDE. Ainsi, lorsque vous enregistrez dans l'un de ces environnements, l'URL générée pointera vers la version à partir de laquelle le programme a été enregistré.
4. Fragment (#project=projectName...) : Cette partie n'affecte pas le chargement de la page, mais elle fournit des informations supplémentaires au sein de la page web elle-même. On l'appelle fragment ou hash. Voici comment il se décompose davantage :
  - **#** : Ce symbole indique le début du fragment.
  - **project** : Ce mot-clé indique au programme MicroBlocks de se concentrer sur la section "project".
  - **=projectName** : Cela assigne une valeur (probablement remplacée par le nom réel du projet) à la section "project". Ici, le nom du projet est BLINK.
5. Partie cachée : Données de projet encodées
 Le texte restant après #project=projectName est constitué des données encodées liées au projet MicroBlocks lui-même.

> L'enregistrement de projets de cette manière peut entraîner des chaînes URL extrêmement longues, en fonction de la taille du projet et des bibliothèques utilisées. Parfois, il peut être utile d'utiliser un service de raccourcissement d'URL. Voici la version courte de l'exemple BLINK utilisé précédemment, créée via le service web [T.LY](http://T.LY) : [https://t.ly/dtF9d](https://t.ly/dtF9d) (peut ne pas être permanent).
>
> Le traitement des URL varie selon le navigateur utilisé. De plus, différents environnements d'édition de documents peuvent imposer une limite sur les chaînes URL utilisées.
>
> **Longueur maximale d'une URL dans différents navigateurs :**
> La plupart des navigateurs web affichent l'URL d'une page web dans la barre d'adresse. Il existe une limite à la longueur de l'URL basée sur le navigateur que nous utilisons. Voici les détails.
>
> **Google Chrome** – Google Chrome autorise une longueur maximale d'URL de 2 Mo (2 097 152 caractères).
>
> **Mozilla Firefox** – Dans Firefox, la longueur de l'URL peut être illimitée, mais pratiquement après 65 536 caractères, la barre d'adresse ne l'affiche plus.
>
> **Edge** – Edge autorise une longueur d'URL maximale de 2083 caractères, sans dépasser 2048 caractères dans la partie chemin de l'URL.
>
> **Opera** – Opera autorise une longueur d'URL illimitée.
>
> **Safari** – La longueur maximale d'une URL dans Safari est de 80 000 caractères, après quoi la page affiche une erreur.
>
> **Apache(Serveur)** – Apache autorise une longueur d'URL maximale de 4000 caractères, au-delà de laquelle il renvoie un message d'erreur.
{.is-warning}

### export functions as library (exporter les fonctions en tant que bibliothèque)

Lorsque des blocs personnalisés sont créés dans un projet, ils sont normalement enregistrés en tant que partie du fichier de projet utilisateur avec une extension UBP.

Si, toutefois, il est souhaitable de créer une bibliothèque à partir des blocs personnalisés et de les enregistrer/charger indépendamment en tant que code de bibliothèque (avec une extension UBL), ils devront être exportés du script et enregistrés dans un fichier séparé.

Cette sélection permet de le faire.

Elle affichera une fenêtre de dialogue où le nom de la bibliothèque pourra être assigné et enregistré. Le nouveau fichier aura une extension UBL.

![](/ide_user_guide/menu_file_explib.png)

> Pour plus d'informations spécifiques sur **comment créer une bibliothèque**, consultez l'élément du menu WIKI : **Créer une nouvelle bibliothèque**.
{.is-info}

## Project Name (Nom du projet)

![](/ide_user_guide/menu_iconbar_projectname.jpg)

Affiche le nom du projet dans la zone de scripts.
Le nom du projet est généralement assigné lorsqu'un projet est enregistré sur un PC. Lors d'un chargement ultérieur, ce nom sera affiché ici.

Cependant, lorsque les projets sont chargés sur un micro-appareil, le nom du projet, ainsi que d'autres informations comme les commentaires, ne seront pas inclus. Par conséquent, si la fonctionnalité **Ouvrir depuis la carte** est utilisée ultérieurement pour importer un projet depuis un micro-appareil connecté, le nom du projet ne sera pas connu et ne s'affichera pas ici.

## Synch Indicator (Indicateur de synchronisation)

![](/ide_user_guide/menu_iconbar_synch.png)

À mesure que de nouveaux programmes sont chargés dans l'IDE ou que des scripts existants sont modifiés, cet indicateur montre la progression de la synchronisation avec la carte microcontrôleur connectée. Normalement, il s'agit d'un processus très rapide et l'icône n'est pas visible. Cependant, lorsque de nouveaux scripts / bibliothèques sont chargés dans l'IDE ou que l'un des blocs existants est modifié, cet indicateur peut apparaître et afficher la progression de la synchronisation des blocs avec la carte microcontrôleur connectée.

> Notez que lorsque cette icône est visible, vous ne pourrez effectuer aucune modification dans l'IDE tant que l'activité n'est pas terminée.
{.is-warning}

## Graph (Graphique)

![](/ide_user_guide/menu_iconbar_graph.png)

**Graphique** ouvre une fenêtre graphique utilisée par le bloc **graph** pour tracer des données. (Pour plus de détails, voir la description du bloc [Graphique](/fr/reference_manual/output#graph) dans le manuel de référence.)

## Connect (Connecter)

![](/ide_user_guide/menu_iconbar_connect.png)

L'**icône Connecter** est utilisée pour afficher un menu qui liste les différentes options de connectivité prises en charge :

- **connect** - **ports USB** du système auxquels des micro-appareils sont connectés,
- **connect (BLE)** - périphériques avec **prise en charge de la connectivité BLE,**
- **open Boardie** - notre nouveau périphérique virtuel **BOARDIE.**

![](/ide_user_guide/menu_connect.png)

Il existe également l'option **Ouvrir Boardie** pour se connecter à la carte virtuelle Boardie.

Depuis la **version pilote 1.2.52 VM 216 (janv. 2024)**, MicroBlocks a commencé à prendre en charge les activités de programmation via une **connexion BLE (Bluetooth Low Energy)**, permettant ainsi une programmation sans fil (sans câble USB). Cette fonctionnalité est prise en charge sur toutes les cartes ayant implémenté les communications BLE.
Référez-vous aux [Détails Bluetooth](/fr/ide/#connect) pour plus d'informations.

### Processus de connexion USB

Lorsque **connect (USB)** est cliqué, un menu des ports USB du système s'affiche, avec une liste de tous les périphériques connectés via USB sur le PC.

![](/ide_user_guide/menu_connect-usb.png)

La sélection d'une entrée et le clic sur **Connecter** établiront une connexion avec le micro-appareil correspondant.

### Processus de connexion BLE

Lorsque **connect (BLE)** est cliqué, un menu des ports BLE du système s'affiche, avec une liste de tous les périphériques connectés au PC qui ont un micrologiciel BLE chargé.

![](/ide_user_guide/menu_connect-ble.png)

Notez le **code à trois lettres** affiché avec l'entrée MicroBlocks :

![](/ide_user_guide/menu_connect-ble-detail.png)

**YZM - Appairé** indique qu'un microcontrôleur avec un micrologiciel compatible BLE a été détecté et annoté pour l'utilisateur. S'il y a plus de périphériques avec des capacités similaires, ils seraient tous listés ici avec différents codes à trois lettres assignés.

**Note :** La vidéo ci-dessous provient d'un appareil avec un identifiant BLE différent (HAP), par opposition à celui mentionné dans la description ci-dessus (YZM).

<video controls>
  <source type="video/mp4" src="/ide_user_guide/blename.mp4">
</video>

Adobe Video

Les mêmes codes à trois lettres sont également affichés sur l'écran LED du micro-appareil lors de la mise sous tension. Cela peut être utilisé pour localiser le périphérique correct avec lequel une connexion BLE sera établie.

La sélection d'une entrée et le clic sur **Appairer** établiront une connexion BLE avec le micro-appareil correspondant.

### Connexion établie

Une fois la connexion réussie, l'icône USB passera à une icône avec un arrière-plan circulaire vert :
![](/ide_user_guide/icon_usb_connected.png).

Une autre façon de confirmer l'état de connexion de MicroBlocks consiste à cliquer sur l'onglet du navigateur pour l'IDE MicroBlocks. Selon la connectivité USB ou BLE établie, vous verrez l'un des deux affichages montrés ci-dessous :

![g](/ide_user_guide/menu_connect-usb-detail.png) ![](/ide_user_guide/menu_connect-ble-detail2.png)

Il est important de prêter attention à l'état de cette icône. MicroBlocks dispose de nombreux processus automatisés internes pour faciliter la vie de l'utilisateur lors du travail dans l'éditeur. La mise à jour et la synchronisation automatiques du code du projet sur l'appareil connecté en font partie. Cela n'est possible que lorsque l'icône est en mode vert.

De temps en temps, pour diverses raisons, la connexion au micro-appareil peut être rompue. À ces moments-là, l'icône n'affichera pas le cercle vert. Si vous rencontrez cette condition, l'édition des programmes doit être interrompue et la raison de la déconnexion doit être étudiée.

> Il est conseillé de ne pas développer ou dépanner des programmes lorsque la connexion au micro-appareil connecté est rompue, ce qui est indiqué par l'absence du cercle vert autour de l'icône USB.
{.is-warning}

## Informations sur la connectivité BLUETOOTH

> **Prise en charge de la connexion BLE :**
> La prise en charge de la connectivité BLE est une nouvelle fonctionnalité de MicroBlocks, introduite à partir de la **version pilote 1.2.52 VM 216 (janv. 2024).**
{.is-info}

La connectivité BLE permet de travailler sans être attaché au PC sur lequel l'IDE MicroBlocks est en cours d'exécution. Normalement, votre microcontrôleur est connecté à votre PC via le câble USB, qui fournit l'alimentation nécessaire et permet les activités de programmation fournies par l'IDE. Cette connexion nécessite également que votre microcontrôleur soit situé à une distance du PC permettant la longueur du câble.

Lorsque vous vous connectez via BLE, l'idée est de supprimer la connexion par câble USB et de gagner la capacité d'avoir l'appareil programmé loin du PC. Avec la technologie Bluetooth, cela se traduit par une distance théorique de 100 m (300 pieds) environ. Plus probablement, la distance pratique sans aucun obstacle sera d'environ 25 m (75 pieds). Néanmoins, c'est assez loin du PC utilisé pour programmer le microcontrôleur.

L'avantage de distance gagné s'accompagne d'un nouveau problème : alimenter le microcontrôleur loin du PC. Sans le câble USB, qui fournissait l'alimentation, il faut maintenant utiliser une source d'alimentation différente. Cela peut prendre la forme d'une connexion d'alimentation USB ou d'une batterie connectée au microcontrôleur. De nombreux kits de projet fournissent également leurs propres options de source d'alimentation indépendante.

Nous présentons plusieurs options de connectivité de batterie ci-dessous :

![](/ide_user_guide/mbpower-aaa_batterybox.png) ![](/ide_user_guide/mbpower-18650.jpg) ![](/ide_user_guide/mbpower-barreljack.png)

Si vous ne vous êtes jamais connecté via BLE auparavant, il est possible que le micrologiciel de votre appareil ne soit pas configuré avec la prise en charge BLE. Par conséquent, vous devez mettre à jour votre micrologiciel vers la version minimale indiquée ci-dessus. Cette mise à jour du micrologiciel doit se faire via une connexion USB.

Il est également possible qu'en raison de restrictions de mémoire, la connectivité BLE ne soit pas fournie pour votre appareil. Le micro:bit v1 en est un exemple. Vous pouvez toujours utiliser la connexion USB ou passer à un micro-appareil plus performant.

Une fois que vous avez mis à jour votre micro-appareil pour prendre en charge le BLE, toutes vos futures mises à jour de programme pourront être effectuées via une connexion BLE.

## Boutons Démarrer / Arrêter

![](/ide_user_guide/menu_iconbar_runstop.png)

À l'extrémité droite de la barre de menu principale se trouvent les deux icônes **Démarrer** et **Arrêter**, qui sont utilisées pour contrôler l'exécution du programme.

### Démarrer

MicroBlocks est toujours en direct ; l'utilisateur peut cliquer sur des blocs ou des scripts individuels pour les exécuter sans cliquer sur le bouton Démarrer.

La chose principale que fait le bouton Démarrer est de simuler la mise sous tension de l'appareil en démarrant tous les scripts avec **au démarrage** et tous les scripts **lorsque <condition>**.

### Arrêter

L'icône ARRÊTER arrête l'exécution du projet. Toutes les variables sont désallouées. Tous les scripts avec **au démarrage** et **lorsque <condition>** sont arrêtés.

Le projet chargé sur votre micro-appareil restera intact. En fait, vous pouvez le déconnecter, le mettre sous tension à partir d'une source externe et exécuter votre projet en dehors de l'éditeur.

## Open Boardie (Ouvrir Boardie)

![](/ide_user_guide/boardiescrn.png)

Boardie est la nouvelle fonctionnalité de carte virtuelle de MicroBlocks. Désormais, même sans carte physique connectée à l'ordinateur, il est possible d'explorer la programmation avec MicroBlocks en utilisant Boardie.

Boardie émule :

- une carte virtuelle avec un écran TFT de taille 240x240 avec 64 000 couleurs. En utilisant les bibliothèques standard TFT et Turtle, on peut afficher du texte et des graphiques sur Boardie.
- un stockage de 5 Mo utilisant la fonctionnalité LocalStorage du navigateur, accessible via la bibliothèque Fichiers.
- les boutons A, B et A+B.
- le haut-parleur, accessible via la bibliothèque Ton.

**Fonctionnalité des catégories de blocs** prises en charge par Boardie :

| **Catégorie de bloc** | **Pris en charge** | **Non pris en charge** | | |
| --- | --- | --- | --- | --- |
| **Sortie** | tous | | | |
| **Entrée** | tous<br>sauf : | ID BLE<br>BLE connecté | | |
| **Broches** | non | | | |
| **Comm** | non | | | |
| **Contrôle** | tous | | | |
| **Opérateurs** | tous | | | |
| **Variables** | tous | | | |
| **Données** | tous | | | |
| **Mes Blocs** | tous | | | |
| | | | | |
| **BIBLIOTHÈQUES** | Ton<br>Graphiques et Affichages / TFT<br>Graphiques et Affichages / Tortue<br>Autre/Fichiers | | | |

> Actuellement, Boardie est en développement et ses capacités changent tout le temps. Nous documenterons Boardie complètement lorsqu'il sera stabilisé dans une version.
{.is-info}

# Travailler avec des scripts

Étant donné que la zone de scripts est la partie la plus utilisée de l'éditeur, il est utile de mentionner les opérations et les conventions d'utilisation propres à cette zone.

L'un des points clés à garder à l'esprit lors du travail avec des scripts est la quantité variable de mémoire disponible dans les différentes cartes microcontrôleurs. Pour accommoder la plupart des cartes que nous prenons en charge, il existe une limite à la taille que peut atteindre un script individuel. Celle-ci est fixée à environ 1000 octets. La quantité utilisée par n'importe quel script peut être vérifiée avec la commande de menu de bloc [**afficher les octets compilés**](/fr/ide#show-compiled-bytes). De même, la taille totale du programme peut être vérifiée à l'aide de l'option [**afficher la taille du programme sur la carte**](/fr/ide/#show-program-size-on-board) du menu des paramètres (roue dentée) de MicroBlocks.

## Opérations sur les blocs

Les blocs placés dans la zone de scripts peuvent être librement déplacés avec la souris.
De plus, il existe diverses opérations que l'on peut effectuer sur les blocs et les scripts placés ici.

### Commandes clavier

Les blocs peuvent être manipulés par des commandes clavier, ainsi que par la souris et les menus contextuels des blocs (clic droit).

Les **raccourcis clavier** sont utilisés avec les combinaisons des touches **CONTROL** et **SHIFT** :

- **CONTROL** signifie dupliquer
- **SHIFT** signifie "extraire ou dupliquer un seul bloc"
 (c'est-à-dire pas tous les blocs dans la séquence en dessous)
- **Glisser** (sans modificateurs) extrait le bloc et tous les blocs en dessous, comme toujours
- **Control-glisser** est identique à "dupliquer tout"
- **Shift-glisser** est identique à "extraire le bloc"
- **Control-shift-glisser** est identique à "dupliquer le bloc"

### glisser & déposer

Comme mentionné ci-dessus, le mouvement de glisser-déposer des blocs est très familier à presque tous ceux qui ont passé du temps avec des environnements de développement basés sur des blocs (Scratch, SNAP!, MakeCode, etc.).

<video width="320" loop autoplay>
  <source type="video/mp4" src="/ide_user_guide/dragdrop.mp4">
</video>

Ce qui est différent et très agréable dans MicroBlocks, c'est qu'un bloc sur lequel on clique obtient une jolie **ombre portée** qui le met en évidence par rapport à l'arrière-plan. Cet **effet 3D** permet de percevoir facilement que le bloc ciblé est effectivement en mouvement, **flottant** au-dessus de la surface de la zone de scripts, même au-dessus d'autres blocs de script.

![](/ide_user_guide/menu_op_float.png)

### accrochage de bloc

Lorsque des blocs uniques ou des groupes de blocs déplacés avec la souris s'approchent d'autres blocs à proximité, une **ligne jaune horizontale** apparaîtra, désignant un point d'accrochage.

![](/ide_user_guide/menu_op_snap.png)

Si l'on relâche la souris à ce moment-là, les blocs sous la souris s'**accrocheront** aux blocs de l'autre côté de la ligne jaune.

![](/ide_user_guide/menu_op_snapped.png)

## Menu contextuel (clic droit) du bloc

Un clic droit sur n'importe quel bloc au sein d'un groupe de blocs (script) affichera un **menu au niveau du bloc**.

![](/ide_user_guide/menu_op_blockmenu.png)

Le contenu de ce menu dépendra du réglage du **mode avancé**.

### dupliquer

Le sélectionner créera une copie du bloc unique sur lequel la souris est positionnée.

Certains blocs (blocs en C, blocs SI) peuvent contenir un ensemble d'autres blocs à l'intérieur.
Lorsque la duplication est appliquée à l'un de ces blocs, alors tout le groupe sera dupliqué.
Dans l'exemple ci-dessous, le bloc en C **répéter** est dupliqué, et la duplication crée une copie complète du bloc répéter et des blocs à l'intérieur.

![](/ide_user_guide/menu_op_dup.png)

### dupliquer tout

Cette option est similaire à la duplication, avec la différence qu'elle duplique tous les blocs en dessous de celui sélectionné.
Sur la base de l'exemple que nous avons utilisé, cliquer sur le bloc **répéter** et sélectionner dupliquer tout dupliquera le bloc répéter et tous les blocs en dessous.

![](/ide_user_guide/code_menu_op_dupall.png)

Ici encore, le point à retenir est que si les "blocs en dessous" ne sont qu'à l'intérieur d'un bloc en C, alors dupliquer tout est limité au bloc en C.

![](/ide_user_guide/code_menu_op_dupallinc.png)

Le deuxième exemple montre ce qui se passe lorsque le premier bloc à l'intérieur du bloc répéter est cliqué.
Seuls les blocs à l'intérieur du bloc répéter sont dupliqués, mais pas le bloc répéter englobant.

### extraire le bloc

L'un des pièges de la programmation par blocs est qu'il est plutôt fastidieux de manipuler des blocs individuels qui se trouvent au milieu d'un groupe de blocs.

MicroBlocks est l'un des rares IDE à gérer cela très gracieusement, en offrant un moyen d'**extraire** un bloc d'un groupe de blocs.

![](/ide_user_guide/menu_op_extract.png)

Lorsqu'on clique dessus, le bloc cible (ou le groupe de blocs) sera extrait et attaché au pointeur de la souris pour être déplacé et placé ailleurs.

![menu_op_extracted.png](/ide_user_guide/menu_op_extracted.png)

> Notez que le processus d'extraction n'est pas réversible ou annulable. Essayez de vous souvenir du point d'extraction pour être en sécurité.
{.is-info}

### aide

Le bloc d'aide fournit un lien vers la page WIKI qui décrit le bloc cible. La page web s'ouvre dans un nouvel onglet et se positionne automatiquement sur le bloc sélectionné.

### copier dans le presse-papiers

C'est une opération très pratique qui place une copie des ensembles de blocs sélectionnés dans le presse-papiers.

Ceux-ci peuvent ensuite être collés non seulement dans le même projet, mais aussi entre différents projets.
Il est même possible de copier/coller entre différentes instances de l'éditeur MicroBlocks (version navigateur ou version autonome).

Cette opération a une paire associée, **copier tous les scripts dans le presse-papiers**, qui est accessible lorsque l'on clique sur l'arrière-plan de la zone de scripts. Celle-ci copie tous les scripts du projet.

### copier dans le presse-papiers en tant qu'URL

Il s'agit d'une fonctionnalité principalement utilisée pour intégrer des programmes MicroBlocks dans des compositions de pages web, car le format est encodé en URL. Voici un exemple du programme utilisé ci-dessus :

![](/ide_user_guide/code_menu_op_url_sample.png)

Et voici le même programme enregistré au format URL :

[https://microblocks.fun/run/microblocks.html#scripts=GP Scripts script 454 96 { whenStarted setUserLED true }](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20454%2096%20%7B%0AwhenStarted%0AsetUserLED%20true%0A%7D%0A%0A)

> Alors que cet exemple d'enregistrement URL est un très petit programme (seulement deux blocs) et que la version URL ne fait qu'une ligne environ, un programme réel aura une taille considérablement plus grande et sa version URL aura également une longueur considérable.
{.is-warning}

### enregistrer une image du script

C'est une autre opération pratique pour faire une copie image du script ou du bloc sélectionné. L'image sera enregistrée au format PNG et contiendra le code du script ou du bloc.

Cette opération a une paire associée, **enregistrer une image de tous les scripts**, qui est accessible lorsque l'on clique sur l'arrière-plan de la zone de scripts. Celle-ci crée une image de tous les scripts du projet.

La taille de l'image enregistrée est contrôlée par l'option **définir la taille du script exporté** dans le menu affiché lorsque l'on clique avec le bouton droit sur la zone de l'IDE.

L'étape suivante consiste à afficher une boîte de dialogue de fichier système, où l'utilisateur peut désigner l'emplacement d'enregistrement sur son PC.

### enregistrer une image du script avec le résultat

Vous ne verrez cette opération que si les **blocs avancés** dans le menu MicroBlocks (roue dentée) sont sélectionnés.

Comme pour l'autre option "enregistrer une image du script", celle-ci crée une copie image du script ou du bloc sélectionné. Cependant, avant que l'image ne soit prise, le contenu du bloc / script est exécuté et le résultat, s'il est affiché, est inclus dans l'instantané. Beaucoup d'exemples fournis dans le Manuel de référence sont produits avec cette option.

Voici une séquence d'images démontrant cette opération.

![](/ide_user_guide/menu_op_saveresult1.png)

![](/ide_user_guide/menu_op_saveresult2.png)

Une boîte de dialogue de fichier système s'affiche, et l'utilisateur peut désigner l'emplacement d'enregistrement sur son PC.

> **NOTE :** Cette opération attend que le premier résultat soit produit ou que l'exécution du script soit terminée avant de prendre l'instantané. Par conséquent, il n'est PAS possible de prendre des images de scripts où des boucles longues ou sans fin sont actives. De même, s'il y a plusieurs points d'affichage dans le script, seul le **premier** sera capturé.
{.is-warning}

Découvrez cette version de l'exemple utilisé jusqu'ici.

![](/ide_user_guide/code_menu_op_saveresloop.png)

Parce qu'il y a une **boucle forever avant l'affichage**, le script ne se termine jamais, le message d'affichage n'est jamais montré, et l'opération **enregistrer une image du script avec le résultat** n'arrive jamais à enregistrer l'image.

Maintenant, regardez cette version de l'exemple :

![](/ide_user_guide/code_menu_op_saveresloop2.png) ![menu_op_saveresult3.png](/ide_user_guide/menu_op_saveresult3.png)

L'image de gauche est le code du script. L'image de droite est le résultat de l'exécution tel qu'il est vu sur l'IDE pendant l'exécution réelle.

Lorsque ce script s'exécute, il rencontrera le premier **dire** et affichera le résultat "Start script!". Cela amènera l'**option d'enregistrement** à intercepter et à procéder immédiatement à l'enregistrement de cette combinaison. Entre-temps, le script continuera son exécution et le deuxième bloc **dire** affichera son message et écrasera le précédent. Comme cela se produit très rapidement les uns après les autres, on ne remarquera pas le premier résultat de dire ; mais on verra le résultat final de dire comme le montre l'image de droite. Cependant, le deuxième affichage de résultat "MicroBlocks is great!" ne sera jamais capturé dans le fichier image enregistré.

> **N'OUBLIEZ PAS :** Les deux opérations d'enregistrement décrites ci-dessus fonctionnent au niveau du bloc individuel, ainsi que sur une séquence de blocs ou des scripts entiers.
{.is-info}

### afficher les instructions

Vous ne verrez cette opération que si **afficher les blocs avancés** dans le menu MicroBlocks est sélectionné.

![](/ide_user_guide/menu_op_instructions.png)

### afficher les octets compilés

Vous ne verrez cette opération que si **afficher les blocs avancés** dans le menu MicroBlocks est sélectionné.

![](/ide_user_guide/menu_op_compiled.png)

La partie la plus importante de cette information est la première ligne, où la taille des octets compilés est affichée. Cette information est importante car les scripts MicroBlocks ont une limitation de taille due aux tailles de mémoire limitées du microcontrôleur. La taille maximale en octets compilés pour un script ne doit pas dépasser 1000 octets.

### trouver les utilisations de ce bloc

Cette opération liste toutes les occurrences du bloc sélectionné dans tout le script, y compris les blocs personnalisés et les bibliothèques.

![](/ide_user_guide/findusers.png)

Lorsque les éléments de la liste de résultats montrant les occurrences sont cliqués, la section spécifique du programme contenant le bloc particulier sera affichée et le bloc clignotera quelques fois puis s'arrêtera.

### trouver les accesseurs de variable

Deux versions spéciales du bloc "trouver" sont utilisées en conjonction avec les variables : **accesseurs et modificateurs.** Lorsqu'un clic droit est effectué sur une variable, le menu suivant s'affiche avec les options de recherche.

![](/ide_user_guide/menu_vars_find.png)

Cette opération liste toutes les occurrences de l'utilisation du bloc variable dans tout le script, y compris les blocs personnalisés et les bibliothèques.

![](/ide_user_guide/findaccessors.png)

Lorsque les éléments de la liste de résultats montrant les occurrences sont cliqués, la section spécifique du programme contenant le bloc particulier sera affichée et le bloc clignotera quelques fois puis s'arrêtera.

### trouver les modificateurs de variable

Cette opération liste toutes les occurrences du bloc variable où la valeur est modifiée dans tout le script, y compris les blocs personnalisés et les bibliothèques.

![](/ide_user_guide/findmodifiers.png)

Lorsque les éléments de la liste de résultats montrant les occurrences sont cliqués, la section spécifique du programme contenant le bloc particulier sera affichée et le bloc clignotera quelques fois puis s'arrêtera.

### afficher la définition du bloc

Ce bloc est utilisé pour afficher le contenu des blocs personnalisés écrits par les utilisateurs et de tous les blocs de bibliothèque écrits dans MicroBlocks. Certains blocs de bibliothèque sont implémentés en utilisant du code écrit à un niveau inférieur. Il est impossible de les afficher et, lorsqu'on clique dessus, l'option d'afficher la définition du bloc ne s'affichera pas.

### supprimer le bloc

Il supprime le bloc ou le script cible. Les blocs ou les scripts peuvent également être supprimés en les faisant simplement glisser **dans la zone de la palette de blocs.**

> **Soyez prudent, actuellement la SUPPRESSION est définitive.**
{.is-warning}

## Menu contextuel (clic droit) de la zone de scripts

Le dernier menu qu'un utilisateur peut rencontrer lorsqu'il travaille dans la zone de scripts est celui qui s'affiche lors d'un clic droit sur la surface.

![](/ide_user_guide/menu_op_areamenu.png)

### définir la taille du bloc

Lorsque **définir la taille du bloc** est sélectionné, un menu de tailles de bloc s'affiche. La dernière sélection de taille de bloc utilisée sera cochée.

![](/ide_user_guide/menu_op_blocksizeselection.png)

![](/ide_user_guide/menu_op_blocksizemenu.png)

Les tailles des blocs seront ajustées en fonction de la sélection effectuée par l'utilisateur.

Voici les résultats des sélections 100% et 250%.

![](/ide_user_guide/menu_op_blocksize100.png)

![](/ide_user_guide/menu_op_blocksize250.png)

### annuler le glisser (ctrl-Z)

Inverse le tout dernier mouvement de bloc effectué. Les modifications (copier, supprimer et coller) ne comptent pas comme des mouvements. Les mouvements sont essentiellement limités aux changements d'emplacement de bloc effectués avec une souris cliquée.

En fait, s'il n'y a eu aucun mouvement de bloc ou de script lorsque la zone de script a été cliquée avec le bouton droit, l'option annuler le glisser n'est pas affichée dans le menu.

### nettoyer

Organise les segments de script et les blocs lâches à l'écran dans un arrangement de haut en bas et de gauche à droite sur le côté gauche de la zone de scripts. Les blocs sont disposés en colonnes multiples déterminées par la largeur de la zone IDE.

Cette opération ne peut pas être annulée !

### copier tous les scripts dans le presse-papiers

C'est la paire complémentaire de l'opération **copier dans le presse-papiers**. Alors que l'autre ne copiait que le bloc ou le script cible, celle-ci copie tous les scripts du projet.

### copier tous les scripts dans le presse-papiers en tant qu'URL

Il s'agit d'une fonctionnalité principalement utilisée pour incorporer des programmes MicroBlocks dans des compositions de pages web, car le format est encodé en URL. Voici un exemple du programme utilisé ci-dessus :

![](/ide_user_guide/code_menu_op_url_sample.png)

Et voici le même programme enregistré au format URL :

[https://microblocks.fun/run/microblocks.html#scripts=GP Scripts script 454 96 { whenStarted setUserLED true }](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20454%2096%20%7B%0AwhenStarted%0AsetUserLED%20true%0A%7D%0A%0A)

> Alors que cet exemple d'enregistrement URL est un très petit programme (seulement deux blocs) et que la version URL ne fait qu'une ligne environ, un programme réel aura une taille considérablement plus grande et sa version URL aura également une longueur considérable.
{.is-warning}

### enregistrer une image de tous les scripts

C'est la version complémentaire de l'opération **enregistrer une image du script**. Au lieu d'un seul bloc ou script, celle-ci fera une image de tous les scripts VISIBLES dans la zone de scripts au format PNG. Vous pouvez utiliser la commande **définir la taille du bloc** ci-dessus pour ajuster les tailles des blocs, au cas où ils ne tiendraient pas dans la zone visible.

> Veuillez noter que si vous avez beaucoup de scripts, il peut ne pas être possible de tous les rendre visibles.
{.is-warning}

### définir l'échelle du script exporté

Contrôle la taille des blocs et les résolutions des scripts enregistrés. La valeur par défaut est 200%.

![](/ide_user_guide/menu_exportedsize.png)

---

En plus de la souris et des commandes de défilement de fenêtre, les touches fléchées du clavier offrent un support de défilement tout en travaillant dans cette zone.

## Glossaire

| Expression | Définition |
| --- | --- |
| **Blocs personnalisés** | Un ensemble de scripts développés par l'utilisateur pour obtenir une fonctionnalité spécifique.<br>Cela peut également être appelé fonction personnalisée. |
| **Script** | Pile unique de blocs. |
| **Bibliothèque** | Scripts à usage spécifique fournis avec MicroBlocks pour gérer diverses<br>fonctionnalités des micro-appareils, ainsi que pour améliorer les capacités standard de MicroBlocks. |
| **Projet** | Une combinaison de Scripts, de Blocs personnalisés et de Bibliothèques. |
