---
title: Données
description: 
published: true
date: 2026-12-01T00:47:43.258Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:55:14.582Z
---
# Données {.tabset}

| ![](/images/fr/reference_manual/menus/menu_data_70p.png) | [![](/images/fr/reference_manual/data/item_50p.png)](/fr/reference_manual/data#item) [![](/images/fr/reference_manual/data/length_50p.png)](/fr/reference_manual/data#length-of) [![](/images/fr/reference_manual/data/join_50p.png)](/fr/reference_manual/data#join) [![](/images/fr/reference_manual/data/list_50p.png)](/fr/reference_manual/data#list)<br>[![](/images/fr/reference_manual/data/addlist_50p.png)](/fr/reference_manual/data#add-to-list) [![](/images/fr/reference_manual/data/replace_50p.png)](/fr/reference_manual/data#replace-item) [![](/images/fr/reference_manual/data/delete_50p.png)](/fr/reference_manual/data#delete-item)<br>[![](/images/fr/reference_manual/data/find_50p.png)](/fr/reference_manual/data#find) [![](/images/fr/reference_manual/data/copy_50p.png)](/fr/reference_manual/data#copy) [![](/images/fr/reference_manual/data/split_50p.png)](/fr/reference_manual/data#split)<br>[![](/images/fr/reference_manual/data/joinitems_50p.png)](/fr/reference_manual/data#join-items-of-list) [![](/images/fr/reference_manual/data/unicode_50p.png)](/fr/reference_manual/data#unicode) [![](/images/fr/reference_manual/data/stringunicode_50p.png)](/fr/reference_manual/data#string-from-unicode)<br>[![](/images/fr/reference_manual/data/newlist_50p.png)](/fr/reference_manual/data#new-list) [![](/images/fr/reference_manual/data/newbyte_50p.png)](/fr/reference_manual/data#new-byte-array) [![](/images/fr/reference_manual/data/asbytearray_50p.png)](/fr/reference_manual/data#as-byte-array)<br>[![](/images/fr/reference_manual/data/freemem_50p.png)](/fr/reference_manual/data#free-memory) |
| --- | --- |

## item {.tabset}

### Description

![](/images/fr/reference_manual/data/item.png)  
 Renvoie le n-ième caractère d'une chaîne de caractères ou le n-ième élément d'une liste, selon le type de la valeur d'entrée.

### Exemple

Le programme initialise deux variables : une chaîne de caractères et une liste.  
 Il affiche ensuite le neuvième caractère de la chaîne et le deuxième élément de la liste.

![](/images/fr/reference_manual/data/code_item.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_item.ubp)

## length of {.tabset}

### Description

![](/images/fr/reference_manual/data/length.png)  
 Renvoie la longueur (nombre de caractères) d'une chaîne de caractères ou la longueur (nombre d'éléments) d'une liste, selon le type de la valeur d'entrée.

### Exemple

Le programme affiche les longueurs de la chaîne de caractères et de la liste.  
 Pour formater les deux groupes d'affichage avec un saut de ligne, un bloc `STRING FROM UNICODE 10` est utilisé.

![](/images/fr/reference_manual/data/code_length.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_length.ubp)

## join {.tabset}

### Description

![](/images/fr/reference_manual/data/join.png)  
 Combine des chaînes de caractères ou des listes et renvoie le résultat. Les deux entrées doivent être du même type.

### Exemple

Le programme affiche deux chaînes de caractères jointes et deux listes jointes.  
 Notez que l'affichage des listes jointes n'indique que le nombre total d'éléments de la liste résultante.  
 Pour obtenir réellement la liste des éléments, il faut utiliser le bloc `JOIN ITEMS OF LIST`.  
 Voir l'exemple plus bas.

![](/images/fr/reference_manual/data/code_join.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_join.ubp)

## list {.tabset}

### Description

