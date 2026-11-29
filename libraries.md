---
title: Bibliothèques
description: Descriptions des bibliothèques additionnelles de MicroBlocks pour prendre en charge divers types de matériel.
published: true
date: 2026-11-29T19:55:30.830Z
tags: 
editor: markdown
dateCreated: 2021-01-18T16:02:46.559Z
---
Les bibliothèques sont des collections de blocs qui enrichissent MicroBlocks avec des fonctionnalités supplémentaires et permettent à MicroBlocks de communiquer avec une grande variété de périphériques matériels externes.

> MicroBlocks est livré avec des dizaines de bibliothèques intégrées, mais les utilisateurs peuvent également développer les leurs. Pour apprendre comment faire, consultez [**Créer une nouvelle bibliothèque**](/fr/create_a_library).
{.is-info}

# Importer des bibliothèques

![](/libraries/menu_libs_zoom.png)

L'image ci-dessus montre la boîte de dialogue d'importation de bibliothèque qui apparaît lorsque vous cliquez sur le bouton **Bibliothèques +**. Cette boîte de dialogue liste toutes les bibliothèques fournies avec l'IDE MicroBlocks.

Les entrées commençant par **[ ]** sont des dossiers pour différentes catégories de bibliothèques. Ces dossiers contiennent des dizaines de bibliothèques, la plupart liées à du matériel spécifique et dont beaucoup ont été créées par la communauté MicroBlocks. Certaines de ces bibliothèques sont décrites dans les sections ci-dessous.

Il existe également des bibliothèques individuelles listées sous les dossiers. Ces bibliothèques fréquemment utilisées sont décrites ci-après.

> De nombreuses bibliothèques utilisent des fonctionnalités qui ne sont pas disponibles sur toutes les cartes ou qui nécessitent des périphériques matériels externes. Par exemple, la bibliothèque Radio ne fonctionne que sur les cartes dotées d'un processeur Nordic nRF5x, tandis que la bibliothèque Servo nécessite un servomoteur externe. Lorsque vous utilisez une bibliothèque, assurez-vous de disposer de la fonctionnalité ou du matériel requis.
{.is-warning}

Les bibliothèques peuvent être chargées indépendamment du matériel réellement connecté. Cela vous permet d'écrire du code pour des périphériques qui ne sont pas connectés pour le moment. Certains blocs afficheront des messages d'erreur s'ils sont exécutés sans le matériel nécessaire, tandis que d'autres n'auront simplement aucun effet visible.

**CONSEIL :**
**Si vous développez des bibliothèques et que vous avez besoin de les charger pour le développement et les tests, vous pouvez simplement glisser-déposer vos fichiers UBL personnels dans l'IDE, et ils seront listés dans le menu Bibliothèques.**

# Bibliothèques fréquemment utilisées {.tabset}

Cette section décrit les bibliothèques les plus couramment utilisées. Ces bibliothèques permettent aux utilisateurs d'accéder et de contrôler les capteurs et les fonctionnalités matérielles intégrés aux microcontrôleurs les plus populaires. Par exemple, voici les fonctionnalités matérielles du micro:bit v2 :

![](/reference_manual/common/micro-bit-v2-features-callout_50p.png)

## Capteurs de base

De nombreuses cartes possèdent une puce accéléromètre qui fournit une détection sur 3 axes de l'accélération/gravité et un capteur qui donne une estimation de la température ambiante. Certaines cartes disposent également d'un capteur de lumière ou d'un capteur de champ magnétique.

La bibliothèque Capteurs de base (Basic Sensors) permet d'accéder à ces capteurs intégrés lorsqu'ils sont disponibles.

### inclinaison x y z

| ![](/libraries/lib_basic_tiltx.png)<br>![](/libraries/lib_basic_tilty.png)<br>![](/libraries/lib_basic_tiltz.png) | ![](/libraries/lib_accelroll.png) |
| --- | --- |

Ces trois blocs rapportent les valeurs d'inclinaison sur trois axes. La plage de valeurs normale est comprise entre -100 et +100, mais les valeurs peuvent atteindre -200 à 200 en cas de secousse. (100 signifie 1 G d'accélération.)

