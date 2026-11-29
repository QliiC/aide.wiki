---
title: Données
description: 
published: true
date: 2026-11-29T20:15:40.004Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:55:14.582Z
---
# Données {.tabset}

| ![](/reference_manual/menus/menu_data_70p.png) | [![](/reference_manual/data/item_50p.png)](/fr/reference_manual/data#item) [![](/reference_manual/data/length_50p.png)](/fr/reference_manual/data#length-of) [![](/reference_manual/data/join_50p.png)](/fr/reference_manual/data#join) [![](/reference_manual/data/list_50p.png)](/fr/reference_manual/data#list)<br>[![](/reference_manual/data/addlist_50p.png)](/fr/reference_manual/data#add-to-list) [![](/reference_manual/data/replace_50p.png)](/fr/reference_manual/data#replace-item) [![](/reference_manual/data/delete_50p.png)](/fr/reference_manual/data#delete-item)<br>[![](/reference_manual/data/find_50p.png)](/fr/reference_manual/data#find) [![](/reference_manual/data/copy_50p.png)](/fr/reference_manual/data#copy) [![](/reference_manual/data/split_50p.png)](/fr/reference_manual/data#split)<br>[![](/reference_manual/data/joinitems_50p.png)](/fr/reference_manual/data#join-items-of-list) [![](/reference_manual/data/unicode_50p.png)](/fr/reference_manual/data#unicode) [![](/reference_manual/data/stringunicode_50p.png)](/fr/reference_manual/data#string-from-unicode)<br>[![](/reference_manual/data/newlist_50p.png)](/fr/reference_manual/data#new-list) [![](/reference_manual/data/newbyte_50p.png)](/fr/reference_manual/data#new-byte-array) [![](/reference_manual/data/asbytearray_50p.png)](/fr/reference_manual/data#as-byte-array)<br>[![](/reference_manual/data/freemem_50p.png)](/fr/reference_manual/data#free-memory) |
| --- | --- |

## item {.tabset}

### Description

![](/reference_manual/data/item.png)  
 Renvoie le n-ième caractère d'une chaîne de caractères ou le n-ième élément d'une liste, selon le type de la valeur d'entrée.

### Exemple

Le programme initialise deux variables : une chaîne de caractères et une liste.  
 Il affiche ensuite le neuvième caractère de la chaîne et le deuxième élément de la liste.

![](/reference_manual/data/code_item.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_item.ubp)

## length of {.tabset}

### Description

![](/reference_manual/data/length.png)  
 Renvoie la longueur (nombre de caractères) d'une chaîne de caractères ou la longueur (nombre d'éléments) d'une liste, selon le type de la valeur d'entrée.

### Exemple

Le programme affiche la longueur de la chaîne de caractères et celle de la liste.  
 Pour séparer les deux groupes d'affichage par un saut de ligne, un bloc STRING FROM UNICODE 10 est utilisé.

![](/reference_manual/data/code_length.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_length.ubp)

## join {.tabset}

### Description

![](/reference_manual/data/join.png)  
 Combine des chaînes de caractères ou des listes et renvoie le résultat. Les deux entrées doivent être du même type.

### Exemple

Le programme affiche deux chaînes de caractères jointes et deux listes jointes.  
 Notez que l'affichage des listes jointes n'indique que le nombre total d'éléments de la liste résultante.  
 Pour obtenir la liste détaillée des éléments, vous devez utiliser le bloc JOIN ITEMS OF LIST.  
 Voir l'exemple ci-dessous.

![](/reference_manual/data/code_join.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_join.ubp)

## list {.tabset}

### Description

![](/reference_manual/data/list.png)  
 Ce bloc crée une liste. Le nombre d'éléments peut varier de zéro (liste vide) jusqu'à la limite permise par la mémoire disponible. Vous pouvez ajouter des éléments supplémentaires en développant les zones de saisie à l'aide du triangle blanc.

### Exemple

Le programme montre la création d'une liste vide et d'une liste contenant quatre éléments.

![](/reference_manual/data/code_list.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_list.ubp)

## add to list {.tabset}

### Description

![](/reference_manual/data/addlist.png)

Ajoute un élément à la fin d'une liste. Comme les listes peuvent contenir n'importe quel type de données, l'élément ajouté peut être de n'importe quel type.

### Exemple

Le programme ajoute trois éléments à une liste vide appelée **animals**.  
 La liste et ses éléments sont affichés. Pour afficher chaque élément de la liste, le bloc JOIN ITEMS OF LIST est utilisé, avec une **virgule** comme séparateur.

![](/reference_manual/data/code_addlist.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_addlist.ubp)

## replace item {.tabset}

### Description

![](/reference_manual/data/replace.png)  
 Remplace le n-ième élément d'une liste par la valeur spécifiée en entrée.  
 La numérotation des éléments commence à 1.

### Exemple

Le programme initialise une liste vide et y ajoute trois éléments.  
 Ensuite, l'élément numéro 2 (dog) est remplacé par fish.  
 Les éléments de la liste sont affichés.