![](/images/fr/reference_manual/data/list.png)  
 Ce bloc crée une liste. Le nombre d'éléments peut varier de zéro (liste vide) jusqu'à la limite autorisée par la mémoire disponible. Des éléments supplémentaires peuvent être ajoutés en développant les zones de saisie à l'aide du triangle blanc.

### Exemple

Le programme illustre la création d'une liste vide et d'une liste contenant quatre éléments.

![](/images/fr/reference_manual/data/code_list.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_list.ubp)

## add to list {.tabset}

### Description

![](/images/fr/reference_manual/data/addlist.png)

Ajoute un élément à la fin d'une liste. Comme les listes peuvent contenir n'importe quel type de données, l'élément ajouté peut être de n'importe quel type.

### Exemple

Le programme ajoute trois éléments à une liste vide appelée **animals**.  
 La liste et ses éléments sont affichés. Pour afficher chaque élément de la liste, le bloc `JOIN ITEMS OF LIST` est utilisé, avec une **virgule** comme séparateur.

![](/images/fr/reference_manual/data/code_addlist.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_addlist.ubp)

## replace item {.tabset}

### Description

![](/images/fr/reference_manual/data/replace.png)  
 Remplace le n-ième élément d'une liste par la valeur spécifiée en entrée.  
 La numérotation des éléments commence à 1.

### Exemple

Le programme initialise une liste vide et y ajoute trois éléments.  
 Ensuite, l'élément numéro 2 (dog) est remplacé par fish.  
 Les éléments de la liste sont affichés.

![](/images/fr/reference_manual/data/code_replace.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_replace.ubp)

## delete item {.tabset}

### Description

![](/images/fr/reference_manual/data/delete.png)  
 Supprime le n-ième élément d'une liste. La taille de la liste résultante est réduite d'autant.

### Exemple

Le programme supprime le premier élément de la liste (cat), puis affiche les éléments restants de la liste.

![](/images/fr/reference_manual/data/code_delete.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_delete.ubp)

## find {.tabset}

### Description

![](/images/fr/reference_manual/data/find.png)  
 Recherche une chaîne dans une autre chaîne ou un élément dans une liste. Une recherche dans une chaîne renvoie la position du caractère correspondant. Une recherche dans une liste renvoie le numéro de l'élément correspondant. Si aucune correspondance n'est trouvée, le bloc renvoie -1.

Le mode étendu de `find` (`starting at`) permet de démarrer la recherche à une position de caractère choisie pour les chaînes. Le même mode appliqué aux listes permet de démarrer la recherche au numéro d'élément choisi.

### Exemple

Les variables locales **string** et **animals** sont initialisées respectivement comme chaîne de caractères et comme liste.

La première série de recherches s'effectue sur la chaîne, à la recherche des occurrences de "is".  
 La première correspondance est trouvée au caractère numéro 3. La deuxième recherche commence au caractère numéro 5 et localise la cible au caractère numéro 6. La troisième recherche commence à la fin de la chaîne et ne trouve donc aucune correspondance, renvoyant -1.

La recherche dans la liste pour "dog" le localise à l'élément numéro 2 de la liste. La deuxième recherche dans la liste pour "bird" est configurée pour démarrer à l'élément numéro 3 et le trouve directement à cet endroit. Il n'y a pas de "fish" dans la liste, la recherche renvoie donc -1.

![](/images/fr/reference_manual/data/code_find.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_find.ubp)

## copy {.tabset}

### Description

![](/images/fr/reference_manual/data/copy.png)  
 Copie une chaîne de caractères entre les positions de caractères spécifiées, ou une liste entre les numéros d'éléments spécifiés. Pour spécifier le paramètre **to**, il faut accéder au mode étendu en cliquant sur le triangle blanc.

### Exemple

L'exemple initialise une chaîne de 17 caractères et une liste de trois éléments.

La première opération de copie de chaîne copie la chaîne à partir du cinquième caractère jusqu'à la fin : **is a string,**  
 La deuxième copie de chaîne extrait les caractères 11 à 13 : **str**.  
 La troisième copie de chaîne ne trouve rien, car la position de départ se situe au-delà de la fin de la chaîne.

