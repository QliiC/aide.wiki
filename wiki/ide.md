---
title: "Guide de l'utilisateur"
description: "Comment utiliser l'éditeur MicroBlocks"
published: true
date: 2026-12-01T00:53:41.956Z
tags: 
editor: markdown
dateCreated: 2021-01-11T07:44:04.325Z
---
# Aperçu

L'image ci-dessous présente les principales zones de l'éditeur MicroBlocks.

![](/images/fr/ide_user_guide/menu_layout.png)

L'IDE est organisé en six zones principales :

- Les catégories de blocs en haut à gauche
- Les bibliothèques en bas à gauche
- La palette de blocs au milieu
- La zone de scripts sur le côté droit
- La zone d'information et d'aide sur les blocs en bas de l'écran
- Les icônes de menu et de contrôle tout en haut

De plus, des commandes de redimensionnement des blocs sont placées en bas à droite de la zone de scripts de l'IDE.

## Catégories de blocs

Cette zone contient toutes les catégories de blocs utilisées pour programmer dans MicroBlocks. Elles sont regroupées en neuf groupes identifiés par un code couleur. Lorsque vous sélectionnez une catégorie, les blocs correspondants s'affichent dans la zone de la palette de blocs juste à côté.

Pour une description détaillée de tous les blocs, veuillez consulter la [**Référence des blocs**](/fr/reference_manual).

## Liste des bibliothèques

Le contenu de cette zone reflète les différentes bibliothèques chargées en fonction des besoins de vos scripts et des microcontrôleurs. Elle peut être totalement vide ou en contenir plusieurs. Pour une description détaillée, voir la section Bibliothèques ci-dessous.

## Palette de blocs

Lorsque vous effectuez des sélections dans la zone des catégories de blocs, les blocs dotés de ces fonctionnalités spécifiques s'affichent dans cette zone. De là, vous pouvez glisser-déposer les blocs dans la zone de scripts pour écrire des programmes.

Si vous devez supprimer des blocs de la zone de scripts, il vous suffit de les faire glisser dans cette zone. Une icône de corbeille est visible en bas de cette zone pour indiquer cette possibilité.

![](/images/fr/ide_user_guide/icon_trashcan.png)

![](/images/fr/ide_user_guide/icon_trashcan_onpalette.png)

Si une **définition de bloc personnalisé dans la zone de scripts est déplacée vers cette zone**, elle ne sera pas supprimée, mais simplement masquée.

## Zone de scripts

C'est la surface principale de l'environnement MicroBlocks où se déroulent toutes les activités de programmation. Les blocs sont glissés et déposés dans cette zone pour construire vos scripts et vos blocs personnalisés (fonctions).

## Zone d'information / d'aide sur les blocs

Lorsque vous déplacez la souris sur les différents blocs et les zones de l'IDE surlignées en jaune, cette zone affiche le type de bloc et une brève information d'aide sur les blocs, ainsi que la fonctionnalité des différentes zones. Des informations détaillées d'**Aide** sur les blocs sont disponibles via le menu contextuel (clic droit) de chaque bloc.

## Commandes de redimensionnement des blocs

Ces trois commandes vous permettent d'agrandir (+) ou de réduire (-) la taille des blocs, ainsi que de les rétablir à leur taille par défaut (=).

# Barre de menus

Située tout en haut de la zone d'affichage, elle présente les icônes Langue, MicroBlocks (engrenage) et Fichier. Le nom du projet s'affiche lorsqu'un projet est chargé. L'indicateur de synchronisation, les icônes Graphique et Connexion sont suivis des commandes Démarrer et Arrêter. Ces éléments sont décrits en détail ci-dessous.

La sélection du **mode avancé** dans le menu MicroBlocks (engrenage) fait apparaître des blocs supplémentaires dans la palette. Elle active également des fonctionnalités et des options de menu supplémentaires nécessaires aux utilisateurs plus avancés.

L'image ci-dessous affiche les menus du **mode normal** et du **mode avancé** pour ces trois icônes réunies.

![](/images/fr/ide_user_guide/menus_composite.png)

## Description des menus

Les sections ci-dessous décrivent en détail le contenu et les fonctionnalités des menus.  
 Les trois premières icônes présentent des menus déroulants lorsque vous cliquez dessus.

![](/images/fr/ide_user_guide/menu_iconbar_first3.png)

## Langue  
 ![](/images/fr/ide_user_guide/icon_lang.png)

| ![](/images/fr/ide_user_guide/menu_lang_zoom.png) | Cet élément de menu vous permet de sélectionner l'une des nombreuses<br>langues dans lesquelles l'éditeur MicroBlocks est traduit. Une fois définie,<br>tous les menus, messages et blocs de code<br>seront présentés dans cette langue. |
| --- | --- |

## MicroBlocks ("engrenage")  
 ![](/images/fr/ide_user_guide/icon_opts.png)

En mode normal, ce menu contrôle les éléments suivants :

![](/images/fr/ide_user_guide/menu_opts_zoom.png)

### **à propos...**

Affiche des informations sur l'éditeur MicroBlocks et les versions du micrologiciel (Firmware) de la machine virtuelle pour le microcontrôleur.

![](/images/fr/ide_user_guide/menu_opts_about.png)

### mettre à jour le micrologiciel sur la carte

Cet élément vous permet de charger la dernière version du micrologiciel (Firmware) sur la carte connectée.

Selon les conditions, un menu de sélection de carte peut vous être présenté pour que vous puissiez choisir.

![](/images/fr/ide_user_guide/menu_opts_boardtypes.png)

Après la sélection, différents messages vous invitant à effectuer d'autres actions s'afficheront.

MicroBlocks prend en charge de nombreuses cartes à microcontrôleur. Consultez la section [**Cartes**](/fr/boards) pour des informations détaillées.

Voici quelques exemples d'invites pour la carte Adafruit CLUE :

![](/images/fr/ide_user_guide/menu_opts_updfw.png)

![](/images/fr/ide_user_guide/menu_opts_updfw2.png)

![](/images/fr/ide_user_guide/menu_opts_updfw3.png)

Pendant la mise à jour du micrologiciel, l'icône USB verte s'éteint. Une fois la mise à jour terminée, la connexion entre la carte et le port USB doit être rétablie. Voir la section USB.

> MicroBlocks prend en charge de nombreux appareils, mais beaucoup ne figurent pas encore dans la liste interne des appareils. Si vous ne voyez pas votre appareil répertorié ici, consultez l'une des autres options de mise à jour du micrologiciel répertoriées plus bas.
{.is-info}

### mode sombre

Vous permet de sélectionner un thème clair ou sombre pour l'interface de l'IDE. Un exemple des deux est fourni ci-dessous.

![](/images/fr/ide_user_guide/menu_opts_light.png) ![](/images/fr/ide_user_guide/menu_opts_dark.png)

### mode avancé

Lorsqu'il est sélectionné, les options avancées des menus ainsi que les blocs avancés dans les catégories de blocs sont activés.

Si le mode avancé est activé, l'élément de menu affiche une coche à côté de son nom.

## MicroBlocks ("engrenage") Avancé  
 ![](/images/fr/ide_user_guide/icon_opts.png)

En mode avancé, ce menu contrôle les éléments suivants :

![](/images/fr/ide_user_guide/menu_optsadv_zoom.png)

