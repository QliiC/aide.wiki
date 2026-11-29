---
title: Communication
description: Communication
published: true
date: 2026-11-29T19:43:32.535Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:57:21.341Z
---
# Comm {.tabset}

| ![](/reference_manual/menus/menu_comm_70p.png) | [![](/reference_manual/comm/i2cgetreg_50p.png)](/fr/reference_manual/comm#i2c-get-register) [![](/reference_manual/comm/i2csetreg_50p.png)](/fr/reference_manual/comm#i2c-set-register) [![](/reference_manual/comm/i2cread_50p.png)](/fr/reference_manual/comm#i2c-read-list)<br>[![](/reference_manual/comm/i2cwrite_50p.png)](/fr/reference_manual/comm#i2c-write-list) [![](/reference_manual/comm/spisend_50p.png)](/fr/reference_manual/comm#spi-receive) [![](/reference_manual/comm/spirecv_50p.png)](/fr/reference_manual/comm#spi-receive)<br>[![](/reference_manual/comm/serialopen_50p.png)](/fr/reference_manual/comm#serial-open) [![](/reference_manual/comm/serialclose_50p.png)](/fr/reference_manual/comm#serial-close) [![](/reference_manual/comm/serialread_50p.png)](/fr/reference_manual/comm#serial-read) [![](/reference_manual/comm/serialwrite_50p.png)](/fr/reference_manual/comm#serial-write)<br>[![](/reference_manual/comm/serialwritereporter_50p.png)](/fr/reference_manual/comm#serial-write) [![](/reference_manual/comm/softserialwrite_50p.png)](/fr/reference_manual/comm#soft-serial-write-at)<br>[![](/reference_manual/comm/duelinkreceive_50p.png)](/fr/reference_manual/comm#duelink-receive) [![](/reference_manual/comm/duelinksend_50p.png)](/fr/reference_manual/comm#duelink-send) |
| --- | --- |

## Avancé

La catégorie Communication (Comm) contient des blocs qui communiquent avec des appareils matériels via un bus I2C (*Inter-Integrated Circuit*) ou SPI (*Serial Peripheral Interface*). Ces blocs avancés sont généralement utilisés par des personnes ayant une expérience en matériel pour créer des bibliothèques destinées à des appareils tels que des capteurs ou le kit de robotique Hummingbird:bit.

Pour utiliser ces blocs, vous devrez étudier la fiche technique (data sheet) de l'appareil matériel concerné. De nombreux appareils I2C et SPI doivent être configurés ou activés avant toute utilisation. Il est souvent utile de trouver et d'étudier le code source d'une bibliothèque existante pour l'appareil en question.

> **NOTE :**  
> Les variables MicroBlocks ont une taille de chaîne maximale d'environ 1000 octets. Par conséquent, toute opération de communication utilisant des tampons (buffers) pour les données doit tenir compte de cette limite.  
> De plus, une limite de taille de tampon I2C suggérée est de 32 octets. Cela garantit que les échanges avec d'autres appareils se terminent sans dépassement de tampon (buffer overflow).
{.is-warning}

> Sur quelques processeurs qui le prennent en charge, y compris le Pi Pico, on peut utiliser le bloc système pour définir les broches I2C afin de changer les broches I2C sous le contrôle du programme. Ce bloc se trouve dans la bibliothèque « Other/System/sensorPrims ».
>
> C'est un bloc réservé aux experts car :  
> a - la capacité de changer les broches I2C n'est disponible que sur certains processeurs (ex: Pi Pico et ESP32) ; l'utilisation de ce bloc génère donc un code non portable entre les différentes cartes ; et  
> b - avec le Pico, vous ne pouvez basculer que vers certaines broches. En particulier, vous ne pouvez utiliser que des broches situées sur le même contrôleur I2C que les broches d'origine, à savoir I2C0 sur le Pico et le Pico-W.
>
> Ainsi, sur la base du brochage (pinout) du RP2040 :
>
> SDA peut être : 4, 8, 12, ou 16  
> SCL peut être : 5, 9, 13, ou 17
>
> Cette fonctionnalité n'est pas souvent utilisée et il n'est pas garanti qu'elle fonctionne de manière optimale pour simuler un multiplexeur I2C.

## i2c get register (lire registre i2c)

![](/reference_manual/comm/i2cgetreg.png)

Renvoie la valeur du registre spécifié (0-255) de l'appareil I2C donné (0-127). Consultez la fiche technique de l'appareil I2C pour connaître l'adresse de l'appareil et les affectations des registres.

En cas de succès, ce bloc renvoie une valeur positive sur 8 bits (0-255). Une valeur de retour négative indique une erreur, telle que l'absence de réponse de l'I2C.

## i2c set register (écrire registre i2c)

![](/reference_manual/comm/i2csetreg.png)

Écrit un octet (0-255) dans le registre et l'appareil I2C spécifiés.

## i2c read list (lire liste i2c)

![](/reference_manual/comm/i2cread.png)

Reçoit plusieurs octets de l'appareil I2C donné. L'appelant fournit une liste ou un tableau d'octets dont la longueur correspond au nombre d'octets à lire. En cas de succès, cette opération remplace les éléments de cette liste ou de ce tableau d'octets par les octets lus depuis l'appareil.

Les opérations de lecture I2C doivent spécifier une adresse de registre d'appareil à partir de laquelle la lecture doit commencer. Cela s'effectue généralement en exécutant d'abord une opération d'écriture I2C, où la valeur écrite est l'adresse du registre de lecture souhaité. Cela placera le pointeur de lecture à l'adresse donnée. Les lectures suivantes continueront à lire à partir de cette adresse et s'incrémenteront automatiquement, jusqu'à ce que suffisamment d'octets aient été lus pour remplir la liste fournie. Cependant, tous les appareils I2C ne prennent pas en charge l'auto-incrémentation de l'adresse ; vérifiez donc la fiche technique de l'appareil.

**Note :** Les tailles des tampons matériels I2C varient. Pour maximiser la portabilité, il est préférable de ne pas lire plus de 32 octets à la fois.

## i2c write list (écrire liste i2c)

![](/reference_manual/comm/i2cwrite.png)

Envoie plusieurs octets à l'appareil I2C spécifié. La liste doit contenir des entiers compris entre 0 et 255.

Vous pouvez également envoyer un tableau d'octets ou une chaîne avec ce bloc. Notez que les chaînes sont encodées en UTF-8, donc tous les caractères en dehors de l'ASCII 7 bits seront envoyés sous forme de séquences multi-octets.

Comme pour l'opération de lecture I2C, l'opération d'écriture doit spécifier une adresse de registre de destination où l'écriture commencera. Par conséquent, le premier octet de l'opération d'écriture est généralement l'adresse du registre de destination. Il est suivi des octets de données réels qui seront stockés à l'adresse du registre désignée et incrémentés séquentiellement, jusqu'à ce que toute la liste fournie soit écrite.

**Note :** Les tailles des tampons matériels I2C varient. Pour maximiser la portabilité, il est préférable de ne pas écrire plus de 32 octets à la fois.

## spi send (envoyer spi)

![](/reference_manual/comm/spisend.png)

Envoie un octet (0-255) à l'appareil SPI.

Le matériel SPI transmet et reçoit des données simultanément. À chaque impulsion d'horloge, un bit est lu sur la ligne d'entrée SPI tandis qu'un bit est envoyé sur la ligne de sortie SPI. Ce bloc ignore l'octet reçu du bus SPI pendant que l'octet est envoyé.

## spi receive (recevoir spi)

![](/reference_manual/comm/spirecv.png)

Lit un octet de l'appareil SPI tout en envoyant un octet nul (0) et renvoie l'octet reçu.

## serial open (ouvrir port série) {.tabset}

### Description

![](/reference_manual/comm/serialopen.png)

Ouvre le port série au débit (baud rate) spécifié. Cela est nécessaire avant de commencer à utiliser la communication par port série.

Selon l'appareil utilisé, les ports série sont situés sur différentes broches. Veuillez vous référer à la section du WIKI [Broches spéciales](/fr/special_pins) pour obtenir les informations sur les numéros de broches spécifiques à votre appareil.

> La prise en charge du port série N'EST PAS disponible pour les appareils micro:bit v1 en raison d'un manque de support matériel. Cependant, il existe un bloc **"soft serial write"** conçu pour ces environnements limités. Notez qu'il permet uniquement la transmission sur n'importe quelle broche numérique disponible !
{.is-warning}

### Exemple

| Votre navigateur ne peut pas lire le fichier vidéo fourni. Vidéo TinkerCad | ![](/reference_manual/comm/codeserialtest.png) |
| --- | --- |

Cet exemple vous permet de découvrir l'ensemble de blocs du port série de la manière la plus simple possible. Le programme exemple utilise tous les blocs de port série.

Connectez simplement les broches 0 et 1 de votre appareil micro:bit v2 avec un câble à pinces crocodiles, créant ainsi un circuit de bouclage (loopback).

Cela permettra au programme exemple de transmettre la chaîne "HELLO" sur la broche 1 et de la recevoir sur la broche 0 en continu, lorsque le bouton-A est pressé.

Lorsque vous avez terminé, vous pouvez appuyer sur le bouton-B et fermer le port série.

> **NOTE :** Le délai de 500 ms inséré dans la boucle de lecture/affichage du code exemple sert uniquement à rendre les lettres affichées visibles.  
> Le bloc **serial read** fonctionnera sans aucun délai.
{.is-info}

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_serialtest.ubp)

