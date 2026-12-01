---
title: Bibliothèques
description: Descriptions des bibliothèques complémentaires de MicroBlocks pour prendre en charge divers types de matériel.
published: true
date: 2026-12-01T00:54:08.737Z
tags: 
editor: markdown
dateCreated: 2021-01-18T16:02:46.559Z
---
Les bibliothèques sont des collections de blocs qui enrichissent MicroBlocks avec des fonctionnalités supplémentaires et permettent à MicroBlocks d'interagir avec une grande variété de périphériques matériels externes.

> MicroBlocks est livré avec des dizaines de bibliothèques, mais les utilisateurs peuvent également développer leurs propres bibliothèques. Pour savoir comment procéder, consultez [**Créer une nouvelle bibliothèque**](/fr/create_a_library).
{.is-info}

# Importer des bibliothèques

![](/images/fr/libraries/menu_libs_zoom.png)

L'image ci-dessus montre la boîte de dialogue d'importation de bibliothèques qui apparaît lorsque vous cliquez sur le bouton **Bibliothèques +** (Libraries +). Cette boîte de dialogue répertorie toutes les bibliothèques fournies avec l'IDE MicroBlocks.

Les entrées commençant par **[ ]** sont des dossiers correspondant à différentes catégories de bibliothèques. Ces dossiers contiennent des dizaines de bibliothèques, la plupart liées à du matériel spécifique et beaucoup ayant été contribuées par la communauté MicroBlocks. Certaines de ces bibliothèques sont décrites dans des sections distinctes ci-dessous.

Il existe également quelques bibliothèques individuelles répertoriées sous les dossiers. Ces bibliothèques fréquemment utilisées sont décrites ci-dessous.

> De nombreuses bibliothèques utilisent des fonctionnalités qui ne sont pas disponibles sur toutes les cartes ou nécessitent des périphériques matériels externes. Par exemple, la bibliothèque Radio ne fonctionne que sur les cartes dotées d'un processeur Nordic nRF5x, tandis que la bibliothèque Servo nécessite un servomoteur externe. Lorsque vous utilisez une bibliothèque, assurez-vous de disposer de la fonctionnalité ou du matériel requis.
{.is-warning}

Les bibliothèques peuvent être chargées quel que soit le matériel réel. Cela vous permet d'écrire du code pour des appareils qui ne sont pas actuellement connectés. Certains blocs afficheront des messages d'erreur s'ils sont exécutés sans le matériel nécessaire, d'autres n'auront tout simplement aucun effet visible.

**ASTUCE :  
Si vous développez des bibliothèques et avez besoin de les charger pour le développement et les tests, vous pouvez simplement glisser-déposer vos fichiers UBL personnels dans l'IDE, et ils apparaîtront dans le menu Bibliothèques.**

# Bibliothèques fréquemment utilisées {.tabset}

Cette section décrit les bibliothèques les plus fréquemment utilisées. Ces bibliothèques permettent aux utilisateurs d'accéder aux capteurs et aux fonctionnalités matérielles intégrés dans les microcontrôleurs les plus populaires et de les contrôler. Par exemple, voici les fonctionnalités matérielles de la carte micro:bit v2 :

![](/images/fr/reference_manual/common/micro-bit-v2-features-callout_50p.png)

## Basic Sensors (Capteurs de base)

De nombreuses cartes disposent d'une puce accéléromètre qui fournit une détection sur 3 axes de l'accélération/gravité et d'un capteur qui fournit une estimation de la température ambiante. Certaines cartes disposent également d'un capteur de lumière ou d'un capteur de champ magnétique.

La bibliothèque Basic Sensors permet d'accéder à ces capteurs intégrés lorsqu'ils sont disponibles.

### tilt x y z

| ![](/images/fr/libraries/lib_basic_tiltx.png)<br>![](/images/fr/libraries/lib_basic_tilty.png)<br>![](/images/fr/libraries/lib_basic_tiltz.png) | ![](/images/fr/libraries/lib_accelroll.png) |
| --- | --- |

Ces trois blocs renvoient les valeurs d'inclinaison sur les trois axes. La plage de valeurs normale est de -100 à +100, mais les valeurs peuvent atteindre -200 à 200 lorsque la carte est secouée. (100 signifie 1 G d'accélération.)

