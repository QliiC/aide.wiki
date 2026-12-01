---
title: Comm
description: Communication
published: true
date: 2026-12-01T00:46:55.507Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:57:21.341Z
---
# Comm {.tabset}

| ![](/images/fr/reference_manual/menus/menu_comm_70p.png) | [![](/images/fr/reference_manual/comm/i2cgetreg_50p.png)](/fr/reference_manual/comm#i2c-get-register) [![](/images/fr/reference_manual/comm/i2csetreg_50p.png)](/fr/reference_manual/comm#i2c-set-register) [![](/images/fr/reference_manual/comm/i2cread_50p.png)](/fr/reference_manual/comm#i2c-read-list)<br>[![](/images/fr/reference_manual/comm/i2cwrite_50p.png)](/fr/reference_manual/comm#i2c-write-list) [![](/images/fr/reference_manual/comm/spisend_50p.png)](/fr/reference_manual/comm#spi-receive) [![](/images/fr/reference_manual/comm/spirecv_50p.png)](/fr/reference_manual/comm#spi-receive)<br>[![](/images/fr/reference_manual/comm/serialopen_50p.png)](/fr/reference_manual/comm#serial-open) [![](/images/fr/reference_manual/comm/serialclose_50p.png)](/fr/reference_manual/comm#serial-close) [![](/images/fr/reference_manual/comm/serialread_50p.png)](/fr/reference_manual/comm#serial-read) [![](/images/fr/reference_manual/comm/serialwrite_50p.png)](/fr/reference_manual/comm#serial-write)<br>[![](/images/fr/reference_manual/comm/serialwritereporter_50p.png)](/fr/reference_manual/comm#serial-write) [![](/images/fr/reference_manual/comm/softserialwrite_50p.png)](/fr/reference_manual/comm#soft-serial-write-at)<br>[![](/images/fr/reference_manual/comm/duelinkreceive_50p.png)](/fr/reference_manual/comm#duelink-receive) [![](/images/fr/reference_manual/comm/duelinksend_50p.png)](/fr/reference_manual/comm#duelink-send) |
| --- | --- |

## Avancé

La catégorie Comm contient des blocs qui communiquent avec des périphériques matériels via un bus I2C (Inter-Integrated Circuit) ou SPI (Serial Peripheral Interface). Ces blocs avancés sont généralement utilisés par des personnes ayant une expérience en matériel pour créer des bibliothèques destinées à des périphériques tels que des capteurs ou le kit robotique Hummingbird:bit.

Pour utiliser ces blocs, vous devrez étudier la fiche technique (datasheet) du périphérique matériel concerné. De nombreux périphériques I2C et SPI doivent être configurés ou activés avant utilisation. Il est souvent utile de trouver et d'étudier le code source d'une bibliothèque existante pour le périphérique.

> **REMARQUE :**  
> Les variables MicroBlocks ont une taille maximale de chaîne d'environ 1000 octets. Par conséquent, toute opération de communication utilisant des tampons (buffers) pour les données doit tenir compte de cette limite.  
> De plus, il est recommandé de limiter la taille du tampon I2C à 32 octets. Cela garantira que les échanges avec d'autres périphériques s'effectuent sans dépassement de tampon.
{.is-warning}

> Sur quelques processeurs qui le prennent en charge, notamment le Pi Pico, vous pouvez utiliser le bloc système `set i2c pins` pour modifier les broches I2C par programme. Ce bloc se trouve dans la bibliothèque « Other/System/sensorPrims ».
>
> Il s'agit d'un bloc réservé aux experts car :  
> a - la possibilité de changer les broches I2C n'est disponible que sur certains processeurs (par exemple, Pi Pico et ESP32) ; l'utilisation de ce bloc produit donc un code qui n'est pas portable d'une carte à l'autre, et  
> b - avec le Pico, vous ne pouvez basculer que vers certaines broches. En particulier, vous ne pouvez utiliser que des broches situées sur le même contrôleur I2C que les broches d'origine, à savoir I2C0 sur le Pico et le Pico-W.
>
> Ainsi, selon le brochage du RP2040 :
>
> SDA peut être : 4, 8, 12 ou 16  
> SCL peut être : 5, 9, 13 ou 17
>
> Cette fonctionnalité est peu utilisée et son bon fonctionnement pour simuler un multiplexeur I2C n'est pas garanti.

## i2c get register

![](/images/fr/reference_manual/comm/i2cgetreg.png)

Renvoie la valeur du registre donné (0-255) du périphérique I2C donné (0-127). Consultez la fiche technique du périphérique I2C pour connaître l'adresse du périphérique et l'affectation des registres.

En cas de succès, ce bloc renvoie une valeur positive sur 8 bits (0-255). Une valeur de retour négative indique une erreur, telle que l'absence de réponse I2C.

## i2c set register

![](/images/fr/reference_manual/comm/i2csetreg.png)

Écrit un octet de 8 bits (0-255) dans le périphérique I2C et le registre donnés.

## i2c read list

![](/images/fr/reference_manual/comm/i2cread.png)

Reçoit plusieurs octets du périphérique I2C donné. L'appelant fournit une liste ou un tableau d'octets dont la longueur correspond au nombre d'octets à lire. En cas de succès, cette opération remplace les éléments de cette liste ou de ce tableau d'octets par les octets lus depuis le périphérique.

Les opérations de lecture I2C doivent spécifier une adresse de registre du périphérique à partir de laquelle la lecture doit commencer. Cela se fait généralement en exécutant d'abord une opération d'écriture I2C, où la valeur écrite est l'adresse du registre de lecture souhaité. Cela positionne le pointeur de lecture à l'adresse donnée. Les lectures suivantes continueront à lire à partir de cette adresse en s'incrémentant automatiquement, jusqu'à ce que suffisamment d'octets aient été lus pour remplir la liste fournie. Cependant, tous les périphériques I2C ne prennent pas en charge l'auto-incrémentation de l'adresse ; vérifiez donc la fiche technique du périphérique.

**Remarque :** La taille des tampons matériels I2C varie. Pour maximiser la portabilité, il est préférable de ne pas lire plus de 32 octets à la fois.

## i2c write list

![](/images/fr/reference_manual/comm/i2cwrite.png)

Envoie plusieurs octets au périphérique I2C spécifié. La liste doit contenir des entiers compris entre 0 et 255.

Vous pouvez également envoyer un tableau d'octets ou une chaîne de caractères avec ce bloc. Notez que les chaînes sont encodées en UTF-8, donc tout caractère en dehors de l'ASCII 7 bits sera envoyé sous forme de séquence multi-octets.

Comme pour l'opération de lecture I2C, l'opération d'écriture doit également spécifier une adresse de registre de destination où l'écriture commencera. Par conséquent, le premier octet de l'opération d'écriture est généralement l'adresse du registre de destination. Il est suivi des octets de données réels qui seront stockés à l'adresse de registre désignée et incrémentés séquentiellement, jusqu'à ce que toute la liste fournie soit écrite.

**Remarque :** La taille des tampons matériels I2C varie. Pour maximiser la portabilité, il est préférable de ne pas écrire plus de 32 octets à la fois.

## spi send

![](/images/fr/reference_manual/comm/spisend.png)

Envoie un octet (0-255) au périphérique SPI.

Le matériel SPI transmet et reçoit des données simultanément. À chaque impulsion d'horloge, un bit est lu sur la ligne d'entrée SPI tandis qu'un bit est émis sur la ligne de sortie SPI. Ce bloc ignore l'octet reçu depuis le bus SPI lors de l'envoi de l'octet.

## spi receive

![](/images/fr/reference_manual/comm/spirecv.png)

Lit un octet depuis le périphérique SPI tout en envoyant un octet nul (zéro) et renvoie l'octet reçu.

## serial open {.tabset}

### Description

![](/images/fr/reference_manual/comm/serialopen.png)

Ouvre le port série au débit en bauds (baud rate) spécifié. Cela est nécessaire avant de commencer à utiliser la communication par port série.

Selon le microcontrôleur utilisé, les ports série se trouvent sur différentes broches de la carte. Veuillez vous référer à la section [Broches spéciales](/fr/special_pins) du wiki pour obtenir les informations sur les numéros de broches spécifiques à votre carte.

> La prise en charge du port série n'est PAS disponible pour les appareils micro:bit v1 en raison d'un manque de support matériel. Cependant, il existe un bloc **« soft serial write »** conçu pour ces environnements limités. Notez qu'il fonctionne uniquement en émission sur n'importe quelle broche numérique disponible !
{.is-warning}

### Exemple

| Votre navigateur ne peut pas lire le fichier vidéo fourni. Vidéo TinkerCad | ![](/images/fr/reference_manual/comm/codeserialtest.png) |
| --- | --- |

Cet exemple vous permet de découvrir l'ensemble de blocs du port série de la manière la plus simple possible. Le programme d'exemple utilise tous les blocs du port série.

Connectez simplement les broches 0 et 1 de votre micro:bit v2 avec un câble à pinces crocodile, créant ainsi un circuit en boucle (loopback).

Cela permettra au programme d'exemple de transmettre la chaîne « HELLO » sur la broche 1 et de la recevoir en continu sur la broche 0 lorsque le bouton A est pressé.

Lorsque vous avez terminé, vous pouvez appuyer sur le bouton B pour fermer le port série.

> **REMARQUE :** Le délai de 500 ms inséré dans la boucle de lecture/affichage du code d'exemple n'est là que pour rendre toutes les lettres affichées visibles.  
> Le bloc **read serial** fonctionne sans aucun délai.
{.is-info}

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_serialtest.ubp)