### afficher la taille du programme sur la carte

![](/images/fr/ide_user_guide/programsizeonboard.jpg)

Affiche la quantité de mémoire que le programme occupe lorsqu'il est chargé sur la carte.  
 La carte doit être connectée à l'IDE et un programme doit être chargé dans l'IDE pour que cette option apparaisse dans les options du menu avancé.

Le stockage de code (code store) est la mémoire persistante de la carte qui stocke votre programme. Cette commande compacte également le stockage de code et affiche la quantité d'espace utilisé et disponible dans la console JavaScript. Son exécution peut prendre quelques secondes.

Lorsque vous travaillez avec de grands programmes et bibliothèques, il est parfois utile de savoir combien d'espace est utilisé. Cela peut vous guider si vous souhaitez réduire votre programme pour diminuer le temps de chargement ou libérer de l'espace pour du code supplémentaire.

Le stockage de code est automatiquement compacté au fur et à mesure que vous travaillez, cette commande n'est donc nécessaire que si vous avez besoin de savoir combien d'espace votre programme consomme.

### afficher les blocs d'implémentation

Lorsqu'elle est sélectionnée, les **variables** et les **blocs personnalisés** qui commencent par un « _ » (tiret bas) dans la palette de blocs seront affichés. Habituellement, ces éléments sont soit des éléments à usage avancé, soit utilisés en interne par les scripts qui les définissent.

### charger automatiquement les bibliothèques de la carte

L'un des avantages de l'éditeur MicroBlocks est qu'il essaie toujours de vous simplifier la tâche. Comme chaque microcontrôleur possède des caractéristiques, des fonctionnalités et des capacités différentes, MicroBlocks essaie automatiquement de compléter les fonctionnalités de base en chargeant diverses bibliothèques.

Voici, à titre d'exemple, deux bibliothèques chargées pour la carte micro:bit :

![](/images/fr/ide_user_guide/menu_opts_libautoload.png)

Lorsqu'elle n'est pas sélectionnée, cette option désactive cette fonctionnalité ; il vous revient alors de charger les bibliothèques requises.

### ouvrir le dossier VM sur microblocks.fun

Cette option de menu affiche la page de téléchargement du micrologiciel VM sur le site web microblocks.fun.

![](/images/fr/ide_user_guide/openvmfolder.jpg)

MicroBlocks prend en charge de nombreux appareils, mais beaucoup ne figurent pas encore dans la liste interne des appareils. N'importe lequel des fichiers de micrologiciel VM répertoriés ici peut être récupéré et téléchargé sur votre PC. De là, il peut être transféré sur la carte connectée par glisser-déposer, mettant ainsi à jour le micrologiciel de cet appareil.

### Installer le micrologiciel ESP depuis une URL

MicroBlocks prend en charge de nombreux appareils ESP, mais beaucoup ne figurent pas encore dans la liste des appareils pris en charge. Chaque fois que quelqu'un crée une VM personnalisée pour l'un d'entre eux et la stocke quelque part sur Internet, cette fonctionnalité peut être utilisée pour la récupérer et la charger sur l'appareil connecté.

![](/images/fr/ide_user_guide/menu_opts_updfwurl.png)

Une fois l'URL saisie et OK cliqué, le micrologiciel sera téléchargé et installé sur l'appareil.

Une fois la mise à jour terminée, il peut vous être demandé de rétablir la connectivité USB. Voir la section USB.

### Installer le micrologiciel ESP depuis microblocks.fun

Le site web de MicroBlocks propose plusieurs VM précompilées pour divers microcontrôleurs. Celles-ci peuvent être téléchargées et installées à l'aide de cette option.

![](/images/fr/ide_user_guide/menu_opts_updfwmbsite.png) ![](/images/fr/ide_user_guide/espfwfromwebsite.jpg)

Un menu de sélection de VM pour les cartes ESP s'affiche. Une fois la sélection effectuée, la mise à jour du micrologiciel commence. Un affichage graphique informe de la progression.

Une fois la mise à jour terminée, il peut vous être demandé de rétablir la connectivité USB. Voir la section USB.

### effacer la mémoire flash et mettre à jour le micrologiciel sur une carte ESP

Cette commande fonctionne uniquement sur les cartes équipées de puces ESP8266 et ESP32 d'Espressif. Elle efface la mémoire flash de la carte, y compris le système de fichiers et tout programme MicroBlocks existant, puis charge le dernier micrologiciel.

Un menu de sélection de cartes ESP s'affiche. Une fois la sélection effectuée, la mise à jour du micrologiciel commence. Un affichage graphique informe de la progression.

![](/images/fr/ide_user_guide/menu_opts_esp32types.png) ![](/images/fr/ide_user_guide/espfwfromwebsite.jpg)

Une fois la mise à jour terminée, il peut vous être demandé de rétablir la connectivité USB. Voir la section USB.

### activer ou désactiver le BLE

Les cartes dotées de capacités de communication BLE peuvent utiliser la connexion BLE pour faciliter l'édition du code sans fil. Cependant, dans des cas particuliers, comme l'utilisation de MicroBlocks dans des compétitions en grands groupes, l'accès aux appareils via BLE peut être difficile, voire contraire aux règles de l'événement. Cette option permet de contrôler cette fonctionnalité en vous permettant de désactiver la fonction BLE.

> Cette fonctionnalité se trouve dans le menu des paramètres avancés et ne sera visible que lorsque la carte est connectée via une connexion USB.  
>
>  Le réglage de cette option active / désactive la diffusion (advertising) BLE utilisée par la carte. Ainsi, lorsque le paramètre désactivé est actif, aucune annonce BLE n'est émise par l'appareil. Par conséquent, lorsque l'option « connecter BLE » du menu de connexion est utilisée, il se peut que vous ne voyiez aucune adresse BLE annoncée, s'il n'y a pas d'autres appareils BLE à proximité du PC utilisé pour l'édition.
{.is-warning}

## Fichier  
![](/images/fr/ide_user_guide/icon_file.png)

Le menu Fichier vous permet de gérer l'enregistrement et le chargement de projets de différentes manières.

Bien que la méthode standard consiste à écrire un script puis à l'enregistrer sur le PC, MicroBlocks prend également en charge la récupération de scripts précédemment chargés depuis les cartes connectées, ainsi que l'enregistrement et le chargement de scripts vers/depuis des URL.

![](/images/fr/ide_user_guide/menu_file.png)

### Enregistrer

Cette option ouvre une boîte de dialogue de fichiers du système d'exploitation pour sélectionner un nom de fichier et un emplacement sur le disque afin d'enregistrer le programme. L'extension de programme standard est .UBP. Si le programme a été précédemment enregistré, cet emplacement sera sélectionné automatiquement et le nom de fichier sera défini sur le nom précédemment utilisé.

Dans les cas où le nom du programme correspond à un nom de programme existant dans le répertoire, un message confirmant l'écrasement du fichier existant s'affichera.

L'opération d'enregistrement ne peut pas être utilisée pour modifier le nom d'un programme déjà existant sur le disque. Si le nom du programme est modifié pendant l'opération d'enregistrement, une NOUVELLE copie du programme portant le nouveau nom sera créée sur le disque. Le seul moyen de modifier le nom d'un programme existant déjà enregistré sur le disque est de modifier le nom existant à l'aide des fonctions de fichiers du système d'exploitation.