## serial close (fermer port série)

![](/reference_manual/comm/serialclose.png)

Ferme et termine les communications du port série.

## serial read (lire port série)

![](/reference_manual/comm/serialread.png)

Renvoie un tableau d'octets de données lues depuis le port série. Dans les cas où ceux-ci représentent des valeurs unicode de caractères, ils doivent être convertis à l'aide du bloc **string from unicode** (chaîne depuis unicode) en lettres réelles. Une autre façon de convertir le tampon série en chaîne consiste à utiliser le bloc **join** (joindre), où le premier emplacement est vide et le deuxième emplacement est la variable du tampon série.

![](/reference_manual/comm/bytearrayvalue.png)

Voici ci-dessous un exemple de la chaîne "HELLO" extraite du programme exemple ci-dessus. Ce que vous voyez sont les codes de caractères décimaux des lettres :  
 H : 72  
 E : 69  
 L : 76  
 L : 76  
 O : 79

![](/reference_manual/comm/serialreadbytearray.png)

En supposant que la lecture du tampon série contienne le mot HELLO (72,69,76,76,79), nous pouvons convertir le tampon en représentation de chaîne via le bloc **join** :

![](/reference_manual/comm/serialreadjoinhello.png)

> Les tableaux d'octets contiennent des valeurs d'octets de 0 à 255.
{.is-info}