### acceleration

![](/images/fr/libraries/lib_basic_accel.png)

L'accélération est l'accélération totale (ou « force G ») subie par l'appareil, quelle que soit la direction. Elle est toujours positive, avec une plage de 0 à 346.

### light level

![](/images/fr/libraries/lib_basic_light.png)

Le niveau de lumière a une plage de 0 à 1023. La sensibilité des capteurs de lumière varie, même entre des cartes du même type (par exemple les micro:bit), vous devrez donc expérimenter pour découvrir la plage de fonctionnement du capteur de lumière de votre carte.

### temperature

![](/images/fr/libraries/lib_basic_temp.png)

La température est indiquée en degrés Celsius. La plage du capteur de température varie selon les cartes, mais elle est généralement d'au moins 0 à 50 °C. Ces capteurs de température intégrés ne sont pas calibrés et varient souvent d'une carte à l'autre. Comparez votre carte avec un thermomètre fiable pour déterminer combien de degrés ajouter ou soustraire afin d'obtenir la température réelle. Une fois calibrés, de nombreux capteurs de température intégrés sont précis à un ou deux degrés Celsius près.

### magnetic field

![](/images/fr/libraries/lib_basic_mag_field.png)

Renvoie l'intensité du champ magnétique sur les microcontrôleurs dotés d'un capteur de champ magnétique, ou zéro sur les autres cartes.

Sur les microcontrôleurs dotés d'une puce accéléromètre, la plage est d'environ 0 à 100 000 et le capteur est suffisamment sensible pour détecter le champ magnétique terrestre ou le champ magnétique du courant électrique circulant dans un fil, si le fil est très proche de la puce.

Le capteur à effet Hall de l'ESP32 n'est pas aussi sensible. Il a une plage de 0 à 1023 et peut détecter la présence d'un aimant (par exemple, un aimant de réfrigérateur puissant) à proximité.

### set acceleration range

**Ceci est un bloc avancé**  
 ![](/images/fr/libraries/lib_basic_set_accel_range.png)

Par défaut, la plage complète de l'accéléromètre est de +/- 200, 100 correspondant à un G. Un G, l'accélération de la gravité sur Terre, est l'accélération que subit un microcontrôleur lorsqu'il est posé immobile sur une table.

La plage par défaut est idéale pour mesurer l'inclinaison ou détecter de légères secousses. Mais il peut également être intéressant de mesurer des accélérations plus élevées, comme la décélération rapide qui se produit lorsque des objets entrent en collision. Ce bloc avancé permet de modifier la plage d'accélération maximale pour mesurer ces accélérations plus élevées.

## LED Display (Écran LED)

![](/images/fr/reference_manual/common/microbitleds.png)

L'écran est une matrice de 5x5 LED. Il est connecté à la carte micro:bit sous forme de matrice 5x5. Le logiciel d'exécution rafraîchit continuellement cette matrice à haute vitesse, de sorte qu'elle se situe dans la plage de persistance rétinienne de l'utilisateur et qu'aucun scintillement n'est détecté.

Cette matrice de LED est également utilisée pour détecter la lumière ambiante, en commutant à plusieurs reprises certaines broches de commande des LED en entrées et en échantillonnant le temps de décroissance de la tension, qui est approximativement proportionnel aux niveaux de lumière ambiante.

La matrice de LED 5x5 ne peut afficher qu'un seul caractère à la fois. Pour afficher des mots ou des nombres, le bloc **scroll text** est très pratique. Il permet de faire défiler du texte et des nombres sur l'écran à différentes vitesses contrôlables par l'utilisateur.

### display

![](/images/fr/libraries/lib_led_display.png)

Le bloc display permet à l'utilisateur de créer différentes formes et motifs à afficher sur la matrice de LED 5x5. Cliquez sur l'un des petits rectangles pour l'allumer ou l'éteindre. Cliquez et faites glisser pour modifier plusieurs rectangles.

Pour déplacer le bloc lui-même, saisissez-le par sa partie supérieure, là où apparaît le mot **display**.

### display image

![](/images/fr/libraries/lib_led_displayimage.png)

Affiche l'une des images d'icônes sélectionnées sur l'écran LED.

### clear display

