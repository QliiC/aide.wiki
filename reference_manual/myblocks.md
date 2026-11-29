---
title: Mes blocs
description: 
published: true
date: 2026-11-29T20:26:20.781Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:55:48.127Z
---
# Mes blocs {.tabset}

| ![](/reference_manual/menus/menu_myblocks_70p.png) | [![](/reference_manual/myblocks/addcommand.png)](/fr/reference_manual/myblocks#add-a-command-block) [![](/reference_manual/myblocks/addrep.png)](/fr/reference_manual/myblocks#add-a-reporter-block) |
| --- | --- |

## ajouter un bloc d'instruction {.tabset}

### Description

![](/reference_manual/myblocks/addcommand.png)  
Ce bloc est en réalité un bouton. Il lance le processus de création d'un bloc personnalisé (fonction).

Ni ce bouton ni le suivant dans cette catégorie ne disposent d'un onglet Exemple ou de téléchargements correspondants. À la place, les onglets fournissent des descriptions détaillées de la manière d'utiliser ces processus pour créer d'autres blocs.

La création d'un bloc personnalisé est un processus détaillé comportant de nombreuses étapes et options :

- Attribuer un nom au bloc personnalisé
- Ajouter des paramètres et leurs étiquettes
- Modifier les types des paramètres
- Attribuer des valeurs par défaut aux paramètres
- Valeurs de couleur

### Opérations courantes

Avant d'examiner le processus de création d'un nouveau bloc personnalisé, passons en revue certaines des opérations courantes disponibles lorsque vous travaillez avec l'en-tête d'un bloc personnalisé :

**MODE ÉDITION**

Lorsque vous cliquez sur la partie violette du bloc chapeau « define » ou sur la partie bleu clair du bloc personnalisé, vous passez en mode édition. Ce mode est identifiable par le changement d'apparence des paramètres de l'en-tête, ainsi que par l'apparition de triangles blancs.

**Bloc personnalisé - Vue normale :**  
 ![](/reference_manual/myblocks/standardview.png)

**Bloc personnalisé - Vue d'édition :**  
 ![](/reference_manual/myblocks/editview.png)

Cliquer successivement sur la zone du bloc chapeau « define » permet d'entrer et de sortir du mode édition en toute sécurité.

Parfois, cliquer sur les triangles blancs, sur un paramètre ou sur la zone bleu clair du bloc fait apparaître un bloc de paramètre flottant ou une image flottante du bloc personnalisé. Cela se produit généralement lorsque la souris bouge légèrement pendant le clic. Les blocs ainsi obtenus peuvent être supprimés sans risque en les faisant glisser vers la zone du menu des blocs. Vous pouvez également faire un clic droit sur ces images de blocs supplémentaires, puis les supprimer en sélectionnant « delete block ».

![](/reference_manual/myblocks/deletedups.png)

**AJOUTER DES PARAMÈTRES ET DES ÉTIQUETTES**

Cela s'effectue en cliquant sur les triangles blancs latéraux situés sur le bloc d'en-tête bleu. Lorsque vous cliquez sur le triangle noir droit après le nom du bloc, un paramètre nommé « foo » est ajouté. Il aura la valeur par défaut 10.

Lorsque vous cliquez à nouveau sur le triangle noir après le paramètre, une petite fenêtre avec deux options s'ouvre : **label** (étiquette) et **input** (entrée).

![](/reference_manual/myblocks/headertypes.png)

Sélectionner « input » ajoutera un autre paramètre. Sélectionner « label » ajoutera un champ d'étiquette.

Lorsqu'un paramètre est ajouté, MicroBlocks lui attribue un nom par défaut (foo, bar, etc.) et un type par défaut (nombre/chaîne de caractères). Chaque paramètre supplémentaire recevra un nom différent.

Lorsqu'une étiquette est ajoutée, MicroBlocks lui attribue un nom par défaut (label).

**SUPPRIMER DES PARAMÈTRES ET DES ÉTIQUETTES**

Tout comme les triangles blancs de droite servent à ajouter des paramètres et des étiquettes, ceux de gauche servent à les supprimer. Cliquer sur l'un d'eux supprimera l'élément le plus à droite (qu'il s'agisse d'un paramètre ou d'une étiquette).

Si une étiquette au milieu de l'en-tête du bloc doit être supprimée, double-cliquez simplement dessus pour la sélectionner, puis appuyez sur la touche Suppr.

Pour supprimer un paramètre au milieu d'un en-tête, faites un clic droit dessus et sélectionnez « delete block » dans le menu.

**RENOMMER DES PARAMÈTRES ET DES ÉTIQUETTES**

Pour renommer l'étiquette du nom d'un bloc personnalisé ou n'importe quelle étiquette de l'en-tête, double-cliquez simplement dessus pour la sélectionner, puis saisissez un nouveau nom. Comme le nom du bloc et les étiquettes sont de simples champs de texte, il est possible de créer des noms comportant plusieurs mots séparés par des **espaces** ou des caractères de **soulignement** (`_`).

Si des **espaces sont utilisés** lors de la création du nom de l'étiquette, le nom résultant sera traité comme des étiquettes distinctes successives. Même s'ils sont affichés les uns à la suite des autres et perçus comme un nom continu, il s'agit en réalité d'étiquettes de texte individuelles. Cela n'a d'importance que si vous prévoyez de les modifier ultérieurement : vous remarquerez que chacune doit être modifiée ou supprimée séparément.

Si des **caractères de soulignement sont utilisés** lors de la création du nom de l'étiquette, le nom résultant sera traité comme une seule étiquette.

![](/reference_manual/myblocks/renamelabel.png)

Par conséquent, selon vos intentions, vous trouverez l'une ou l'autre méthode plus adaptée à vos besoins.

Pour renommer un paramètre, cliquez sur la zone ovale marron du paramètre et saisissez un nouveau nom dans la fenêtre d'édition.

![](/reference_manual/myblocks/renameparameter.png)

**AFFICHER LE CONTENU D'UN BLOC PERSONNALISÉ**

Une fois que vous avez créé un bloc personnalisé et fermé son en-tête et sa définition, il est automatiquement placé dans la zone de la Palette de blocs de la catégorie Mes blocs. Comme le bloc nouvellement créé réside dans la zone Mes blocs, il apparaît sous la forme d'un bloc de contrôle ou d'un bloc rapporteur correspondant à sa définition. Pour voir réellement les blocs qui composent la définition du bloc personnalisé, vous devez faire un clic droit sur le bloc dans la zone Mes blocs et sélectionner **show block definition** dans le menu.

![](/reference_manual/myblocks/showblockdefmenu.png)

La sélection de cette option fera apparaître la définition du bloc personnalisé dans la Zone de scripts.

![](/reference_manual/myblocks/showblockdef.png)

Lorsque vous ne souhaitez plus afficher la définition de votre bloc personnalisé, vous pouvez simplement déplacer le script vers la zone de la Palette de blocs. Pour les définitions de Mes blocs, déplacer le script de définition vers cette zone NE LE SUPPRIMERA PAS, mais le masquera simplement.

<video height="200" controls>
  <source type="video/mp4" src="/reference_manual/myblocks/myblocks_hide.mp4">
</video>

Pour supprimer réellement la définition du bloc personnalisé, vous devez sélectionner l'option de menu **delete block definition**.

### Processus de création d'un bloc personnalisé

#### Attribuer un nom au bloc personnalisé

Lorsque vous cliquez sur le bouton AJOUTER UN BLOC PERSONNALISÉ, une boîte de dialogue s'ouvre pour vous permettre de saisir le nom du bloc personnalisé.

![](/reference_manual/myblocks/nameblock.png)

Après avoir cliqué sur le bouton OK, un en-tête de définition de bloc personnalisé est placé dans la zone de programmation.

![](/reference_manual/myblocks/newblock.png)

Tous les blocs de code qui composeront ce bloc personnalisé peuvent maintenant être placés sous le bloc d'en-tête, et ils feront partie de la nouvelle fonction programmée. Notez également qu'un nouveau bloc représentant la fonction personnalisée a été placé dans la fenêtre de la catégorie Mes blocs avec le nom par défaut `myBlock`. Ce nom par défaut peut être modifié. Reportez-vous aux Opérations courantes.

#### Ajouter des paramètres et leurs étiquettes

Bien que ce ne soit pas toujours nécessaire, certaines fonctions auront besoin de paramètres pour accomplir leur rôle. Ceux-ci serviront d'entrées à la fonction et pourront être utilisés par les blocs qui composent le code du bloc personnalisé.

Pour ajouter des paramètres, des étiquettes de texte pour les paramètres, et savoir comment les modifier, reportez-vous aux Opérations courantes.

#### Modifier les types des paramètres

Lorsqu'un paramètre est ajouté, MicroBlocks lui attribue un nom par défaut (foo, bar, etc.) et un type par défaut (nombre/chaîne de caractères).

![](/reference_manual/myblocks/parametertypes.png)

Il existe cinq types de paramètres possibles : **number/string** (nombre/chaîne), **number** (nombre), **string** (chaîne), **boolean** (booléen) et **color** (couleur). Ils sont accessibles dans le menu qui s'ouvre lorsque vous cliquez sur le petit triangle noir pointant vers le bas sur le bloc de paramètre ovale marron.

Voici un exemple de définition de bloc personnalisé utilisant tous les types de paramètres avec des étiquettes par défaut modifiées :

![](/reference_manual/myblocks/alltypesdefedit.png)

Voici la vue du bloc personnalisé avec l'affichage résultant qu'il produit :

![](/reference_manual/myblocks/myblockwithresults.png)

**REMARQUE** : le nom de la fonction ressemble à **myBlock String**. En réalité, le nom de la fonction est `myBlock`. `String` est le nom du premier paramètre. Cependant, comme MicroBlocks ne permet pas normalement de saisir une étiquette suivie d'une autre étiquette, il a fallu créer d'abord le paramètre `myName`, puis double-cliquer sur le nom de la fonction `myBlock` et ajouter « String » (espace suivi de String) à la fin.

Cette technique semble étrange, mais elle est tout à fait acceptable puisque les noms de fonctions ne sont jamais utilisés seuls comme dans un langage de programmation textuel. Les blocs personnalisés, tout comme tous les autres, sont glissés et déposés dans la zone de programmation, quel que soit leur nom. Néanmoins, vous ne devez pas créer plusieurs blocs personnalisés dont la première étiquette de nom est identique. En fait, vous ne pourrez PAS le faire, car MicroBlocks attribuera un nom numéroté pour le rendre unique.

Voici à quoi cela ressemblera si vous tentez de créer un autre bloc personnalisé **myBlock** :

![](/reference_manual/myblocks/dupcustblocks.png)

#### Attribuer des valeurs par défaut aux paramètres

Comme vous pouvez le voir dans les images de définition de bloc personnalisé ci-dessus, la vue finale du bloc affiche des valeurs pour chaque paramètre : « some text », 10, le booléen True et 255 pour la couleur bleue. C'est ce qu'on appelle des valeurs par défaut. Elles peuvent être attribuées aux paramètres simplement en les saisissant lors de la création de la définition du bloc personnalisé. Vous devez être en mode édition pour pouvoir le faire. Voir les Opérations courantes.

#### Valeurs de couleur

Les réglages de valeur par défaut pour les types chaîne, nombre et booléen sont assez explicites. Cependant, le type couleur nécessite quelques explications.

Pour les paramètres de type couleur, la valeur par défaut de la couleur verte est affichée sous la forme `2342430`. Analysons cette valeur et voyons ce qu'elle représente.

![](/reference_manual/myblocks/blockwithcolor.png)

Si vous cliquez sur le cercle de couleur verte d'un bloc personnalisé, un panneau de couleurs s'affiche avec les valeurs décimales pour R=35, G=190, B=30 qui composent cette couleur verte particulière.

![](/reference_manual/myblocks/colorpanel.png)

Si chacune de ces valeurs décimales est convertie en son équivalent hexadécimal, on obtient :

| **Couleur** | **Déc** | **Hex** | Valeur de couleur |
| --- | --- | --- | --- |
| **Rouge**<br>**Vert**<br>**Bleu** | 35<br>190<br>30 | 23<br>BE<br>1E | ![](/reference_manual/myblocks/hexcolor_green.png) |

Lorsque ces trois nombres hexadécimaux sont placés à la suite dans l'ordre RVB, on obtient un nombre hexadécimal `0x23BE1E` (ou `0xFF00FF` pour du magenta). Et le nombre hexadécimal `0x23BE1E` converti en décimal donne `2342430`.

## ajouter un bloc rapporteur {.tabset}

### Description

![](/reference_manual/myblocks/addrep.png)  
Ce bloc est un bouton. Il lance le processus de création d'un bloc personnalisé (fonction) capable de renvoyer un résultat (voir le bloc RETURN dans la catégorie CONTRÔLE).

La principale différence entre cette opération et la précédente réside dans le fait que la définition de bloc personnalisé créée ici aura la capacité de **renvoyer** une valeur à l'aide du bloc **RETURN**.

Cette capacité unique permettra d'utiliser le bloc personnalisé dans n'importe quel bloc où un paramètre d'entrée est attendu, et il transmettra la valeur qu'il renvoie à cette opération.

Tous les autres aspects de la création et de l'édition d'un bloc personnalisé de type rapporteur sont identiques à ceux décrits ci-dessus.

> **Concernant l'utilisation du bloc RETURN :**  
> Tous les blocs placés après lui ne seront pas exécutés.  
> Dans un script, il peut y avoir plusieurs blocs RETURN, gérant différentes conditions et renvoyant les valeurs respectives.
{.is-info}

### Renvoyer une valeur

![](/reference_manual/myblocks/myblock_reporter.png) ![](/reference_manual/myblocks/myblock_reporter_result.png)

En vous référant au script ci-dessus, qui est une définition de bloc personnalisé de type RAPPORTEUR, vous verrez qu'il renvoie la valeur de la **variable locale de type chaîne foo** sous la forme « my FOO is very strong! » lorsqu'il est exécuté. Avec des modifications mineures du type de variable, il pourrait également renvoyer une valeur de type **nombre, booléen ou couleur**.

Bien que la valeur renvoyée dans l'exemple ci-dessus provienne d'une variable locale, vous pouvez également utiliser un paramètre pour la définition du bloc, effectuer une opération dessus et renvoyer une valeur résultante. Cette option est illustrée ci-dessous :

![](/reference_manual/myblocks/myblock_reporter2.png) ![](/reference_manual/myblocks/myblock_reporter_true.png) ![](/reference_manual/myblocks/myblock_reporter_false.png)

L'exemple ci-dessus reprend la même définition de bloc, mais avec un paramètre booléen. Le bloc renvoie un résultat en fonction de la valeur du booléen : vrai (true) ou faux (false).

Cette version ovale de Mes blocs peut être utilisée dans n'importe quel bloc où un paramètre d'entrée est attendu.

Comme mentionné ci-dessus dans la section d'information, le bloc **say** à la fin de la définition du script ne sera jamais exécuté, car dès qu'un `return` est rencontré, le script se termine.