### accélération

![](/libraries/lib_basic_accel.png)

L'accélération est l'accélération totale (ou "force G") subie par l'appareil, indépendamment de la direction. Elle est toujours positive, avec une plage de 0 à 346.

### niveau de lumière

![](/libraries/lib_basic_light.png)

Le niveau de lumière a une plage de 0 à 1023. Les capteurs de lumière varient en sensibilité, même entre des cartes du même type (par exemple, des micro:bits), vous devrez donc expérimenter pour découvrir la plage de fonctionnement du capteur de lumière de votre carte.

### température

![](/libraries/lib_basic_temp.png)

La température est rapportée en degrés Celsius. La plage du capteur de température varie selon les cartes, mais elle est généralement d'au moins 0 à 50 °C. Ces capteurs de température intégrés ne sont pas calibrés et varient souvent d'une carte à l'autre. Vérifiez votre carte avec un thermomètre fiable pour déterminer combien de degrés ajouter ou soustraire pour obtenir la température réelle. Une fois calibrés, de nombreux capteurs de température intégrés sont précis à un ou deux degrés Celsius près.

### champ magnétique

![](/libraries/lib_basic_mag_field.png)

Rapporte l'intensité du champ magnétique sur les microcontrôleurs équipés d'un capteur de champ magnétique, ou zéro sur les autres cartes.

Sur les microcontrôleurs équipés d'une puce accéléromètre, la plage est d'environ 0-100 000 et le capteur est suffisamment sensible pour détecter le champ magnétique terrestre ou le champ magnétique généré par le courant électrique circulant dans un fil, si le fil est très proche de la puce.

Le capteur à effet Hall de l'ESP32 est moins sensible. Il a une plage de 0 à 1023 et peut détecter lorsqu'un aimant (par exemple, un aimant de réfrigérateur puissant) est à proximité.

### définir la plage d'accélération

**Il s'agit d'un bloc avancé**
![](/libraries/lib_basic_set_accel_range.png)

Par défaut, la plage totale de l'accéléromètre est de +/- 200, 100 correspondant à un G. Un G, l'accélération de la pesanteur sur Terre, est l'accélération qu'un microcontrôleur subit lorsqu'il est posé immobile sur une table.

La plage par défaut est idéale pour mesurer l'inclinaison ou détecter des secousses légères. Mais il peut aussi être intéressant de mesurer des accélérations plus élevées, comme la décélération rapide qui se produit lors d'une collision. Ce bloc avancé permet de modifier la plage d'accélération maximale pour mesurer ces accélérations plus importantes.

## Affichage LED

![](/reference_manual/common/microbitleds.png)

L'écran est une matrice de 5x5 LED. Il est connecté au micro:bit en tant que matrice 5x5. Le logiciel d'exécution rafraîchit cette matrice à haute vitesse, de sorte que le rafraîchissement soit imperceptible pour l'œil humain et qu'aucun scintillement ne soit détecté.

Cette matrice LED est également utilisée pour détecter la lumière ambiante, en commutant à plusieurs reprises certaines broches de pilotage des LED en entrées et en échantillonnant le temps de décroissance de la tension, qui est approximativement proportionnel aux niveaux de lumière ambiante.

La taille de la matrice LED 5x5 ne peut afficher qu'un seul caractère à la fois. Pour afficher des mots ou des nombres, le bloc **faire défiler le texte** est pratique. Il permet de faire glisser du texte et des nombres sur l'écran à des vitesses variables que l'utilisateur peut contrôler.

### afficher

![](/libraries/lib_led_display.png)

Le bloc afficher permet à l'utilisateur de créer différentes formes et motifs à afficher sur la matrice LED 5x5. Cliquez sur l'un des petits rectangles pour l'allumer ou l'éteindre. Cliquez et faites glisser pour modifier plusieurs rectangles.

Pour déplacer le bloc lui-même, saisissez-le par la partie supérieure, là où le mot **afficher** apparaît.

### afficher l'image

![](/libraries/lib_led_displayimage.png)

Affiche l'une des icônes sélectionnées sur l'affichage LED.

### effacer l'affichage