![](/images/fr/libraries/lib_led_clear.png)  
 Efface l'écran ; toutes les LED sont éteintes.

### plot x y

![](/images/fr/libraries/lib_led_plot.png)  
 Des LED individuelles peuvent être allumées à l'aide de ce bloc.

X spécifie la colonne (1-5), de gauche à droite.  
 Y spécifie la ligne (1-5), de haut en bas.

Par exemple, x=3 et y=3 correspond à la LED au centre de la matrice, tandis que x=1 et y=1 correspond à la LED en haut à gauche.

### unplot x y

![](/images/fr/libraries/lib_led_unplot.png)  
 Des LED individuelles peuvent être éteintes à l'aide de ce bloc, en utilisant les mêmes coordonnées x et y que **plot x y**.

### display character

![](/images/fr/libraries/lib_led_dispchar.png)  
 Affiche un seul caractère sur l'écran LED. Seuls les caractères ASCII imprimables peuvent être affichés.

### scroll text

![](/images/fr/libraries/lib_led_scroll_text.png)

Fait défiler des mots ou des nombres de droite à gauche sur l'écran LED.

Le paramètre facultatif **pausing** contrôle la vitesse de défilement. Des nombres plus grands entraînent un défilement plus lent.

### stop scrolling

![](/images/fr/libraries/lib_led_scroll_stop.png)

Arrête le défilement du texte et efface l'écran.

### set display color

![](/images/fr/libraries/lib_led_setdisplaycolor.png)

Définit la couleur des pixels LED carrés 5x5 sur la couleur sélectionnée.  
 Ceci n'est efficace que sur les écrans TFT prenant en charge plusieurs couleurs.

### led image

![](/images/fr/libraries/lib_led_image.png)

Renvoie un nombre représentatif de l'image dessinée sur les pixels du panneau LED 5x5.

Ce nombre peut être utilisé pour dessiner l'image à l'aide du bloc display image. Ce bloc lui-même ou le nombre qu'il produit peuvent être utilisés comme entrée du bloc display image.

### _led_namedImage

![](/images/fr/libraries/lib_led_namedimage.png)

Renvoie la valeur entière représentant l'image sélectionnée dans le menu déroulant.

Ce nombre peut être utilisé pour dessiner l'image à l'aide du bloc display image. Ce bloc lui-même ou le nombre qu'il produit peuvent être utilisés comme entrée du bloc display image.

## NeoPixel

<video height="200" loop controls>
  <source type="video/webm" src="/images/fr/libraries/neopixel.webm">
  <source type="video/mp4" src="/images/fr/libraries/neopixel_conv.mp4">
</video>

Vidéo Adafruit

Les NeoPixels sont de petits modules LED qui combinent des LED rouge, verte et bleue avec une minuscule puce contrôleur. Les NeoPixels peuvent être contrôlés individuellement par un microcontrôleur pour créer différentes couleurs et motifs. Une seule broche de microcontrôleur peut contrôler des dizaines — voire des centaines — de NeoPixels. Les NeoPixels existent dans de nombreuses configurations, notamment des anneaux, des barres, des grilles et des rubans flexibles.

### attach NeoPixel LED to pin

![](/images/fr/libraries/lib_neo_attach.png)

Ce bloc configure un périphérique NeoPixel en spécifiant le nombre de LED qu'il contient et la broche du microcontrôleur qui sera utilisée pour les contrôler.

Ce bloc doit être exécuté pour configurer les NeoPixels avant que tout autre bloc NeoPixel ne puisse agir.

### set NeoPixels

![](/images/fr/libraries/lib_neo_setpixels.png)

Définit les couleurs des dix premiers NeoPixels. Il est particulièrement utile avec les cartes Adafruit Circuit Playground Express et Bluefruit, qui intègrent dix NeoPixels, ou avec des rubans de 10 NeoPixels.

La séquence de numérotation (1-10) va de gauche à droite et de haut en bas.

### clear NeoPixels

![](/images/fr/libraries/lib_neo_clear.png)  
 Éteint tous les NeoPixels.

### set all NeoPixels color

![](/images/fr/libraries/lib_neo_setall.png)

Définit tous les NeoPixels sur la couleur donnée.

### set NeoPixel color