![](/reference_manual/data/code_replace.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_replace.ubp)

## delete item {.tabset}

### Description

![](/reference_manual/data/delete.png)  
 Supprime le n-ième élément d'une liste. La taille de la liste résultante est réduite d'autant.

### Exemple

Le programme supprime le premier élément de la liste (cat), puis affiche les éléments restants de la liste.

![](/reference_manual/data/code_delete.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_delete.ubp)

## find {.tabset}

### Description

![](/reference_manual/data/find.png)  
 Recherche une chaîne de caractères dans une autre chaîne ou un élément dans une liste. Une recherche dans une chaîne renvoie la position du caractère correspondant. Une recherche dans une liste renvoie le numéro de l'élément correspondant. Si aucune correspondance n'est trouvée, le bloc renvoie -1.

Le mode étendu de recherche (starting at) permet de démarrer la recherche à partir d'une position de caractère choisie pour les chaînes. Le même mode appliqué aux listes permet de démarrer la recherche à partir du numéro d'élément choisi.

### Exemple

Les variables locales **string** et **animals** sont initialisées respectivement comme chaîne de caractères et comme liste.

La première série de recherches porte sur la chaîne, à la recherche des occurrences de « is ».  
 La première correspondance est trouvée au caractère numéro trois. La deuxième recherche démarre au caractère numéro cinq et localise la cible au caractère numéro six. La troisième recherche dans la chaîne démarre à la fin de celle-ci, ne trouve donc aucune correspondance et renvoie -1.

La recherche dans la liste pour « dog » le localise à l'élément numéro deux. La deuxième recherche dans la liste pour « bird » est configurée pour démarrer à l'élément numéro trois et le trouve immédiatement. Il n'y a pas de « fish » dans la liste, donc la recherche renvoie -1.

![](/reference_manual/data/code_find.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_find.ubp)

## copy {.tabset}

### Description

![](/reference_manual/data/copy.png)  
 Copie une chaîne de caractères entre des positions de caractères spécifiées, ou une liste entre des numéros d'éléments spécifiés. Pour spécifier le paramètre **to**, vous devez accéder au mode étendu en cliquant sur le triangle blanc.

### Exemple

L'exemple initialise une chaîne de 17 caractères et une liste de trois éléments.

La première opération de copie de chaîne copie la chaîne à partir du caractère cinq jusqu'à la fin : **is a string,**  
 La deuxième copie de chaîne extrait les caractères 11 à 13 : **str**.  
 La troisième copie de chaîne ne trouve rien, car la position de départ est au-delà de la fin de la chaîne.

Les opérations de copie de liste extraient respectivement le troisième élément **bird**, le premier élément **cat**, et zéro élément.

Notez que toutes les copies de liste renvoient des résultats au format liste.

![](/reference_manual/data/code_copy.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_copy.ubp)

## split {.tabset}

### Description

![](/reference_manual/data/split.png)  
 Renvoie une liste en découpant la chaîne spécifiée selon le délimiteur optionnel. Si aucun délimiteur n'est spécifié, la chaîne est découpée caractère par caractère.

Normalement, le découpage de chaînes génère une liste dont les éléments sont des chaînes de caractères. Cependant, les chaînes contiennent souvent des données numériques qui doivent être traitées comme des nombres. Pour répondre à ce besoin, un nouveau paramètre a été ajouté au bloc split, comme illustré ci-dessous :

![split2.png](/reference_manual/data/split2.png)

En définissant le paramètre **convert numbers** sur vrai (true), il est possible de générer des éléments de liste où les données numériques sont converties en nombres.

### Exemple

![](/reference_manual/data/code_split_ex1.png)  
 La chaîne séparée par des virgules est découpée selon le délimiteur virgule en une liste de trois éléments.  
 données numériques  
 ![](/reference_manual/data/code_split_ex2.png)  
 Une chaîne qui inclut un caractère de saut de ligne après ABC est découpée selon le délimiteur de saut de ligne en une liste de deux éléments.

![](/reference_manual/data/code_split_ex3.png)  
 Ici, nous découpons l'**URL des derniers téléchargements de MicroBlocks** en ses différents composants selon le délimiteur /.

![](/reference_manual/data/code_split_ex4.png)  
 ![](/reference_manual/data/code_split_ex5.png)  
 Si vous copiez des données numériques depuis une autre application (par ex. : une calculatrice) ou une page web, elles peuvent arriver dans un format édité. Nous pouvons les convertir au format entier par une série d'opérations simples.

![](/reference_manual/data/code_split1_ex1.png)  
 ![](/reference_manual/data/code_split2_ex2.png)

De même, les chaînes qui contiennent des données numériques peuvent être traitées soit comme des chaînes, soit comme des nombres, selon le réglage du paramètre **convert numbers**.

## Avancé

## join items of list {.tabset}

### Description