![](/libraries/lib_led_clear.png)
Efface l'affichage ; toutes les LED sont éteintes.

### allumer x y

![](/libraries/lib_led_plot.png)
Les LED individuelles peuvent être allumées en utilisant ce bloc.

X spécifie la colonne (1-5), de gauche à droite.
Y spécifie la ligne (1-5), du haut vers le bas.

Par exemple, x=3 et y=3 correspond à la LED au centre de la matrice tandis que x=1 et y=1 est la LED en haut à gauche.

### éteindre x y

![](/libraries/lib_led_unplot.png)
Les LED individuelles peuvent être éteintes en utilisant ce bloc, avec les mêmes coordonnées x et y que pour **allumer x y**.

### afficher le caractère

![](/libraries/lib_led_dispchar.png)
Affiche un seul caractère sur l'affichage LED. Seuls les caractères ASCII imprimables peuvent être affichés.

### faire défiler le texte

![](/libraries/lib_led_scroll_text.png)

Fait défiler des mots ou des nombres de droite à gauche sur l'affichage LED.

Le paramètre optionnel **pause** contrôle la vitesse de défilement. Des nombres plus élevés entraînent un défilement plus lent.

### arrêter le défilement

![](/libraries/lib_led_scroll_stop.png)

Arrête le défilement du texte et efface l'affichage.

### définir la couleur d'affichage

![](/libraries/lib_led_setdisplaycolor.png)

Définit la couleur des pixels LED carrés 5x5 sur la couleur sélectionnée.
Ceci n'est efficace que sur les écrans TFT prenant en charge plusieurs couleurs.

### image LED

![](/libraries/lib_led_image.png)

Rapporte un nombre représentant l'image dessinée sur les pixels du panneau LED 5x5.

Ce nombre peut être utilisé pour dessiner l'image en utilisant le bloc "afficher l'image". Soit ce bloc lui-même, soit le nombre qu'il produit peut être utilisé comme entrée pour le bloc "afficher l'image".

### _led_image_nommée

![](/libraries/lib_led_namedimage.png)

Renvoie la valeur entière représentant l'image sélectionnée dans le menu déroulant.

Ce nombre peut être utilisé pour dessiner l'image en utilisant le bloc "afficher l'image". Soit ce bloc lui-même, soit le nombre qu'il produit peut être utilisé comme entrée pour le bloc "afficher l'image".

## NeoPixel

<video height="200" loop controls>
  <source type="video/webm" src="/libraries/neopixel.webm">
  <source type="video/mp4" src="/libraries/neopixel_conv.mp4">
</video>

Vidéo Adafruit

Les NeoPixels sont de petits modules LED qui combinent des LED rouge, verte et bleue avec une puce de contrôle minuscule. Les NeoPixels peuvent être contrôlés individuellement par un microcontrôleur pour créer différentes couleurs et motifs. Une seule broche de microcontrôleur peut contrôler des dizaines, voire des centaines de NeoPixels. Les NeoPixels existent dans de nombreuses configurations, notamment des anneaux, des barres, des grilles et des bandes flexibles.

### attacher NeoPixel à la broche

![](/libraries/lib_neo_attach.png)

Ce bloc configure un appareil NeoPixel en spécifiant combien de LED il contient et quelle broche du microcontrôleur sera utilisée pour les contrôler.

Ce bloc doit être exécuté pour configurer les NeoPixels avant que l'un des autres blocs NeoPixel ne fonctionne.

### définir les NeoPixels

![](/libraries/lib_neo_setpixels.png)

Définit les couleurs des dix premiers NeoPixels. Il est particulièrement utile avec les cartes Adafruit Circuit Playground Express et Bluefruit, qui possèdent dix NeoPixels intégrés, ou avec des bandes de 10 NeoPixels.

La séquence de numérotation (1-10) va de gauche à droite et de haut en bas.

### effacer les NeoPixels

![](/libraries/lib_neo_clear.png)
Éteint tous les NeoPixels.

### définir la couleur de tous les NeoPixels

![](/libraries/lib_neo_setall.png)

Définit tous les NeoPixels sur la couleur donnée.

### définir la couleur d'un NeoPixel