![](/images/fr/libraries/lib_neo_setn.png)

Définit le NeoPixel donné sur la couleur donnée.

Les NeoPixels sont numérotés séquentiellement à partir de un.

### rotate NeoPixels by

![](/images/fr/libraries/lib_neo_rotate.png)

Décale la séquence de couleurs des NeoPixels du nombre de NeoPixels donné. Les couleurs à la fin de la séquence reviennent au début de la séquence. Si les NeoPixels forment un cercle, cela a pour effet de faire tourner les couleurs autour du cercle.

L'argument détermine le nombre de positions dont les couleurs doivent être décalées. Une valeur négative fera tourner les NeoPixels dans le sens inverse.

### color r g b

![](/images/fr/libraries/lib_neo_colorrgb.png)

Renvoie une couleur définie en spécifiant les valeurs de rouge, vert et bleu (0-255). Peut être utilisé dans n'importe quel bloc prenant une couleur en entrée.

**Remarque :** Les valeurs inférieures à 40 peuvent ne pas allumer du tout la LED NeoPixel associée.

### random color

![](/images/fr/libraries/lib_neo_random.png)

Renvoie une couleur aléatoire. Peut être utilisé dans n'importe quel bloc prenant une couleur en entrée.

## Radio

![](/images/fr/libraries/microbit_radio.png)

La carte micro:bit et les autres cartes équipées de puces Nordic prennent en charge un système de messagerie radio pair-à-pair facile à utiliser. Il s'agit du même système que celui utilisé par MakeCode, de sorte que les programmes MicroBlocks et MakeCode peuvent échanger des informations par radio.

Un message radio se compose d'une courte chaîne de texte, d'un nombre, ou des deux (une paire).

L'utilisation de différents **codes de groupe** (0-255) permet à plusieurs projets radio de fonctionner simultanément en salle de classe. Un groupe est un canal de communication indépendant. Chaque microcontrôleur envoie et reçoit des messages vers et depuis les autres membres de son propre groupe. Tous les messages échangés par d'autres groupes sont ignorés.

Le groupe est défini sur zéro par défaut. Vous n'avez pas besoin de changer de groupe, sauf si des personnes à proximité utilisent déjà le groupe zéro.

### radio send number

![](/images/fr/libraries/lib_rad_sendnum.png)

Envoie un message contenant un nombre.

Du côté récepteur, le nombre est lu avec le bloc **radio last number**.

### radio send string

![](/images/fr/libraries/lib_rad_sendstring.png)