Les opérations de copie de liste extraient respectivement le troisième élément **bird**, le premier élément **cat**, et zéro élément.

Notez que toutes les copies de liste renvoient des résultats au format liste.

![](/images/fr/reference_manual/data/code_copy.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_copy.ubp)

## split {.tabset}

### Description

![](/images/fr/reference_manual/data/split.png)  
 Renvoie une liste en découpant la chaîne spécifiée selon le délimiteur optionnel. Si aucun délimiteur n'est spécifié, la chaîne est découpée caractère par caractère.

Normalement, le découpage de chaînes génère une liste dont les éléments sont des chaînes de caractères. Cependant, les chaînes contiennent souvent des données numériques qui doivent être traitées comme des nombres. Pour répondre à ce besoin, un nouveau paramètre a été ajouté au bloc `split`, comme indiqué ci-dessous :

![split2.png](/images/fr/reference_manual/data/split2.png)

En définissant le paramètre **convert numbers** sur vrai (`true`), il est possible de générer des éléments de liste où les données numériques sont converties en nombres.

### Exemple

![](/images/fr/reference_manual/data/code_split_ex1.png)  
 La chaîne délimitée par des virgules est découpée selon le délimiteur virgule en une liste de trois éléments.  
 données numériques  
 ![](/images/fr/reference_manual/data/code_split_ex2.png)  
 Une chaîne qui inclut un caractère de saut de ligne après ABC est découpée selon le délimiteur saut de ligne en une liste de deux éléments.

![](/images/fr/reference_manual/data/code_split_ex3.png)  
 Ici, nous découpons l'**URL des derniers téléchargements de MicroBlocks** en ses différents composants à l'aide du délimiteur `/`.

![](/images/fr/reference_manual/data/code_split_ex4.png)  
 ![](/images/fr/reference_manual/data/code_split_ex5.png)  
 Si vous copiez des données numériques depuis une autre application (par exemple une calculatrice) ou une page web, elles peuvent arriver dans un format mis en forme. Nous pouvons les convertir au format entier grâce à une série d'opérations simples.

![](/images/fr/reference_manual/data/code_split1_ex1.png)  
 ![](/images/fr/reference_manual/data/code_split2_ex2.png)

De même, les chaînes qui contiennent des données numériques peuvent être traitées soit comme des chaînes, soit comme des nombres, selon le réglage du paramètre **convert numbers**.

## Avancé

## join items of list {.tabset}

### Description

![](/images/fr/reference_manual/data/joinitems.png)  
 Ce bloc `join` prend les éléments d'une liste et les combine en une chaîne de caractères. Si le mode étendu est utilisé et qu'un séparateur est spécifié, les éléments de la liste sont délimités par ce séparateur. N'importe quelle chaîne peut être utilisée comme séparateur.  
 Notez qu'il n'y a pas de séparateur après le dernier élément de la liste.

### Exemple

Le programme initialise une liste de trois éléments puis affiche les éléments à l'aide d'un séparateur.

![](/images/fr/reference_manual/data/code_joinitems.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_joinitems.ubp)

## unicode {.tabset}

### Description

![](/images/fr/reference_manual/data/unicode.png)  
 Renvoie la valeur Unicode du n-ième caractère de la chaîne d'entrée. Le numéro de caractère saisi doit être compris entre 1 et la longueur de la chaîne. Ce bloc est l'opération inverse du bloc `STRING FROM UNICODE` suivant.

### Exemple

Le programme affiche la valeur Unicode du troisième caractère de la chaîne "HELLO" ; L = 76.

![](/images/fr/reference_manual/data/code_unicode.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_unicode.ubp)

## string from unicode {.tabset}

### Description

![](/images/fr/reference_manual/data/stringunicode.png)  
 Renvoie le symbole de caractère Unicode correspondant au nombre décimal saisi.

### Exemple

Le programme génère les lettres majuscules de l'alphabet à partir de leurs codes Unicode et les affiche. Lettre A = 65, Z = 90.