![](/libraries/lib_neo_setn.png)

Définit le NeoPixel donné sur la couleur donnée.

Les NeoPixels sont numérotés séquentiellement à partir de un.

### faire pivoter les NeoPixels de

![](/libraries/lib_neo_rotate.png)

Décale la séquence des couleurs des NeoPixels du nombre de NeoPixels donné. Les couleurs à la fin de la séquence sont transférées au début. Si les NeoPixels forment un cercle, cela a pour effet de faire tourner les couleurs autour du cercle.

L'argument détermine le nombre de places pour décaler les couleurs. Une valeur négative fera tourner les NeoPixels dans la direction opposée.

### couleur r v b

![](/libraries/lib_neo_colorrgb.png)

Renvoie une couleur définie en spécifiant les valeurs de rouge, vert et bleu (0-255). Peut être utilisé dans n'importe quel bloc qui accepte une entrée de couleur.

**Remarque :** Les valeurs inférieures à 40 peuvent ne pas allumer du tout la LED NeoPixel associée.

### couleur aléatoire

![](/libraries/lib_neo_random.png)

Renvoie une couleur aléatoire. Peut être utilisé dans n'importe quel bloc qui accepte une entrée de couleur.

## Radio

![](/libraries/microbit_radio.png)

Le micro:bit et d'autres cartes équipées de puces Nordic prennent en charge un système de messagerie radio pair-à-pair facile à utiliser. C'est le même système que celui utilisé par MakeCode, donc les programmes MicroBlocks et MakeCode peuvent échanger des informations par radio.

Un message radio se compose d'une courte chaîne de texte, d'un nombre, ou des deux (une paire).

L'utilisation de **codes de groupe** différents (0-255) permet à plusieurs projets radio de fonctionner simultanément dans des environnements de classe. Un groupe est un canal de communication indépendant. Chaque microcontrôleur envoie et reçoit des messages vers d'autres membres de son propre groupe. Les messages échangés par d'autres groupes sont ignorés.

Le groupe est défini sur zéro par défaut. Vous n'avez pas besoin de changer de groupe à moins que des personnes à proximité n'utilisent déjà le groupe zéro.

### radio envoyer nombre

![](/libraries/lib_rad_sendnum.png)

Envoie un message contenant un nombre.

À la réception, le nombre est lu avec le bloc **radio dernier nombre**.

### radio envoyer texte

![](/libraries/lib_rad_sendstring.png)