## serial close

![](/images/fr/reference_manual/comm/serialclose.png)

Ferme et met fin aux communications sur le port série.

## serial read

![](/images/fr/reference_manual/comm/serialread.png)

Renvoie un tableau d'octets contenant les données lues depuis le port série. Dans les cas où ces octets représentent des valeurs Unicode de caractères, ils doivent être convertis en lettres réelles à l'aide du bloc **string from unicode**. Une autre façon de convertir le tampon série en chaîne de caractères consiste à utiliser le bloc **join**, où le premier emplacement est vide et le second contient la variable du tampon série.

![](/images/fr/reference_manual/comm/bytearrayvalue.png)

Voici un exemple de lecture de la chaîne « HELLO » extraite du programme d'exemple ci-dessus. Ce que vous voyez correspond aux codes de caractères décimaux des lettres :  
H : 72  
E : 69  
L : 76  
L : 76  
O : 79

![](/images/fr/reference_manual/comm/serialreadbytearray.png)

En supposant que le tampon série lu contienne le mot HELLO (72,69,76,76,79), nous pouvons convertir le tampon en chaîne de caractères via le bloc join :

![](/images/fr/reference_manual/comm/serialreadjoinhello.png)

> Les tableaux d'octets contiennent des valeurs d'octets comprises entre 0 et 255.
{.is-info}

