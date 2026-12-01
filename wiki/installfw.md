---
title: Installer le micrologiciel (Firmware) MicroBlocks
description: 
published: true
date: 2026-12-01T00:54:45.869Z
tags: 
editor: markdown
dateCreated: 2025-03-03T09:26:29.606Z
---
## Micrologiciel (Firmware) MicroBlocks

En général, il existe deux versions du micrologiciel dans le système MicroBlocks :

- La version standard (Standard release)
- La version pilote (Pilot version)

Selon la manière dont vous choisissez d'exécuter l'éditeur MicroBlocks, le micrologiciel correspondant sera utilisé lors d'une mise à jour du micrologiciel. Dans l'image ci-dessous, nous montrons les deux différentes versions de MicroBlocks et comment vous pouvez les EXÉCUTER :

![](/images/fr/howto/mbrunoptions.png)

### Version standard

Le micrologiciel standard de MicroBlocks est publié environ deux fois par an. Cette version est accessible via l'option de menu **Run** de la page Web à l'adresse [https://microblocks.fun/download](https://microblocks.fun/download).

Vous pouvez confirmer que vous exécutez la version standard en observant la barre d'adresse (URL) de votre navigateur :

![](/images/fr/howto/mbrunstdurl.png)

Une fois que vous accédez à l'IDE par cette méthode, toute mise à jour du micrologiciel que vous lancerez utilisera la version standard du micrologiciel. Cette version est considérée comme la version stable et a été largement testée et documentée.

Après avoir terminé la mise à jour, vous pouvez vérifier les informations sur le niveau de version via le menu MicroBlocks (engrenage) / À propos (about) :

![](/images/fr/howto/mbfwstd.png)

> Pour les utilisateurs débutants et ceux qui découvrent MicroBlocks, cette option est la meilleure à utiliser. Néanmoins, certaines situations, comme la prise en charge d'un nouveau matériel, peuvent nécessiter de travailler avec les versions pilotes (Pilot).
{.is-info}

### Version pilote (Pilot)

Étant donné que MicroBlocks est en développement constant pour de nouvelles fonctionnalités, les versions pilotes sont publiées très fréquemment. Habituellement, ces versions vont de pair avec les versions correspondantes de l'IDE. Cette version est accessible via l'option **"Run Pilot in browser"** au milieu de la page Web à l'adresse [https://microblocks.fun/download](https://microblocks.fun/download).

Vous pouvez confirmer que vous exécutez la version pilote en observant la barre d'adresse (URL) de votre navigateur :

![](/images/fr/howto/mbrunpiloturl.png)

Une fois que vous accédez à l'IDE par cette méthode, toute mise à jour du micrologiciel que vous lancerez utilisera le micrologiciel de la version pilote. Cette version est considérée comme expérimentale et est généralement utilisée par des utilisateurs expérimentés ou nécessitant la prise en charge de fonctionnalités matérielles et/ou logicielles spécifiques.

La documentation de ces fonctionnalités est réalisée au fur et à mesure et peut ne pas refléter l'état le plus récent de l'environnement. De plus, en raison des modifications continues et des corrections de bogues, cette version exige que l'utilisateur soit attentif aux différentes versions et à leur contenu.

Après avoir terminé la mise à jour, vous pouvez vérifier les informations sur le niveau de version via le menu MicroBlocks (engrenage) / À propos (about) :

![](/images/fr/howto/mbfwpilot.png)

## Installer le micrologiciel (Firmware) MicroBlocks

Pour installer le micrologiciel MicroBlocks sur votre microcontrôleur, lancez MicroBlocks et, depuis le menu MicroBlocks (engrenage), sélectionnez « install firmware on board » (installer le micrologiciel sur la carte) :

![](/images/fr/howto/mbupdatefw.png)

### Connexion à votre appareil

Selon les cas, un menu de sélection d'appareil peut vous être présenté pour que vous puissiez choisir.

![](/images/fr/ide_user_guide/menu_opts_boardtypes.png)

Après avoir sélectionné votre type de microcontrôleur, différents messages vous invitant à effectuer d'autres actions s'afficheront.

MicroBlocks prend en charge de nombreuses cartes à microcontrôleur. Consultez la section [**Cartes**](/fr/boards) pour des informations détaillées.

### Préparer votre appareil pour le téléversement du micrologiciel

Différents microcontrôleurs nécessitent différentes méthodes de préparation avant de pouvoir démarrer la mise à jour du micrologiciel. Certains basculent dans un mode où ils apparaissent comme un lecteur système avec une lettre attribuée, d'autres utilisent simplement l'attribution du port COM USB.

Voici un exemple d'invite pour l'appareil Adafruit CLUE, demandant à l'utilisateur de mettre la carte en mode de mise à jour du micrologiciel :

![](/images/fr/ide_user_guide/menu_opts_updfw.png)

Lorsque vous cliquez sur OK, la fenêtre de dialogue d'enregistrement de fichier système s'affiche, positionnée sur le lecteur qui représente le micro-appareil connecté à votre PC, prête à enregistrer le fichier **firmware**.

Veuillez noter que différents micro-appareils peuvent avoir différentes représentations en tant que lecteur dans votre boîte de dialogue système ; par exemple (vos lettres de lecteur peuvent être différentes) :

**micro:bit** apparaîtra comme MICROBIT (D:)  
 **PICO-W** apparaîtra comme RPI-RP2 (D:)  
 **CLUE** apparaîtra comme CLUEBOOT (D:)

![](/images/fr/howto/mbfwwinsave.png)

L'image ci-dessus montre comment un micro:bit apparaît en tant que lecteur dans l'environnement WIN11.  
 La lettre de lecteur (F:) affichée à côté de MICROBIT peut être différente sur votre système.

Sélectionner **Enregistrer** (Save) dans la boîte de dialogue placera le fichier du micrologiciel sur le lecteur désigné qui représente votre microcontrôleur.

> Il est possible que le processus de téléchargement ne se déroule pas comme décrit et qu'un motif de **visage triste** s'affiche sur le panneau LED du micro:bit.   
> ![](/images/fr/howto/pbmb-fwsadface.jpg)  
>  Si cela se produit, téléchargez simplement le fichier du micrologiciel dans un répertoire de votre choix, puis glissez-déposez le fichier `firmware.hex` sur le lecteur MICROBIT de votre PC.
{.is-warning}

Pour certaines cartes, par exemple la CLUE, d'autres messages de progression peuvent s'afficher :

![](/images/fr/ide_user_guide/menu_opts_updfw2.png)

D'autres micro-appareils n'apparaissent pas comme des lecteurs système et utilisent un mécanisme de téléchargement différent pour mettre à jour le micrologiciel embarqué. Habituellement, ces cartes nécessitent que vous vous connectiez à leurs ports COM USB depuis un menu système.

![](/images/fr/howto/menu_connect-usb.png)

### Indicateur de progression

Pour ces microcontrôleurs, vous pouvez voir un indicateur de progression pendant que leur programme spécial de chargement de micrologiciel met à jour la carte :

![](/images/fr/howto/fwupdateprogress.png)

### Reconnexion après la mise à jour

Pendant la mise à jour du micrologiciel, l'icône de connexion (USB) sera éteinte. Une fois la mise à jour terminée, la connectivité entre le micro-appareil et le port USB doit être rétablie. Vous verrez des messages comme ceux illustrés ci-dessous.

![](/images/fr/howto/reconnectboard.png) ![](/images/fr/ide_user_guide/menu_opts_updfw3.png)

Une fois le micrologiciel installé, cliquez sur l'icône USB pour vous connecter ; un cercle vert devrait apparaître pour indiquer que la carte est connectée.

![](/images/fr/howto/icon_usb_connected.png)

Cela peut prendre quelques secondes. Dans de rares cas, vous devrez peut-être débrancher et rebrancher la carte.

### Vérification finale

Pour vérifier que tout fonctionne, vous pouvez essayer ce qui suit sur les cartes dotées d'un écran LED :

![](/images/fr/howto/setuserled.png) ![](/images/fr/extension_libraries/picobricks-mb/pbmb-userled.png)

La LED centrale de la rangée supérieure de votre micro:bit devrait s'allumer, montrant que la carte est connectée et que votre script fonctionne.

Sur les cartes sans panneau LED, il peut y avoir une LED unique qui servira au même usage. Voici à quoi cela ressemble sur un RPI-PICOw.

![](/images/fr/howto/picowledon.png)