Envoie une courte chaîne de texte (jusqu'à 19 octets). Vous pouvez envoyer des messages plus longs en les divisant en morceaux de 19 octets.

À la réception, la chaîne est lue avec le bloc **radio dernier texte**.

### radio envoyer paire

![](/libraries/lib_rad_sendpair.png)

Envoie un message contenant à la fois une courte chaîne de texte et un nombre. La chaîne peut être utilisée pour spécifier ce que signifie le nombre, par exemple "lumière = 10" pourrait signifier que la lecture du capteur de lumière est de 10.

À la réception, la partie texte du message est lue avec le bloc **radio dernier texte** et la partie nombre avec le bloc **radio dernier nombre**.

### radio message reçu

![](/libraries/lib_rad_msgrecv.png)

Renvoie vrai lorsqu'un nouveau message radio est reçu.

Ce bloc est souvent utilisé dans un bloc chapeau **quand** pour traiter les messages radio entrants. Par exemple, ce script affiche les messages texte entrants :

![](/libraries/code_when_radio_msg_received.png)

### radio dernier nombre

![](/libraries/lib_rad_lastnum.png)

Renvoie la partie numérique du dernier message radio reçu. Renvoie zéro si le message ne contenait pas de nombre.

### radio dernier texte

![](/libraries/lib_rad_laststring.png)

Renvoie la partie texte du dernier message radio reçu. Renvoie une chaîne vide si le message ne contenait pas de texte.

### radio définir groupe

![](/libraries/lib_rad_setgroup.png)

Définit le **numéro de groupe** (0-255) utilisé pour envoyer et recevoir des messages.

Un groupe est un canal de communication indépendant. Les messages envoyés par un microcontrôleur dans un groupe donné sont reçus par tous les autres microcontrôleurs de ce groupe. Les messages échangés par d'autres groupes sont ignorés.

Le numéro de groupe par défaut est zéro. Le microcontrôleur revient à ce groupe lorsqu'il est réinitialisé.

### radio définir puissance

![](/libraries/lib_rad_setpower.png)

Définit le niveau de puissance de transmission radio (0-7). Zéro est le plus faible et a la portée la plus courte.

L'utilisation d'un faible niveau de puissance peut être utile dans un jeu où le but est de trouver un microcontrôleur caché. Comme le niveau de puissance est faible, le chercheur doit s'approcher du microcontrôleur caché pour recevoir son signal.

## Servo

![](/libraries/microbit_servo.jpg)

Un servo combine un moteur et un contrôleur numérique dans une seule unité. Il existe deux types de servos. Un **servo de position** déplace le bras du servo vers une position fixe (angle) et maintient cette position. Les servos de position ont une plage de mouvement angulaire limitée, généralement de -90 à +90 degrés.

Un **servo à rotation continue** tourne en continu. La vitesse et la direction de rotation (sens horaire ou anti-horaire) peuvent être contrôlées.

Les deux types de servos sont contrôlés par une série d'impulsions numériques sur la ligne de contrôle. La largeur de l'impulsion détermine soit l'angle du servo de position, soit la vitesse et la direction du servo à rotation continue.

La commande **définir servo en degrés** est destinée aux servos de position, tandis que le bloc **définir servo à vitesse** est destiné aux servos à rotation continue. Cependant, comme le même signal de contrôle actionne les deux types de servos, un servo de position répondra à la commande de vitesse et vice-versa. Il appartient à l'utilisateur d'utiliser la commande adaptée au type de servo qu'il utilise.

| Votre navigateur ne peut pas lire le fichier vidéo fourni. | ![](/libraries/code_servo.png) |
| --- | --- |

Vidéo TinkerCad

### définir servo degrés

![](/libraries/lib_servo_deg.png)

Définit l'angle d'un servo de position. Il faut du temps au servo pour changer de position, il est donc conseillé d'ajouter un bloc **attendre des millisecondes** après ce bloc. Le servo restera à l'angle donné jusqu'à ce qu'il reçoive l'ordre de se déplacer vers une autre position.

### définir servo vitesse

![](/libraries/lib_servo_speed.png)

Définit la vitesse d'un servo à rotation continue. La valeur absolue de l'argument détermine le niveau de puissance et les valeurs négatives font tourner le servo dans la direction opposée aux valeurs positives.

De nombreux servos calent (s'arrêtent de tourner) si le niveau de puissance est trop bas. Il existe beaucoup de variations entre les servos, vous devrez expérimenter pour trouver les niveaux de puissance qui fonctionnent le mieux pour votre servo.

### arrêter le servo

![](/libraries/lib_servo_stop.png)

Arrête l'envoi d'impulsions de contrôle du servo. Cela fera s'arrêter de tourner les servos à rotation continue. Les servos de position resteront dans leur dernière position.

Le bouton d'arrêt dans l'IDE arrêtera également l'envoi des impulsions de contrôle, ce qui peut être utile si votre servo est devenu incontrôlable.

## Son (Tone)

![](/libraries/lib_tone_headphones.png)

De nombreuses cartes prises en charge disposent d'un haut-parleur intégré qui peut être utilisé pour jouer des tonalités et de la musique. Certaines cartes (ex. : micro:bit v1) n'ont pas de haut-parleur intégré. Les bibliothèques Son et Sonnerie (Ringtone) peuvent être utilisées sur ces cartes en connectant des écouteurs ou un buzzer piézoélectrique passif à une broche de sortie.

### jouer note

![](/libraries/lib_tone_playnote.png)

Joue la note donnée dans l'octave donnée pendant le nombre de millisecondes spécifié. Les noms des notes sont A-G (majuscules ou minuscules) suivis éventuellement de # pour un dièse.

### jouer midi

![](/libraries/lib_tone_playmidi.png)

Joue la note spécifiée par le numéro de touche sur le clavier de piano (0-127), où le Do central est 60. Ce bloc est utile pour effectuer des transformations mathématiques de la musique (par exemple, transposer dans une autre tonalité).

MIDI est l'abréviation de "Musical Instrument Digital Interface", une norme industrielle pour contrôler des synthétiseurs, des boîtes à rythmes et d'autres appareils musicaux électroniques.

### jouer fréquence

![](/libraries/lib_tone_playfreq.png)

Joue une note spécifiée en Hertz (Hz). Le Do central est d'environ 261 Hz, le La au-dessus est de 440 Hz (la note sur laquelle les orchestres s'accordent).

### démarrer son

![](/libraries/lib_tone_starttone.png)

Commence à jouer une tonalité spécifiée en Hertz (Hz) en continu.

### arrêter son

![](/libraries/lib_tone_stoptone.png)

Arrête de jouer une tonalité qui a été lancée avec **démarrer son**.

### attacher buzzer

![](/libraries/lib_tone_attach.png)

Spécifie la broche utilisée pour jouer les tonalités. Un buzzer piézo ou des écouteurs sont connectés à cette broche. Sur les cartes avec haut-parleurs intégrés, le haut-parleur intégré sera utilisé si ce bloc est omis.

## Sonnerie (Ringtone)

<video height="240" controls>
  <source type="video/mp4" src="/libraries/packmanvid_conv.mp4">
  <source type="video/webm" src="/libraries/packmanvid.webm">
</video>

Le format de sonnerie Nokia (également appelé RTTTL) a été créé pour encoder des airs simples sous forme de chaînes de texte compactes et lisibles par l'homme pour les sonneries de téléphones Nokia.

Si vous connaissez les notes d'une chanson, vous pouvez la transformer en une sonnerie que MicroBlocks peut jouer.

Une sonnerie se compose d'un en-tête (titre + valeurs par défaut) suivi d'une séquence de notes et de silences séparés par des virgules. Chaque note spécifie le nom de la note, l'octave et la durée. Par exemple, 2c4 représente une blanche (note de durée 1/2) pour le Do central. Pour plus de détails, consultez l'article Wikipedia [Ring Tone Text Transfer Language](https://en.wikipedia.org/wiki/Ring_Tone_Text_Transfer_Language).

Un membre utile de la communauté Arduino a rassemblé plus de 10 000 sonneries, de qualité variable, sur Internet. Voici une version légèrement éditée de cette [collection géante de sonneries](http://microblocks.fun/mbtest/NokringTunes.txt) (les titres offensants ont été supprimés).

### jouer sonnerie

![](/libraries/lib_play_ringtone.png)

Joue la chaîne de sonnerie donnée.

### nom de la chanson actuelle

![](/libraries/lib_current_song_name.png)

Rapporte le nom de la sonnerie en cours de lecture.

# Bibliothèques réseau

## [Scanner BLE](/fr/network_libraries/ble-scanner)

## [Série BLE](/fr/network_libraries/ble-serial)

## [Serveur HTTP](/fr/network_libraries/http-server)

## [UDP](/fr/network_libraries/udp)

## [Serveur WebSocket](/fr/network_libraries/websocket-server)

## [WIFI](/fr/network_libraries/wifi)

## [Radio WIFI](/fr/network_libraries/wifi-radio)

# Bibliothèques d'extension

## [Cutebot Pro](/fr/extension_libraries/cutebotpro)

## [HuskyLens](/fr/extension_libraries/huskylens)

## [Télécommande IR](/fr/extension_libraries/irremote)

## [Maqueen](/fr/extension_libraries/maqueen)

## [Affichage OLED](/fr/extension_libraries/oled)

## [PicoBricks - original pour Pico, PicoW & Pico2W (basé sur 2350)](/fr/extension_libraries/picobricks)

## [PicoBricks-mb (pour micro:bit)](/fr/extension_libraries/picobricks-mb)

## [PID](/fr/extension_libraries/pid)

## [Kit REX](/fr/extension_libraries/rex)

## [XRP](/fr/extension_libraries/xrp)

## [Moteurs CC codés](/fr/extension_libraries/edcmotors)
