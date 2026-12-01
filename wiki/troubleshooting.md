---
title: Dépannage
description: Comment reconnaître et résoudre les problèmes
published: true
date: 2026-12-01T00:56:48.803Z
tags: 
editor: markdown
dateCreated: 2024-03-25T13:15:23.505Z
---
(Note : Cette page est en cours de rédaction.)

## Impossible de se connecter via USB

Voici les points à vérifier :

1. Le micrologiciel (Firmware) MicroBlocks a-t-il été installé sur la carte ?
2. Si vous exécutez MicroBlocks dans un navigateur, s'agit-il de Chrome ou d'Edge ? (Le navigateur doit prendre en charge l'API WebSerial.)
3. La carte est-elle connectée à l'ordinateur avec un câble série USB ?
4. Le câble série USB est-il un câble de données ? (Un câble de charge uniquement ne fonctionnera pas.) Savez-vous s'il est en bon état ? Essayez un autre câble si vous en avez un disponible.

## Liste des erreurs d'exécution

Voici une liste des messages d'erreur d'exécution possibles :

- Insufficient memory to allocate object
- Needs a list
- Needs a boolean
- Needs an integer
- Needs a string
- Those objects cannot be compared for equality
- List size must be a non-negative integer
- List or string index must be an integer
- List or string index out of range
- A ByteArray can only store integer values between 0 and 255
- Hexadecimal input must between between -1FFFFFFF and 1FFFFFFF
- I2C device ID must be between 0 and 127
- I2C register must be between 0 and 255
- I2C value must be between 0 and 255
- Attempt to access an argument outside of a function
- for-loop argument must be a positive integer or list
- Insufficient stack space
- Primitive not implemented in this virtual machine
- Not enough arguments passed to primitive
- The maximum wait time is 3600000 milliseconds (one hour)
- This board does not support WiFi
- Division (or modulo) by zero is not defined
- Argument index out of range
- Needs an indexable type such as a string or list
- All arguments to join must be the same type (e.g. lists)
- I2C transfer failed
- Needs a byte array
- Serial port not open
- Serial port write is limited to 128 bytes
- Needs a list of integers
- Needs a value between 0 and 255
- Range increment must be a positive integer
- Needs an integer or a list of integers
- Not connected to a WiFi network
- Cannot convert that to an integer
- Cannot convert that to a boolean
- Cannot convert that to a list
- Cannot convert that to a byte array
- Unknown datatype
- Unicode values must be between 0 and 1114111 (0x10FFFF)
- Cannot use this feature when board is connected to IDE via Bluetooth
- Needs an 8-bit bitmap: a list containing the bitmap width and contents (a byte array)
- Needs a color palette: a list of positive 24-bit integers representing RGB values

Si vous savez quel bloc produit une erreur, le message d'erreur peut vous aider à comprendre ce qui ne va pas. Par exemple, si le message est « Needs a list », l'une des entrées du bloc nécessite une liste mais reçoit une valeur d'un autre type (par exemple un nombre ou une chaîne de caractères).

Malheureusement, MicroBlocks n'indique pas actuellement quel bloc a causé l'erreur. Vous devrez donc peut-être faire quelques expériences pour isoler le problème. Par exemple, vous pouvez diviser un script pour voir si l'erreur se produit dans la première partie du script. Si cette partie du script s'exécute sans erreur, vous pouvez ajouter des morceaux jusqu'à ce que l'erreur se produise. Si la première partie du script génère l'erreur, vous pouvez la diviser davantage.

Les messages d'erreur sont conçus pour être aussi explicites que possible. Certains sont clairement associés à une fonctionnalité spécifique. Par exemple, les messages d'erreur qui mentionnent « I2C » sont associés aux blocs de communication I2C.

### Erreurs d'exécution courantes

#### A ByteArray can only store integer values between 0 and 255

Contrairement aux listes, les tableaux d'octets (*byte arrays*) ne peuvent stocker que des nombres (pas de chaînes de caractères, de booléens ou d'autres objets) et ces nombres doivent être compris entre 0 et 255. Cette erreur se produit si vous essayez de stocker une valeur qui n'est pas un nombre ou un nombre en dehors de cette plage dans un tableau d'octets.

#### Insufficient memory to allocate object

MicroBlocks alloue de la mémoire pour les listes, les chaînes de caractères et les tableaux d'octets à partir d'un pool de mémoire de taille fixe. La quantité de mémoire disponible varie selon la carte. La mémoire est recyclée lorsque les objets ne sont plus utilisés.

Cette erreur se produit lorsqu'il n'y a pas assez de mémoire disponible pour répondre à une demande. Par exemple, vous obtiendrez cette erreur si vous essayez de créer une liste trop grande pour tenir dans la mémoire disponible.

Le bloc **free memory** dans la catégorie **Data** (Données) indique le nombre de mots de mémoire disponibles. Cliquer sur le bouton d'arrêt effacera toutes les variables globales (en mettant leurs valeurs à zéro) et libérera tous les objets alloués, maximisant ainsi la quantité d'espace libre.

#### Insufficient stack space

Cette erreur se produit lorsque la pile d'appels de fonction devient trop profonde. Elle est rare dans les petits projets simples, mais peut survenir lorsque les utilisateurs créent des projets plus vastes et plus complexes.

Une cause possible de cette erreur est l'utilisation du bloc **list** avec un grand nombre d'arguments :

![bigliststackerror.png](/images/fr/troubleshooting/bigliststackerror.png)

Ceci est un exemple extrême, mais même un bloc **list** contenant dix ou vingt éléments peut contribuer à cette erreur lorsqu'il est combiné avec d'autres utilisations de la pile.

Il est parfois préférable de construire une grande liste en ajoutant les éléments un par un ou en utilisant le bloc **split** sur une représentation sous forme de chaîne de caractères de la liste.

Une autre cause possible de l'erreur est une récursion profonde (ou infinie). Une récursion accidentelle peut se produire lorsqu'une fonction contient un appel direct ou indirect à elle-même :

![infiniterecursionstackerror.png](/images/fr/troubleshooting/infiniterecursionstackerror.png)

Une récursion intentionnelle avec une profondeur limitée est possible dans MicroBlocks. Par exemple, ceci fonctionne :

![factorialsuccess.png](/images/fr/troubleshooting/factorialsuccess.png)

mais pas ceci :

![factorialstackoverflow.png](/images/fr/troubleshooting/factorialstackoverflow.png)

Une autre cause possible de l'erreur **Insufficient stack space** est une séquence d'appels profondément imbriquée. Ce problème peut généralement être résolu en restructurant le programme. Un outil utile que les utilisateurs avancés peuvent utiliser pour comprendre la structure de leurs appels de fonction est la commande **show call tree** sur le bloc **define** d'une fonction :

![showcalltree.png](/images/fr/troubleshooting/showcalltree.png)

Pour éviter de manquer d'espace sur la pile, il faut éviter les appels profondément imbriqués, c'est-à-dire les appels qui sont fortement indentés dans le rapport de l'arbre d'appels. Dans l'exemple, l'appel à **measureLoopOverhead** a une profondeur de quatre niveaux. Il utilise 7 + 10 + 7 + 7 = 31 mots d'espace sur la pile. La taille maximale de la pile est d'un peu plus de 50 mots, donc ce programme ne dépassera pas l'espace de la pile.