## serial write (écrire port série)

![](/reference_manual/comm/serialwrite.png)

Écrit un octet, une chaîne ou un tableau d'octets sur le port série. Les données à écrire doivent être inférieures ou égales à 128 octets. Des quantités de données plus importantes peuvent être écrites avec le bloc rapporteur **serial write**.

Dans le cas où vous souhaiteriez écrire un tableau d'octets sur le port série, vous pouvez facilement en créer un avec le bloc récemment ajouté [**as byte array** (comme tableau d'octets)](/fr/reference_manual/data#as-byte-array) sous la catégorie de blocs Données.

Voici une image de ce que ce bloc produit :

![](/reference_manual/comm/asbytearrayresult.png)

## serial write starting at (écrire port série à partir de)

![](/reference_manual/comm/serialwritereporter.png)

Écrit un tableau d'octets sur le port série à partir du décalage (offset) d'octet donné et renvoie le nombre d'octets écrits. En utilisant ce bloc, une boucle MicroBlocks peut écrire efficacement un long tableau d'octets sur le port série.

![](/reference_manual/comm/serial_write_loop.png)

## soft serial write (écrire série logiciel)

![](/reference_manual/comm/softserialwrite.png)

Écrit un octet sur le port série logiciel désigné. Utilisé avec des appareils qui manquent d'une puce UART dédiée, par exemple : micro:bit v1.

Ce bloc offre la flexibilité de transmettre des données vers n'importe quelle broche numérique du microcontrôleur.  
 Le débit en bauds maximum est de 115200.

Notez que la broche utilisée pour ce bloc doit être connectée à la broche de RÉCEPTION (RX) de l'autre microcontrôleur, et que l'autre microcontrôleur doit être configuré avec le même débit en bauds.

## duelink receive (recevoir duelink)

![](/reference_manual/comm/duelinkreceive.png)

Renvoie un tableau d'octets de données lues depuis l'appareil DUELink.

## duelink send (envoyer duelink)

![](/reference_manual/comm/duelinksend.png)

Écrit un tableau d'octets sur l'appareil DUELink à partir du décalage d'octet donné et renvoie le nombre d'octets écrits. En utilisant ce bloc, une boucle MicroBlocks peut écrire efficacement un long tableau d'octets sur l'appareil.