## serial write

![](/images/fr/reference_manual/comm/serialwrite.png)

Écrit un octet, une chaîne de caractères ou un tableau d'octets sur le port série. Les données à écrire doivent faire 128 octets ou moins. Des quantités de données plus importantes peuvent être écrites avec le bloc rapporteur **serial write**.

Si vous souhaitez écrire un tableau d'octets sur le port série, vous pouvez facilement en créer un avec le bloc [**as byte array**](/fr/reference_manual/data#as-byte-array) dans la catégorie de blocs Données (Data).

Voici une image de ce que produit ce bloc :

![](/images/fr/reference_manual/comm/asbytearrayresult.png)

## serial write starting at

![](/images/fr/reference_manual/comm/serialwritereporter.png)

Écrit un tableau d'octets sur le port série à partir du décalage d'octet donné et renvoie le nombre d'octets écrits. Grâce à ce bloc, une boucle MicroBlocks peut écrire efficacement un long tableau d'octets sur le port série.

![](/images/fr/reference_manual/comm/serial_write_loop.png)

## soft serial write

![](/images/fr/reference_manual/comm/softserialwrite.png)

Écrit un octet sur le port série logiciel désigné. Utilisé avec les appareils qui ne disposent pas d'une puce UART dédiée, par exemple : micro:bit v1.

Ce bloc vous offre la flexibilité d'émettre sur n'importe quelle broche numérique du microcontrôleur.  
Le débit maximal est de 115200 bauds.

Notez que la broche utilisée pour ce bloc doit être connectée à la broche RECEIVE (réception) de l'autre microcontrôleur, et que l'autre microcontrôleur doit être configuré au même débit en bauds.

## duelink receive

![](/images/fr/reference_manual/comm/duelinkreceive.png)

Renvoie un tableau d'octets contenant les données lues depuis le périphérique DUELink.

## duelink send

![](/images/fr/reference_manual/comm/duelinksend.png)

Écrit un tableau d'octets vers le périphérique DUELink à partir du décalage d'octet donné et renvoie le nombre d'octets écrits. Grâce à ce bloc, une boucle MicroBlocks peut écrire efficacement un long tableau d'octets vers le périphérique.