Envoie une courte chaîne de texte (jusqu'à 19 octets). Vous pouvez envoyer des messages plus longs en les découpant en morceaux de 19 octets.

Du côté récepteur, la chaîne est lue avec le bloc **radio last string**.

### radio send pair

![](/images/fr/libraries/lib_rad_sendpair.png)

Envoie un message contenant à la fois une courte chaîne de texte et un nombre. La chaîne peut être utilisée pour préciser la signification du nombre — par exemple « light = 10 » peut signifier que la lecture du capteur de lumière est 10.

Du côté récepteur, la partie chaîne du message est lue avec le bloc **radio last string** et la partie nombre avec le bloc **radio last number**.

### radio message received

![](/images/fr/libraries/lib_rad_msgrecv.png)

Renvoie vrai lorsqu'un nouveau message radio est reçu.

Ce bloc est souvent utilisé dans un bloc chapeau **when** pour traiter les messages radio entrants. Par exemple, ce script affiche les messages texte entrants :

![](/images/fr/libraries/code_when_radio_msg_received.png)

### radio last number

![](/images/fr/libraries/lib_rad_lastnum.png)

Renvoie la partie numérique du dernier message radio reçu. Renvoie zéro si le message ne contenait pas de nombre.

### radio last string

![](/images/fr/libraries/lib_rad_laststring.png)

Renvoie la partie chaîne de texte du dernier message radio reçu. Renvoie une chaîne vide si le message ne contenait pas de chaîne.

### radio set group

![](/images/fr/libraries/lib_rad_setgroup.png)

Définit le **numéro de groupe** (0-255) utilisé pour envoyer et recevoir des messages.

Un groupe est un canal de communication indépendant. Les messages envoyés par un microcontrôleur dans un groupe donné sont reçus par tous les autres microcontrôleurs de ce groupe. Les messages échangés par d'autres groupes sont ignorés.

Le numéro de groupe par défaut est zéro. Le microcontrôleur revient à ce groupe lorsqu'il est réinitialisé.

### radio set power

![](/images/fr/libraries/lib_rad_setpower.png)

Définit le niveau de puissance de transmission radio (0-7). Zéro est le plus faible et offre la portée la plus courte.

L'utilisation d'un faible niveau de puissance peut servir dans un jeu où le but est de trouver un microcontrôleur caché. Comme le niveau de puissance est faible, le chercheur doit s'approcher du microcontrôleur caché pour recevoir son signal.

## Servo

![](/images/fr/libraries/microbit_servo.jpg)

Un servomoteur combine un moteur et un contrôleur numérique en une seule unité. Il existe deux types de servomoteurs. Un **servomoteur de position** déplace le bras du servo vers une position fixe (angle) et maintient cette position. Les servomoteurs de position ont une plage de mouvement angulaire limitée, généralement de -90 à +90 degrés.

Un servomoteur à **rotation continue** tourne en continu. La vitesse et le sens de rotation (horaire ou antihoraire) peuvent être contrôlés.

Les deux types de servomoteurs sont contrôlés par une série d'impulsions numériques sur la ligne de commande. La largeur de l'impulsion détermine soit l'angle du servomoteur de position, soit la vitesse et le sens du servomoteur à rotation continue.

La commande **set servo to degrees** est destinée aux servomoteurs de position, tandis que le bloc **set servo to speed** est destiné aux servomoteurs à rotation continue. Cependant, comme le même signal de commande pilote les deux types de servomoteurs, un servomoteur de position répondra à la commande de vitesse et inversement. Il appartient à l'utilisateur d'utiliser la commande adaptée au type de servomoteur utilisé.

| Votre navigateur ne peut pas lire le fichier vidéo fourni. | ![](/images/fr/libraries/code_servo.png) |
| --- | --- |

Vidéo TinkerCad

### set servo degrees

![](/images/fr/libraries/lib_servo_deg.png)

Définit l'angle d'un servomoteur de position. Le servomoteur met un certain temps à changer de position, il est donc conseillé d'ajouter un bloc **wait milliseconds** après ce bloc. Le servomoteur restera à l'angle donné jusqu'à ce qu'on lui demande de se déplacer vers une autre position.

### set servo speed

![](/images/fr/libraries/lib_servo_speed.png)

Définit la vitesse d'un servomoteur à rotation continue. La valeur absolue de l'argument détermine le niveau de puissance et les valeurs négatives font tourner le servomoteur dans le sens opposé aux valeurs positives.

De nombreux servomoteurs calent (s'arrêtent de tourner) si le niveau de puissance est trop faible. Il existe de nombreuses variations entre les servomoteurs, vous devrez donc expérimenter pour trouver les niveaux de puissance qui fonctionnent le mieux pour votre servomoteur.

### servo stop

![](/images/fr/libraries/lib_servo_stop.png)

Arrête l'envoi d'impulsions de commande au servomoteur. Cela arrêtera la rotation des servomoteurs à rotation continue. Les servomoteurs de position resteront dans leur dernière position.

Le bouton d'arrêt dans l'IDE arrêtera également l'envoi d'impulsions de commande au servomoteur, ce qui peut être utile si votre servomoteur devient incontrôlable.

## Tone (Tonalité)

![](/images/fr/libraries/lib_tone_headphones.png)

De nombreuses cartes prises en charge disposent d'un haut-parleur intégré qui peut être utilisé pour jouer des tonalités et de la musique. Certaines cartes (par exemple la micro:bit v1) ne disposent pas de haut-parleur intégré. Les bibliothèques Tone et Ringtone peuvent être utilisées sur ces cartes en connectant des écouteurs ou un buzzer piézo passif à une broche de sortie.

### play note

![](/images/fr/libraries/lib_tone_playnote.png)

Joue la note donnée dans l'octave donnée pendant le nombre de millisecondes indiqué. Les noms de notes sont A-G (en majuscules ou minuscules), éventuellement suivis de # pour un dièse.

### play midi

![](/images/fr/libraries/lib_tone_playmidi.png)

Joue la note spécifiée par le numéro de touche sur le clavier du piano (0-127), où le do central est 60. Ce bloc est utile pour effectuer des transformations mathématiques de la musique (par exemple, transposer dans une autre tonalité).

MIDI signifie « Musical Instrument Digital Interface », une norme industrielle pour le contrôle des synthétiseurs, boîtes à rythmes et autres instruments de musique électroniques.

### play frequency

![](/images/fr/libraries/lib_tone_playfreq.png)

Joue une note spécifiée en Hertz (Hz). Le do central est d'environ 261 Hz, le la au-dessus est à 440 Hz (la note sur laquelle s'accordent les orchestres).

### start tone

![](/images/fr/libraries/lib_tone_starttone.png)

Commence à jouer en continu une tonalité spécifiée en Hertz (Hz).

### stop tone

![](/images/fr/libraries/lib_tone_stoptone.png)

Arrête de jouer une tonalité qui a été démarrée avec **start tone**.

### attach buzzer

![](/images/fr/libraries/lib_tone_attach.png)

Spécifie la broche utilisée pour jouer les tonalités. Un buzzer piézo ou des écouteurs sont connectés à cette broche. Sur les cartes équipées de haut-parleurs intégrés, le haut-parleur intégré sera utilisé si ce bloc est omis.

## Ringtone (Sonnerie)

<video height="240" controls>
  <source type="video/mp4" src="/images/fr/libraries/packmanvid_conv.mp4">
  <source type="video/webm" src="/images/fr/libraries/packmanvid.webm">
</video>

Le format Nokia Ringtone (également appelé RTTTL) a été créé pour encoder des mélodies simples sous forme de sonneries de téléphone Nokia dans des chaînes de texte compactes et lisibles par l'homme.

Si vous connaissez les notes d'une chanson, vous pouvez la transformer en une sonnerie que MicroBlocks peut jouer.

Une sonnerie se compose d'un en-tête (titre + valeurs par défaut) suivi d'une séquence de notes et de silences séparés par des virgules. Chaque note spécifie le nom de la note, l'octave et la durée. Par exemple, 2c4 représente un do central en blanche. Pour plus de détails, consultez l'article Wikipédia [Ring Tone Text Transfer Language](https://en.wikipedia.org/wiki/Ring_Tone_Text_Transfer_Language).

Un membre serviable de la communauté Arduino a rassemblé plus de 10 000 sonneries, de qualité variable, sur Internet. Voici une version légèrement modifiée de cette [collection géante de sonneries](http://microblocks.fun/mbtest/NokringTunes.txt) (les titres offensants ont été supprimés).

### play ringtone

![](/images/fr/libraries/lib_play_ringtone.png)

Joue la chaîne de sonnerie donnée.

### current song name

![](/images/fr/libraries/lib_current_song_name.png)

Renvoie le nom de la chanson de sonnerie en cours de lecture.

# Bibliothèques réseau

## [BLE Scanner](/fr/network_libraries/ble-scanner)

## [BLE Serial](/fr/network_libraries/ble-serial)

## [HTTP Server](/fr/network_libraries/http-server)

## [UDP](/fr/network_libraries/udp)

## [WebSocket Server](/fr/network_libraries/websocket-server)

## [WIFI](/fr/network_libraries/wifi)

## [WIFI Radio](/fr/network_libraries/wifi-radio)

# Bibliothèques d'extension

## [Cutebot Pro](/fr/extension_libraries/cutebotpro)

## [HuskyLens](/fr/extension_libraries/huskylens)

## [IR Remote](/fr/extension_libraries/irremote)

## [Maqueen](/fr/extension_libraries/maqueen)

## [OLED Display](/fr/extension_libraries/oled)

## [PicoBricks - original pour Pico, PicoW & Pico2W (basé sur 2350)](/fr/extension_libraries/picobricks)

## [PicoBricks-mb (pour micro:bit)](/fr/extension_libraries/picobricks-mb)

## [PID](/fr/extension_libraries/pid)

## [REX Kit](/fr/extension_libraries/rex)

## [XRP](/fr/extension_libraries/xrp)

## [Encoded DC Motors](/fr/extension_libraries/edcmotors)