### Nouveau

Utilisé pour commencer à écrire un nouveau programme. S'il y a un programme chargé dans la zone de travail, un message s'affichera pour vous demander de confirmer l'effacement du projet actif.

![](/images/fr/ide_user_guide/menu_file_new_discard.png)

Après confirmation positive, une nouvelle zone de scripts vierge démarre comme indiqué ci-dessous :

![](/images/fr/ide_user_guide/menu_file_new.png)

La zone de scripts est vidée des blocs de script précédents. Toutes les bibliothèques ajoutées par l'utilisateur sont supprimées. Selon le type de carte et le réglage de l'option **charger automatiquement les bibliothèques de la carte**, certaines bibliothèques peuvent être chargées.

### Ouvrir

C'est ainsi que les projets précédemment enregistrés sur votre PC sont chargés dans la zone de travail. En plus de vos propres projets, d'autres exemples de projets dans diverses catégories peuvent être chargés.

S'il y a déjà un projet actif dans la zone de scripts, un message de confirmation s'affiche. Voir **Fichier Nouveau** ci-dessus.

Une boîte de dialogue d'ouverture de fichier s'affiche :

![](/images/fr/ide_user_guide/menu_file_open.png)

Le premier affichage est axé sur la catégorie **Exemples**, où de nombreux projets MicroBlocks pour différents microcontrôleurs et options matérielles sont présentés.

Vous pouvez accéder aux répertoires de votre propre PC en basculant vers l'onglet **Ordinateur** sur la gauche. Cela présentera la boîte de dialogue système standard d'ouverture de fichier, où vous pourrez sélectionner des projets précédemment enregistrés.

### Ouvrir depuis la carte

Une autre SUPER fonctionnalité de l'éditeur MicroBlocks est qu'il chargera un projet depuis la carte connectée, s'il n'y a aucun autre projet chargé dans l'éditeur. Pour vous assurer que l'éditeur est exempt de tout bloc de projet, sélectionnez **Nouveau** dans le menu Fichier avant d'utiliser cette fonctionnalité.

Si l'**icône de connexion n'est pas verte**, cette option sera visible dans le menu fichier. Elle ne sera pas visible si la connectivité USB est établie et que l'icône de connexion est verte.

S'il y a un projet actif dans la zone de scripts, un message de confirmation s'affiche. Voir **Fichier Nouveau** ci-dessus.

En supposant que les conditions ci-dessus soient remplies, un message vous invitant à connecter l'appareil s'affiche :

![](/images/fr/ide_user_guide/menu_file_openboard.png)

Lorsque la connexion est établie, MicroBlocks lira et chargera le projet depuis la carte connectée.

Voici un message d'affichage de progression d'une carte micro:bit, lisant un projet depuis la carte :

![](/images/fr/ide_user_guide/readingprojfromboard.jpg)

Si le projet est volumineux, vous verrez peut-être également un message indiquant le chargement du projet.

> **Notez** que les projets chargés de cette manière :  
> - ne contiendront pas les informations de **nom de projet** et de **commentaires** qui pouvaient figurer dans la version source d'origine,  
> - ne restaureront pas les blocs à leurs emplacements d'origine dans l'IDE,  
> - ne restaureront pas toutes les bibliothèques utilisées dans le programme d'origine si aucun de leurs blocs n'a été utilisé  
>
>  Le seul moyen de préserver ces informations est d'enregistrer réellement le fichier de projet sur votre PC au moment de sa création.
{.is-info}

### Options alternatives de chargement de programme / script

En plus de la commande Fichier Ouvrir décrite ci-dessus, il existe plusieurs autres façons de charger des programmes ou des scripts individuels dans l'IDE.