![](/images/fr/reference_manual/data/code_stringunicode.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_stringunicode.ubp)

## new list {.tabset}

### Description

![](/images/fr/reference_manual/data/newlist.png)  
 Crée une nouvelle liste de n éléments spécifiés, sous réserve de disponibilité mémoire.  
 Les éléments de la liste créée peuvent être initialisés à n'importe quelle valeur à l'aide de l'option du bloc **with all _**.

### Exemple

Une nouvelle liste de douze éléments est créée. Tous les éléments sont initialisés à la valeur 999. Ensuite, la liste est affichée.

![](/images/fr/reference_manual/data/code_newlist.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_newlist.ubp)

## new byte array {.tabset}

### Description

![](/images/fr/reference_manual/data/newbyte.png)  
 Crée un tableau de n octets spécifiés, sous réserve de disponibilité mémoire. Chaque élément a la taille d'un octet et peut recevoir des valeurs comprises entre 0 et 255.

### Exemple

Un nouveau tableau d'octets de neuf éléments est créé. Tous les éléments sont initialisés à la valeur hexadécimale FF (0xFF). Ensuite, le premier et le dernier élément du tableau sont affichés.

![](/images/fr/reference_manual/data/code_newbyte.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_newbyte.ubp)

## as byte array {.tabset}

### Description

![](/images/fr/reference_manual/data/asbytearray.png)  
 Convertit un octet, une liste ou une chaîne spécifiée en un tableau d'octets. Chaque élément correspond à la valeur Unicode des lettres de la chaîne dans la plage 0-255.

Ce bloc est particulièrement utile lorsqu'il est utilisé avec les blocs d'E/S série (`Serial IO`), où il peut être nécessaire de fournir un tableau d'octets en entrée.

### Exemple

Le bloc d'écriture série (`serial write`) est utilisé pour envoyer la chaîne HELLO sous forme de tableau d'octets. Le bouclage des broches 0 et 1 permet de lire et d'afficher le message envoyé sur l'écran du micro:bit.

![](/images/fr/reference_manual/data/code_asbytearray.png)

> Veuillez noter que dans l'exemple ci-dessus, l'affectation de **as byte array HELLO** à la variable BUFFER n'est pas nécessaire. Elle est uniquement effectuée pour illustrer l'utilisation du bloc « as byte array ». Vous auriez tout aussi bien pu utiliser la version plus simple : **serial write HELLO**.
{.is-info}

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_asbytearray.ubp)

## free memory {.tabset}

### Description

![](/images/fr/reference_manual/data/freemem.png)

Renvoie une chaîne indiquant le nombre de mots de 32 bits de mémoire dynamique disponibles pour allouer de nouveaux objets (chaînes, listes ou tableaux d'octets). Cliquer sur le bouton d'arrêt libère toute la mémoire. Juste après avoir cliqué sur le bouton d'arrêt, ce bloc indique la mémoire dynamique totale disponible sur un appareil donné. Les appareils disposent de quantités différentes de mémoire dynamique, selon la quantité de RAM fournie par le matériel. Par exemple, le micro:bit v2 dispose de beaucoup plus de RAM que le micro:bit d'origine.

### Exemple

Les blocs suivants affichent la mémoire libre disponible pour différents microcontrôleurs.

| **Microcontrôleur** | **Mémoire libre** | **Microcontrôleur** | **Mémoire libre** |
| --- | --- | --- | --- |
| **Boardie** | ![](/images/fr/reference_manual/data/code_free_boardie.png) | **M5Stack** | ![](/images/fr/reference_manual/data/code_free_m5stack.png) |
| **Clue** | ![](/images/fr/reference_manual/data/code_free_clue.png) | **micro:bit** | ![](/images/fr/reference_manual/data/code_free_microbitv2.png) |
| **ESP32** | ![](/images/fr/reference_manual/data/code_free_esp32.png) | **Pico-W** | ![](/images/fr/reference_manual/data/code_free_picow.png) |