![](/reference_manual/data/joinitems.png)  
 Ce bloc prend les éléments d'une liste et les combine en une chaîne de caractères. Si le mode étendu est utilisé et qu'un séparateur est spécifié, les éléments de la liste sont séparés par ce séparateur. N'importe quelle chaîne peut être utilisée comme séparateur.  
 Notez qu'il n'y a pas de séparateur après le dernier élément de la liste.

### Exemple

Le programme initialise une liste de trois éléments puis affiche les éléments en utilisant un séparateur.

![](/reference_manual/data/code_joinitems.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_joinitems.ubp)

## unicode {.tabset}

### Description

![](/reference_manual/data/unicode.png)  
 Renvoie la valeur Unicode du n-ième caractère de la chaîne d'entrée. Le numéro de caractère saisi doit être compris entre 1 et la longueur de la chaîne. Ce bloc est l'opération inverse du bloc STRING FROM UNICODE suivant.

### Exemple

Le programme affiche la valeur Unicode du troisième caractère de la chaîne « HELLO » ; L = 76.

![](/reference_manual/data/code_unicode.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_unicode.ubp)

## string from unicode {.tabset}

### Description

![](/reference_manual/data/stringunicode.png)  
 Renvoie le caractère Unicode correspondant au nombre décimal saisi.

### Exemple

Le programme génère les lettres majuscules de l'alphabet à partir de leurs codes Unicode et les affiche. Lettre A = 65, Z = 90.

![](/reference_manual/data/code_stringunicode.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_stringunicode.ubp)

## new list {.tabset}

### Description

![](/reference_manual/data/newlist.png)  
 Crée une nouvelle liste de n éléments spécifiés, sous réserve de mémoire disponible.  
 Les éléments de la liste créée peuvent être initialisés à n'importe quelle valeur à l'aide de l'option du bloc **with all _**.

### Exemple

Une nouvelle liste de douze éléments est créée. Tous les éléments sont initialisés à la valeur 999. Ensuite, la liste est affichée.

![](/reference_manual/data/code_newlist.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_newlist.ubp)

## new byte array {.tabset}

### Description

![](/reference_manual/data/newbyte.png)  
 Crée un tableau de n octets spécifiés, sous réserve de mémoire disponible. Chaque élément a la taille d'un octet et peut recevoir des valeurs comprises entre 0 et 255.

### Exemple

Un nouveau tableau d'octets de neuf éléments est créé. Tous les éléments sont initialisés à la valeur hexadécimale FF (0xFF). Ensuite, le premier et le dernier élément du tableau sont affichés.

![](/reference_manual/data/code_newbyte.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_newbyte.ubp)

## as byte array {.tabset}

### Description

![](/reference_manual/data/asbytearray.png)  
 Convertit un octet, une liste ou une chaîne spécifiée en un tableau d'octets. Chaque élément correspond à la valeur Unicode des lettres de la chaîne dans la plage 0-255.

Ce bloc est particulièrement utile avec les blocs d'E/S série (Serial IO), où il peut être nécessaire de fournir un tableau d'octets en entrée.

### Exemple

Le bloc d'écriture série (serial write) est utilisé pour envoyer la chaîne HELLO sous forme de tableau d'octets. Le bouclage des broches 0 et 1 permet de lire et d'afficher le message envoyé sur l'écran du micro:bit.

![](/reference_manual/data/code_asbytearray.png)

> Veuillez noter que dans l'exemple ci-dessus, l'affectation de **as byte array HELLO** à la variable BUFFER n'est pas nécessaire. Elle est uniquement effectuée pour illustrer l'utilisation du bloc « as byte array ». Nous aurions facilement pu utiliser la version plus simple : **serial write HELLO**.
{.is-info}

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_asbytearray.ubp)

## free memory {.tabset}

### Description

![](/reference_manual/data/freemem.png)

Renvoie une chaîne indiquant le nombre de mots de 32 bits de mémoire dynamique disponibles pour allouer de nouveaux objets (chaînes, listes ou tableaux d'octets). Cliquer sur le bouton d'arrêt libère toute la mémoire. Juste après avoir cliqué sur le bouton d'arrêt, ce bloc indique la mémoire dynamique totale disponible sur un appareil donné. Les appareils disposent de quantités différentes de mémoire dynamique, selon la quantité de RAM fournie par le matériel. Par exemple, le micro:bit v2 dispose de beaucoup plus de RAM que le micro:bit original.

### Exemple

Les blocs suivants affichent la mémoire libre disponible pour différents microcontrôleurs.

| **Microcontrôleur** | **Mémoire libre** | **Microcontrôleur** | **Mémoire libre** |
| --- | --- | --- | --- |
| **Boardie** | ![](/reference_manual/data/code_free_boardie.png) | **M5Stack** | ![](/reference_manual/data/code_free_m5stack.png) |
| **Clue** | ![](/reference_manual/data/code_free_clue.png) | **micro:bit** | ![](/reference_manual/data/code_free_microbitv2.png) |
| **ESP32** | ![](/reference_manual/data/code_free_esp32.png) | **Pico-W** | ![](/reference_manual/data/code_free_picow.png) |