- **En tant qu'URL :**  
 Lorsqu'un programme est copié dans le presse-papiers en tant qu'URL, le lien résultant est copié dans le presse-papiers. Ce lien URL peut être utilisé comme référence de programme dans un document ou sur une page web. Cliquer sur ce lien URL entraîne l'exécution de l'IDE MicroBlocks avec le programme référencé chargé et prêt à être modifié ou exécuté.   
  
 Voici un lien vers le [programme BLINK](https://microblocks.fun/run/microblocks.html#project=projectName%20%27Blink%27%0A%0Amodule%20main%0Aauthor%20unknown%0Aversion%201%200%20%0Adescription%20%27%27%0A%0Ascript%2050%2050%20%7B%0AwhenStarted%0A%27%5Bdisplay%3AmbDisplayOff%5D%27%0Aforever%20%7B%0A%20%20setUserLED%20true%0A%20%20waitMillis%20200%0A%20%20setUserLED%20false%0A%20%20waitMillis%20200%0A%7D%0A%7D%0A%0A) au format URL.  
  
 Lorsque vous cliquez dessus, une session de navigateur MicroBlocks avec le programme Blink chargé démarrera. Vous pourrez ensuite modifier ou exécuter le programme. Cliquez et essayez !

> **Attention :**  
>  Chaque fois que vous travaillez avec des projets enregistrés sous forme de liens URL, le lien inclut des informations sur le type de version de MicroBlocks (version stable ou version pilote). Lorsque le lien lance une nouvelle session MicroBlocks et charge le code du projet, il le fait dans le même type de session que celui dans lequel il a été enregistré. Cela peut être différent de ce avec quoi vous travailliez au début du projet. Étant donné que les versions stables et pilotes contiennent des ensembles de fonctionnalités différents, vous pouvez rencontrer des fonctionnalités différentes.
{.is-warning}

- **En tant que fragment de script depuis le presse-papiers :**  
 Tous les scripts individuels de l'IDE peuvent être enregistrés dans le presse-papiers via les options du menu contextuel (clic droit) **copier dans le presse-papiers**, **copier dans le presse-papiers en tant qu'URL**, **copier tous les scripts dans le presse-papiers** et **copier tous les scripts dans le presse-papiers en tant qu'URL**.  
 Ces fragments peuvent ensuite être COLLÉS dans l'IDE pour être modifiés.  
  
 Voici un fragment de script pour le script Blink : copiez-le et collez-le dans l'IDE.  
  
 `GP Script script 454 51 { whenStarted '[display:mbDisplayOff]' forever { setUserLED true waitMillis 200 setUserLED false waitMillis 200 } }`

- **En tant que fichier image au format PNG, intégrant le programme ou le script :**  
 Les fichiers PNG prennent en charge une option d'en-tête intégré, dans lequel le corps d'un programme ou d'un script individuel peut être placé. Cela se fait en sélectionnant les options du menu contextuel (clic droit) **enregistrer une image du script** ou **enregistrer une image de tous les scripts visibles**. Les fichiers PNG résultants peuvent ensuite être glissés/déposés sur l'IDE. Cela chargera le programme intégré, prêt à être utilisé.   
Voici une image du programme Blink qui intègre le code réel. Faites-la glisser vers l'IDE.  
 ![](/images/fr/ide_user_guide/code_blinkprogram.png)

**REMARQUE :** Toutes les options ci-dessus préserveront les bibliothèques utilisées par les programmes et les restaureront lors du chargement.

> **Programmes intégrés dans des images PNG :**  
>  Certains logiciels de traitement d'images / multimédia ne préservent pas toujours le formatage interne des fichiers PNG. Ceux-ci peuvent abandonner ou supprimer les sections d'en-tête intégrées contenant le code du programme, entraînant un échec de la restauration des programmes / scripts.
{.is-warning}

### Enregistrer

Une fois qu'un projet est prêt, il doit être enregistré sur votre PC.

La sélection de **Enregistrer** affichera une boîte de dialogue de fichier système, dans laquelle vous pourrez donner un nom au programme, attribuer un emplacement et l'enregistrer sur votre PC.

![](/images/fr/ide_user_guide/menu_file_save_75p.png)

> Il n'y a pas d'emplacement ou d'option d'enregistrement de fichier préconfiguré dans MicroBlocks.  
>  La désignation des emplacements de fichiers sur le PC relève de votre responsabilité.  
>  Une fois qu'un emplacement d'ENREGISTREMENT ou de CHARGEMENT a été spécifié, il sera mémorisé  
>  lors des sessions d'édition suivantes.
{.is-warning}

## Fichier Avancé  
![](/images/fr/ide_user_guide/icon_file.png)

![](/images/fr/ide_user_guide/menu_fileadv_zoom.png)

### Copier l'URL du projet dans le presse-papiers

L'un des moyens d'enregistrer ou de transférer le projet vers un autre environnement d'édition / de publication est de l'exporter sous forme d'URL.

Lorsque cette option est sélectionnée, une copie du projet au format URL est placée dans le presse-papiers. Vous trouverez ci-dessous un exemple du programme BLINK.UBP enregistré sous forme d'URL :

`https://microblocks.fun/run/microblocks.html#project=projectName%20%27Blink%27%0A%0Amodule%20main%0Aauthor%20unknown%0Aversion%201%200%20%0Adescription%20%27%27%0A%0Ascript%2050%2050%20%7B%0AwhenStarted%0A%27%5Bdisplay%3AmbDisplayOff%5D%27%0Aforever%20%7B%0A%20%20setUserLED%20true%0A%20%20waitMillis%20200%0A%20%20setUserLED%20false%0A%20%20waitMillis%20200%0A%7D%0A%7D%0A%0A`

Le format URL peut être décomposé en plusieurs parties :

1. Protocole (https) : Cela indique que la connexion au site web est sécurisée et chiffrée.
2. Domaine (microblocks.fun) : C'est l'adresse du site web qui héberge l'application MicroBlocks.
3. Chemin (/run/microblocks.html) : Cela spécifie l'emplacement d'un fichier spécifique sur le site web. Dans ce cas, il pointe vers le répertoire « run », puis vers le fichier « microblocks.html ». Ce fichier contient les fonctionnalités principales de l'éditeur en ligne MicroBlocks.  
 Différentes versions de l'IDE MicroBlocks (version stable vs versions pilotes) ont des chemins différents pour l'IDE. Ainsi, lorsque vous enregistrez dans l'un de ces environnements, l'URL générée pointera vers la version à partir de laquelle le programme a été enregistré.
4. Fragment (#project=projectName...) : Cette partie n'affecte pas le chargement de la page, mais fournit des informations supplémentaires dans la page web elle-même. On l'appelle un fragment ou un hachage (hash). Voici comment il se décompose :
  - **#** : Ce symbole indique le début du fragment.
  - **project** : Ce mot-clé indique au programme MicroBlocks de se concentrer sur la section « project ».
  - **=projectName** : Cela attribue une valeur (probablement remplacée par le nom réel du projet) à la section « project ». Ici, le nom du projet est BLINK.
5. Partie cachée : Données du projet encodées  
 Le texte restant après #project=projectName correspond aux données encodées liées au projet MicroBlocks lui-même.

> L'enregistrement de projets de cette manière peut entraîner des chaînes d'URL extrêmement longues, en fonction de la taille du projet et des bibliothèques utilisées. Parfois, il peut être utile d'utiliser un service de raccourcissement d'URL. Voici la version courte de l'exemple BLINK utilisé précédemment, créée via le service web [T.LY](http://T.LY) : [https://t.ly/dtF9d](https://t.ly/dtF9d) (peut ne pas être permanent)   
>
>  La gestion des URL varie selon le navigateur utilisé. De plus, différents environnements d'édition de documents peuvent imposer une limite aux chaînes d'URL utilisées.  
>
> **Longueur maximale d'une URL dans différents navigateurs :**  
>  La plupart des navigateurs web affichent l'URL d'une page web dans la barre d'adresse. Il existe une limite à la longueur de l'URL en fonction du navigateur utilisé. Voici les détails.  
>
> **Google Chrome** – Google Chrome autorise une longueur maximale de l'URL de 2 Mo (2 097 152 caractères).  
>
> **Mozilla Firefox** – Dans Firefox, la longueur de l'URL peut être illimitée, mais en pratique, après 65 536 caractères, la barre d'adresse n'affiche plus l'URL.  
>
>  **Edge** – Edge autorise une longueur d'URL maximale de 2083 caractères, mais pas plus de 2048 caractères dans la partie chemin de l'URL.  
>
>  **Opera** – Opera autorise une longueur d'URL illimitée.  
>
>  **Safari** – La longueur maximale de l'URL dans Safari est de 80 000 caractères ; au-delà de cette limite, la page affiche une erreur.  
>
>  **Apache (Serveur)** – Apache autorise une longueur d'URL maximale de 4000 caractères, après quoi il renvoie un message d'erreur.
{.is-warning}

### exporter les fonctions en tant que bibliothèque

Lorsque des blocs personnalisés sont créés dans un projet, ils sont normalement enregistrés dans le cadre du fichier de projet utilisateur avec une extension UBP.

Si, toutefois, il est souhaitable de créer une bibliothèque à partir des blocs personnalisés, et de les enregistrer et les charger indépendamment en tant que code de bibliothèque (avec une extension UBL), ils devront alors être exportés du script et enregistrés dans un fichier séparé.

Cette sélection permet de le faire.

Elle affichera une fenêtre de dialogue, dans laquelle le nom de la bibliothèque peut être attribué et enregistré. Le nouveau fichier aura une extension UBL.

![](/images/fr/ide_user_guide/menu_file_explib.png)

> Pour plus d'informations spécifiques sur **comment créer une bibliothèque**, reportez-vous à l'élément du menu WIKI : **Créer une nouvelle bibliothèque**.
{.is-info}

## Nom du projet

![](/images/fr/ide_user_guide/menu_iconbar_projectname.jpg)

Affiche le nom du projet dans la zone de scripts.  
 Le nom du projet est généralement attribué lorsqu'un projet est enregistré sur un PC. Lors du chargement suivant, ce nom sera affiché ici.

Cependant, lorsque les projets sont chargés sur un microcontrôleur, le nom du projet, ainsi que d'autres informations comme les commentaires, ne sont pas inclus. Par conséquent, si la fonctionnalité **ouvrir depuis la carte** est utilisée ultérieurement pour importer un projet à partir d'une carte connectée, le nom du projet ne sera pas connu et ne sera pas affiché ici.

## Indicateur de synchronisation

![](/images/fr/ide_user_guide/menu_iconbar_synch.png)

À mesure que de nouveaux programmes sont chargés dans l'IDE ou que des scripts existants sont modifiés, cet indicateur montre la progression de la synchronisation avec la carte à microcontrôleur connectée. Normalement, il s'agit d'un processus très rapide et l'icône n'est pas visible. Cependant, lorsque des scripts / bibliothèques nouveaux ou supplémentaires sont chargés dans l'IDE ou que l'un des blocs existants est modifié, cet indicateur peut apparaître et afficher la progression de la synchronisation des blocs avec la carte à microcontrôleur connectée.

> Notez que tant que cette icône est visible, vous ne pourrez effectuer aucune modification dans l'IDE, jusqu'à ce que l'activité soit terminée.
{.is-warning}

## Graphique

![](/images/fr/ide_user_guide/menu_iconbar_graph.png)

**Graphique** ouvre une fenêtre graphique utilisée par le bloc **graph** pour tracer des données. (Pour plus de détails, voir la description du [bloc Graph](/fr/reference_manual/output#graph) dans le manuel de référence.)

## Connexion

![](/images/fr/ide_user_guide/menu_iconbar_connect.png)

L'**icône Connexion** permet d'afficher un menu qui répertorie les différentes options de connectivité prises en charge :

- **connecter** - les **ports USB** du système auxquels des cartes sont connectées,
- **connecter (BLE)** - les appareils avec **prise en charge de la connectivité BLE**,
- **ouvrir Boardie** - notre nouvel appareil virtuel **BOARDIE**.

![](/images/fr/ide_user_guide/menu_connect.png)

Il existe également l'option **Ouvrir Boardie** pour se connecter à la carte virtuelle Boardie.

Depuis la **version pilote 1.2.52 VM 216 (janv. 2024)**, MicroBlocks a commencé à prendre en charge les activités de programmation via une **connexion BLE (Bluetooth Low Energy)**, permettant ainsi une programmation sans fil (sans câble USB). Cette fonctionnalité est prise en charge sur toutes les cartes sur lesquelles les communications BLE sont implémentées.  
 Reportez-vous aux [Détails Bluetooth](/fr/ide/#connect) pour plus d'informations.

### Processus de connexion USB

Lorsque vous cliquez sur **connecter (USB)**, un menu des ports USB du système s'affiche, avec la liste de tous les appareils connectés en USB sur le PC.

![](/images/fr/ide_user_guide/menu_connect-usb.png)

La sélection d'une entrée et le clic sur **Connecter** établiront une connexion avec la carte correspondante.

### Processus de connexion BLE

Lorsque vous cliquez sur **connecter (BLE)**, un menu des ports BLE du système s'affiche, avec la liste de tous les appareils à portée du PC sur lesquels un micrologiciel BLE est chargé.

![](/images/fr/ide_user_guide/menu_connect-ble.png)

Notez le **code à trois lettres** affiché avec l'entrée MicroBlocks :

![](/images/fr/ide_user_guide/menu_connect-ble-detail.png)

**YZM - Paired** indique qu'un microcontrôleur doté d'un micrologiciel compatible BLE a été détecté et annoté pour vous. S'il y a plusieurs appareils dotés de capacités similaires, ils seront tous répertoriés ici avec différents codes à trois lettres attribués.

**Remarque :** La vidéo ci-dessous provient d'un appareil avec un identifiant BLE différent (HAP), par opposition à celui mentionné dans la description ci-dessus (YZM).

<video controls>
  <source type="video/mp4" src="/images/fr/ide_user_guide/blename.mp4">
</video>

Vidéo Adobe

Les mêmes codes à trois lettres s'affichent également sur l'écran LED du microcontrôleur lors de la mise sous tension. Cela peut être utilisé pour localiser le bon appareil avec lequel une connexion BLE sera établie.

La sélection d'une entrée et le clic sur **Associer** (Pair) établiront une connexion BLE avec la carte correspondante.

### Connexion établie

Une fois la connexion réussie, l'icône USB se transforme en une icône avec un fond circulaire vert :  
 ![](/images/fr/ide_user_guide/icon_usb_connected.png).

Une autre façon de confirmer l'état de la connexion de MicroBlocks consiste à cliquer sur l'onglet du navigateur pour l'IDE MicroBlocks. Selon la connectivité USB ou BLE établie, vous verrez l'un des deux affichages ci-dessous :

![g](/images/fr/ide_user_guide/menu_connect-usb-detail.png) ![](/images/fr/ide_user_guide/menu_connect-ble-detail2.png)

Il est important de prêter attention à l'état de cette icône. MicroBlocks dispose de nombreux processus automatisés internes pour vous faciliter la vie lorsque vous travaillez dans l'éditeur. La mise à jour et la synchronisation automatiques du code du projet sur l'appareil connecté en font partie. Cela n'est possible que lorsque l'icône est en mode vert.

De temps en temps, pour diverses raisons, la connexion à la carte peut être interrompue. À ces moments-là, l'icône n'affichera pas le cercle vert. Si vous rencontrez cette situation, l'édition des programmes doit être suspendue et la raison de la déconnexion doit être recherchée.

> Il est conseillé de ne pas développer ou dépanner des programmes lorsque la connexion à l'appareil connecté est interrompue, ce qui est indiqué par l'absence du cercle vert autour de l'icône USB.
{.is-warning}

## Informations sur la connectivité BLUETOOTH

> **Prise en charge de la connexion BLE :**  
>  La prise en charge de la connectivité BLE est une nouvelle fonctionnalité de MicroBlocks, introduite à partir de la **version pilote 1.2.52 VM 216 (janv. 2024).**
{.is-info}

La connectivité BLE vous permet de travailler sans être relié par câble au PC sur lequel l'IDE MicroBlocks s'exécute. Normalement, votre microcontrôleur est connecté à votre PC via le câble USB, qui fournit l'alimentation nécessaire et permet les activités de programmation fournies par l'IDE. Cette connexion nécessite également que votre microcontrôleur soit situé à portée de câble de votre PC.

Lorsque vous vous connectez via BLE, l'idée est de se débarrasser de la connexion par câble USB et d'avoir la possibilité d'éloigner l'appareil programmé du PC. Avec la technologie Bluetooth, cela se traduit par une distance théorique d'environ 100 m (300 pieds). Plus vraisemblablement, la distance pratique sans aucun obstacle se situera autour de 25 m (75 pieds). Néanmoins, c'est assez loin du PC utilisé pour programmer le microcontrôleur.

Avec l'avantage de la distance survient un nouveau problème : alimenter le microcontrôleur loin du PC. Sans le câble USB, qui fournissait l'alimentation, vous devez maintenant utiliser une autre source d'alimentation. Cela peut prendre la forme d'une connexion d'alimentation USB ou d'une batterie connectée au microcontrôleur. De nombreux kits de projets fournissent également leurs propres options d'alimentation indépendantes.

Nous présentons plusieurs options de connexion de batterie ci-dessous :

![](/images/fr/ide_user_guide/mbpower-aaa_batterybox.png) ![](/images/fr/ide_user_guide/mbpower-18650.jpg) ![](/images/fr/ide_user_guide/mbpower-barreljack.png)

Si vous ne vous êtes jamais connecté via BLE auparavant, il est possible que le micrologiciel de votre appareil ne dispose pas de la prise en charge BLE configurée. Par conséquent, vous devez mettre à jour votre micrologiciel vers la version minimale indiquée ci-dessus. Cette mise à jour du micrologiciel doit se faire via une connexion USB.

Il est également possible qu'en raison de restrictions de mémoire, la connectivité BLE ne soit pas fournie pour votre appareil. C'est le cas du micro:bit v1. Vous pouvez toujours utiliser la connexion USB ou passer à une carte plus performante.

Une fois que vous aurez mis à jour votre carte pour prendre en charge le BLE, toutes vos futures mises à jour de programme pourront être effectuées via une connexion BLE.

## Boutons Démarrer / Arrêter

![](/images/fr/ide_user_guide/menu_iconbar_runstop.png)

À l'extrémité droite de la barre de menus principale se trouvent les deux icônes **Démarrer** et **Arrêter**, qui servent à contrôler l'exécution du programme.

### Démarrer

MicroBlocks est toujours en direct ; vous pouvez cliquer sur des blocs ou des scripts individuels pour les exécuter sans cliquer sur le bouton Démarrer.

La fonction principale du bouton Démarrer est de simuler la mise sous tension de l'appareil en démarrant tous les scripts avec **au démarrage** (`when started`) et tous les scripts **quand <condition>** (`when <condition>`).

### Arrêter

L'icône ARRÊTER arrête l'exécution du projet. Toutes les variables sont désallouées. Tous les scripts avec **au démarrage** et **quand <condition>** sont arrêtés.

Le projet chargé sur votre carte reste intact. En fait, vous pouvez la déconnecter, l'alimenter à partir d'une source externe et exécuter votre projet indépendamment de l'éditeur.

## Ouvrir Boardie

![](/images/fr/ide_user_guide/boardiescrn.png)

Boardie est la nouvelle fonctionnalité de carte virtuelle de MicroBlocks. Désormais, même sans carte physique connectée à l'ordinateur, il est possible d'explorer la programmation avec MicroBlocks en utilisant Boardie.

Boardie émule :

- une carte virtuelle dotée d'un écran TFT de taille 240x240 avec 64K couleurs. En utilisant les bibliothèques standard TFT et Turtle, vous pouvez afficher du texte et des graphiques sur Boardie.
- un stockage de 5 Mo utilisant la fonctionnalité LocalStorage du navigateur, accessible via la bibliothèque Files
- les boutons A, B et A+B
- un haut-parleur, accessible via la bibliothèque Tone

**Fonctionnalités des catégories de blocs** prises en charge par Boardie :

| **Catégorie de blocs** | **Pris en charge** | **Non pris en charge** |  |  |
| --- | --- | --- | --- | --- |
| **Sortie** | tous |  |  |  |
| **Entrée** | tous<br>sauf : | BLE id<br>BLE connected |  |  |
| **Broches** | non |  |  |  |
| **Comm** | non |  |  |  |
| **Contrôle** | tous |  |  |  |
| **Opérateurs** | tous |  |  |  |
| **Variables** | tous |  |  |  |
| **Données** | tous |  |  |  |
| **Mes blocs** | tous |  |  |  |
|  |  |  |  |  |
| **BIBLIOTHÈQUES** | Tone<br>Graphics and Displays / TFT<br>Graphics and Displays / Turtle<br>Other/Files |  |  |  |

> Actuellement, Boardie est en cours de développement et ses capacités évoluent constamment. Nous documenterons Boardie intégralement lorsqu'il sera stabilisé dans une version.
{.is-info}

# Travailler avec des scripts

Étant donné que la zone de scripts est la partie la plus utilisée de l'éditeur, il est utile de mentionner les opérations et les conventions d'utilisation propres à cette zone.

L'un des points clés à garder à l'esprit lorsque vous travaillez avec des scripts est la quantité variable de mémoire disponible dans les différentes cartes à microcontrôleur. Pour s'adapter à la plupart des cartes que nous prenons en charge, il existe une limite à la taille d'un script individuel. Celle-ci est fixée à environ 1000 octets. La quantité utilisée par n'importe quel script peut être vérifiée avec la commande du menu de bloc [**afficher les octets compilés**](/fr/ide#show-compiled-bytes). De même, la taille totale du programme peut être vérifiée à l'aide de l'option du menu des paramètres MicroBlocks (engrenage) [**afficher la taille du programme sur la carte**](/fr/ide/#show-program-size-on-board).

## Opérations sur les blocs

Les blocs placés dans la zone de scripts peuvent être déplacés librement avec la souris.  
 De plus, il existe diverses opérations que vous pouvez effectuer sur les blocs et les scripts placés ici.

### Commandes clavier

Les blocs peuvent être manipulés par des commandes clavier, ainsi que par la souris et les menus contextuels (clic droit) des blocs.

Les **raccourcis clavier** sont utilisés avec les combinaisons des touches **CONTRÔLE (CTRL)** et **MAJUSCULE (SHIFT)** :

- **CONTRÔLE** signifie dupliquer
- **MAJUSCULE** signifie « extraire ou dupliquer un seul bloc »  
 (c'est-à-dire pas tous les blocs de la séquence en dessous)
- **Glisser** (sans modificateur) extrait le bloc et tous les blocs en dessous, comme toujours
- **Contrôle-glisser** équivaut à « tout dupliquer »
- **Majuscule-glisser** équivaut à « extraire le bloc »
- **Contrôle-majuscule-glisser** équivaut à « dupliquer le bloc »

### glisser-déposer

Comme mentionné ci-dessus, le mouvement par glisser-déposer des blocs est très familier à presque tous ceux qui ont passé du temps avec des environnements de développement par blocs (Scratch, SNAP!, MakeCode, etc.).

<video width="320" loop autoplay>
  <source type="video/mp4" src="/images/fr/ide_user_guide/dragdrop.mp4">
</video>

Ce qui est différent et très agréable dans MicroBlocks, c'est qu'un bloc sur lequel vous cliquez obtient une belle **ombre portée** qui le met en valeur par rapport à l'arrière-plan. Cet **effet 3D** permet de percevoir facilement que le bloc ciblé est en fait en mouvement, **flottant** au-dessus de la surface de la zone de scripts, même au-dessus d'autres blocs de script.

![](/images/fr/ide_user_guide/menu_op_float.png)

### aimantation des blocs

À mesure que des blocs simples ou des groupes de blocs déplacés avec la souris s'approchent d'autres blocs à proximité, une **ligne jaune horizontale** apparaît, désignant un point d'aimantation (d'accrochage).

![](/images/fr/ide_user_guide/menu_op_snap.png)

Si vous relâchez la souris à ce moment-là, les blocs sous la souris s'**aimanteront** aux blocs situés de l'autre côté de la ligne jaune.

![](/images/fr/ide_user_guide/menu_op_snapped.png)

## Menu contextuel (clic droit) des blocs

Un clic droit sur n'importe quel bloc au sein d'un groupe de blocs (script) affichera un **menu au niveau du bloc**.

![](/images/fr/ide_user_guide/menu_op_blockmenu.png)

Le contenu de ce menu dépendra du réglage du **mode avancé**.

### dupliquer

En le sélectionnant, vous ferez une copie du seul bloc sur lequel la souris est positionnée.

Certains blocs (blocs en C, blocs SI/IF) peuvent contenir un ensemble d'autres blocs à l'intérieur.  
 Lorsque la duplication est appliquée à l'un de ces blocs, le groupe entier est dupliqué.  
 Dans l'exemple ci-dessous, le bloc en C **répéter** (`repeat`) est dupliqué, et la duplication crée une copie complète du bloc `repeat` et des blocs qu'il contient.

![](/images/fr/ide_user_guide/menu_op_dup.png)

### tout dupliquer

Cette option est similaire à dupliquer, à la différence qu'elle duplique tous les blocs situés sous celui sélectionné.  
 D'après l'exemple que nous utilisons, cliquer sur le bloc **repeat** et sélectionner tout dupliquer dupliquera le bloc `repeat` et tous les blocs en dessous.

![](/images/fr/ide_user_guide/code_menu_op_dupall.png)

Là encore, le point à retenir est que si les « blocs en dessous » se trouvent uniquement à l'intérieur d'un bloc en C, alors « tout dupliquer » est limité à ce bloc en C.

![](/images/fr/ide_user_guide/code_menu_op_dupallinc.png)

Le deuxième exemple montre ce qui se passe lorsque vous cliquez sur le premier bloc à l'intérieur du bloc `repeat`.  
 Seuls les blocs à l'intérieur du bloc `repeat` sont dupliqués, mais pas le bloc `repeat` englobant.

### extraire le bloc

L'un des inconvénients de la programmation par blocs est qu'il est assez fastidieux de manipuler des blocs individuels situés au milieu d'un groupe de blocs.

MicroBlocks est l'un des rares IDE qui gère cela très élégamment, en fournissant un moyen d'**extraire** un bloc d'un groupe de blocs.

![](/images/fr/ide_user_guide/menu_op_extract.png)

Lorsque vous cliquez dessus, le bloc cible (ou groupe de blocs) sera extrait et attaché au pointeur de la souris pour être déplacé et placé ailleurs.

![menu_op_extracted.png](/images/fr/ide_user_guide/menu_op_extracted.png)

> Notez que le processus d'extraction n'est ni réversible ni annulable. Essayez de mémoriser le point d'extraction par sécurité.
{.is-info}

### aide

Le bloc d'aide fournit un lien vers la page WIKI qui décrit le bloc cible. La page web s'ouvre dans un nouvel onglet et se positionne automatiquement sur le bloc sélectionné.

### copier dans le presse-papiers

C'est une opération très pratique qui place une copie des ensembles de blocs sélectionnés dans le presse-papiers.

Ceux-ci peuvent ensuite être collés non seulement dans le même projet, mais aussi entre différents projets.  
 Il est même possible de copier/coller entre différentes instances de l'éditeur MicroBlocks (version navigateur ou version autonome).

Cette opération possède une paire associée, **copier tous les scripts dans le presse-papiers**, qui est accessible lorsque vous cliquez sur l'arrière-plan de la zone de scripts. Celle-ci copie tous les scripts du projet.

### copier dans le presse-papiers en tant qu'URL

C'est une fonctionnalité principalement utilisée pour intégrer des programmes MicroBlocks dans des compositions de pages web, car le format est encodé en URL. Voici un exemple du programme utilisé ci-dessus :

![](/images/fr/ide_user_guide/code_menu_op_url_sample.png)

Et voici le même programme enregistré au format URL :

[https://microblocks.fun/run/microblocks.html#scripts=GP Scripts script 454 96 { whenStarted setUserLED true }](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20454%2096%20%7B%0AwhenStarted%0AsetUserLED%20true%0A%7D%0A%0A)

> Bien que cet exemple d'enregistrement d'URL concerne un très petit programme (seulement deux blocs) et que la version URL ne fasse qu'environ une ligne, un programme réel sera d'une taille considérablement plus grande et sa version URL sera également d'une longueur considérable.
{.is-warning}

### enregistrer une image du script

C'est une autre opération pratique pour faire une copie image du script ou du bloc sélectionné. L'image sera enregistrée au format PNG et contiendra le code du script ou du bloc.

Cette opération possède une paire associée, **enregistrer une image de tous les scripts**, qui est accessible lorsque vous cliquez sur l'arrière-plan de la zone de scripts. Celle-ci crée une image de tous les scripts du projet.

La taille de l'image enregistrée est contrôlée par l'option **définir l'échelle des scripts exportés** dans le menu affiché lorsque vous faites un clic droit sur la zone de l'IDE.

L'étape suivante consiste à afficher une boîte de dialogue de fichier système, dans laquelle vous pouvez désigner l'emplacement d'enregistrement sur votre PC.

### enregistrer une image du script avec résultat

Vous ne verrez cette option que si **afficher les blocs avancés** dans le menu MicroBlocks (engrenage) est sélectionné.

Comme pour l'autre option « enregistrer une image du script », celle-ci crée une copie image du script ou du bloc sélectionné. Cependant, avant que la capture d'écran ne soit prise, le contenu du bloc / script est exécuté et le résultat, s'il est affiché, est inclus dans la capture. De nombreux exemples fournis dans le manuel de référence sont produits avec cette option.

Voici une séquence d'images démontrant cette opération.

![](/images/fr/ide_user_guide/menu_op_saveresult1.png)

![](/images/fr/ide_user_guide/menu_op_saveresult2.png)

Une boîte de dialogue de fichier système s'affiche et vous pouvez désigner l'emplacement d'enregistrement sur votre PC.

> **REMARQUE :** Cette opération attend que le premier résultat soit produit ou que l'exécution du script soit terminée avant de prendre la capture. Par conséquent, il n'est PAS possible de prendre des photos de scripts où des boucles longues ou infinies sont actives. De même, s'il y a plusieurs points d'affichage dans le script, seul le **premier** sera capturé.
{.is-warning}

Découvrez cette version de l'exemple utilisé jusqu'à présent.

![](/images/fr/ide_user_guide/code_menu_op_saveresloop.png)

Comme il y a une **boucle infinie (`forever`) avant l'affichage `say`**, le script ne se termine jamais, le message `say` n'est jamais affiché et l'opération **enregistrer une image du script avec résultat** ne parvient jamais à enregistrer l'image.

Regardez maintenant cette version de l'exemple :

![](/images/fr/ide_user_guide/code_menu_op_saveresloop2.png) ![menu_op_saveresult3.png](/images/fr/ide_user_guide/menu_op_saveresult3.png)

L'image de gauche est le code du script. L'image de droite est le résultat de l'exécution tel qu'il apparaît dans l'IDE pendant l'exécution réelle.

Lorsque ce script s'exécute, il rencontre le premier **say** et affiche le résultat « Start script! ». Cela amène l'**option d'enregistrement** à l'intercepter et à procéder immédiatement à l'enregistrement de cette combinaison. Pendant ce temps, le script poursuit son exécution et le deuxième bloc **say** affiche son message et écrase le précédent. Comme cela se produit très rapidement l'un après l'autre, vous ne remarquerez pas le premier résultat `say`, mais vous verrez le résultat final `say` comme indiqué sur l'image de droite. Cependant, le deuxième affichage de résultat « MicroBlocks is great! » ne sera jamais capturé dans le fichier image enregistré.

> **N'OUBLIEZ PAS :** Les deux opérations d'enregistrement décrites ci-dessus fonctionnent au niveau d'un bloc individuel, ainsi que sur une séquence de blocs ou des scripts entiers.
{.is-info}

### afficher les instructions

Vous ne verrez cette opération que si **afficher les blocs avancés** dans le menu MicroBlocks est sélectionné.

![](/images/fr/ide_user_guide/menu_op_instructions.png)

### afficher les octets compilés

Vous ne verrez cette opération que si **afficher les blocs avancés** dans le menu MicroBlocks est sélectionné.

![](/images/fr/ide_user_guide/menu_op_compiled.png)

La partie la plus importante de cette information est la première ligne, où le nombre d'octets compilés est affiché. Cette information est importante, car les scripts MicroBlocks ont une limitation de taille en raison de la taille limitée de la mémoire des microcontrôleurs. La taille maximale en octets compilés pour un script ne doit pas dépasser 1000 octets.

### trouver les utilisations de ce bloc

Cette opération répertorie toutes les occurrences du bloc sélectionné dans l'ensemble du script, y compris les blocs personnalisés et les bibliothèques.

![](/images/fr/ide_user_guide/findusers.png)

Lorsque vous cliquez sur un élément de la liste de résultats affichant les occurrences, la section de programme spécifique contenant ce bloc particulier s'affiche et le bloc clignote quelques fois avant de s'arrêter.

### trouver les accesseurs de variable

Deux versions spéciales du bloc « trouver » sont utilisées conjointement avec les variables : **accesseurs et modificateurs.** Lorsque vous faites un clic droit sur une variable, le menu suivant s'affiche avec les options de recherche.

![](/images/fr/ide_user_guide/menu_vars_find.png)

Cette opération répertorie toutes les occurrences d'utilisation du bloc variable dans l'ensemble du script, y compris les blocs personnalisés et les bibliothèques.

![](/images/fr/ide_user_guide/findaccessors.png)

Lorsque vous cliquez sur un élément de la liste de résultats affichant les occurrences, la section de programme spécifique contenant ce bloc particulier s'affiche et le bloc clignote quelques fois avant de s'arrêter.

### trouver les modificateurs de variable

Cette opération répertorie toutes les occurrences du bloc variable où la valeur est modifiée dans l'ensemble du script, y compris les blocs personnalisés et les bibliothèques.

![](/images/fr/ide_user_guide/findmodifiers.png)

Lorsque vous cliquez sur un élément de la liste de résultats affichant les occurrences, la section de programme spécifique contenant ce bloc particulier s'affiche et le bloc clignote quelques fois avant de s'arrêter.

### afficher la définition du bloc

Ce bloc permet d'afficher le contenu des blocs personnalisés écrits par les utilisateurs, ainsi que de n'importe quel bloc de bibliothèque écrit dans MicroBlocks. Certains blocs de bibliothèque sont implémentés à l'aide de code écrit à un niveau inférieur. Ceux-ci ne peuvent pas être affichés et, lorsque vous cliquez dessus, n'afficheront pas l'option permettant d'afficher la définition du bloc.

### supprimer le bloc

Cela supprime le bloc ou le script cible. Les blocs ou scripts peuvent également être supprimés en les faisant simplement glisser **dans la zone de la palette de blocs.**

> **Attention, actuellement SUPPRIMER est définitif.**
{.is-warning}

## Menu contextuel (clic droit) de la zone de scripts

Le dernier menu que vous pouvez rencontrer en travaillant dans la zone de scripts est celui qui s'affiche lorsque vous faites un clic droit sur la surface.

![](/images/fr/ide_user_guide/menu_op_areamenu.png)

### définir la taille des blocs

Lorsque **définir la taille des blocs** est sélectionné, un menu de tailles de blocs s'affiche. La dernière sélection de taille de bloc utilisée sera cochée.

![](/images/fr/ide_user_guide/menu_op_blocksizeselection.png)

![](/images/fr/ide_user_guide/menu_op_blocksizemenu.png)

Les tailles de blocs seront ajustées en fonction de la sélection que vous avez effectuée.

Voici les résultats des sélections à 100 % et à 250 %.

![](/images/fr/ide_user_guide/menu_op_blocksize100.png)

![](/images/fr/ide_user_guide/menu_op_blocksize250.png)

### annuler le déplacement (ctrl-Z)

Annule le tout dernier déplacement de bloc effectué. Les modifications (copier, supprimer et coller) ne comptent pas comme des déplacements. Les déplacements sont essentiellement limités aux changements d'emplacement de bloc effectués avec un clic de souris.

En fait, s'il n'y a eu aucun déplacement de bloc ou de script lorsque vous avez fait un clic droit sur la zone de script, l'option d'annulation du déplacement n'est pas affichée dans le menu.

### nettoyer

Organise les segments de script et les blocs isolés à l'écran selon une disposition de haut en bas et de gauche à droite sur le côté gauche de la zone de scripts. Les blocs sont disposés sur plusieurs colonnes déterminées par la largeur de la zone de l'IDE.

Cette opération ne peut pas être annulée !

### copier tous les scripts dans le presse-papiers

C'est la paire complémentaire de l'opération **copier dans le presse-papiers**. Alors que l'autre ne copiait que le bloc ou le script cible, celle-ci copie tous les scripts du projet.

### copier tous les scripts dans le presse-papiers en tant qu'URL

C'est une fonctionnalité principalement utilisée pour intégrer des programmes MicroBlocks dans des compositions de pages web, car le format est encodé en URL. Voici un exemple du programme utilisé ci-dessus :

![](/images/fr/ide_user_guide/code_menu_op_url_sample.png)

Et voici le même programme enregistré au format URL :

[https://microblocks.fun/run/microblocks.html#scripts=GP Scripts script 454 96 { whenStarted setUserLED true }](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0A%0Ascript%20454%2096%20%7B%0AwhenStarted%0AsetUserLED%20true%0A%7D%0A%0A)

> Bien que cet exemple d'enregistrement d'URL concerne un très petit programme (seulement deux blocs) et que la version URL ne fasse qu'environ une ligne, un programme réel sera d'une taille considérablement plus grande et sa version URL sera également d'une longueur considérable.
{.is-warning}

### enregistrer une image de tous les scripts

C'est la version complémentaire de l'opération **enregistrer une image du script**. Au lieu d'un seul bloc ou script, celle-ci créera une image de tous les scripts VISIBLES dans la zone de scripts au format PNG. Vous pouvez utiliser la commande **définir la taille des blocs** ci-dessus pour ajuster la taille des blocs, au cas où ils ne tiendraient pas dans la zone visible.

> Veuillez noter que si vous avez beaucoup de scripts, il se peut qu'il ne soit pas possible de les rendre tous visibles.
{.is-warning}

### définir l'échelle des scripts exportés

Contrôle la taille des blocs et les résolutions des scripts enregistrés. La valeur par défaut est de 200 %.

![](/images/fr/ide_user_guide/menu_exportedsize.png)

---

En plus de la souris et des barres de défilement de la fenêtre, les touches fléchées du clavier permettent de faire défiler l'écran lorsque vous travaillez dans cette zone.

## Glossaire

| Terme | Définition |
| --- | --- |
| **Blocs personnalisés** | Un ensemble de scripts développés par l'utilisateur pour réaliser une fonctionnalité spécifique.<br>On peut aussi parler de fonction personnalisée. |
| **Script** | Une pile unique de blocs. |
| **Bibliothèque** | Scripts à usage spécifique fournis avec MicroBlocks pour gérer diverses<br>fonctionnalités des microcontrôleurs, ainsi que pour améliorer les capacités standard de MicroBlocks. |
| **Projet** | Une combinaison de Scripts, de Blocs personnalisés et de Bibliothèques. |
