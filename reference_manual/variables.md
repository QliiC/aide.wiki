---
title: Variables
description: 
published: true
date: 2026-11-29T20:28:54.772Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:54:38.681Z
---
# Variables {.tabset}

| ![](/reference_manual/menus/menu_variables_70p.png) | <br>[![](/reference_manual/variables/addvar.png)](/fr/reference_manual/variables#add-a-variable) [![](/reference_manual/variables/delvar.png)](/fr/reference_manual/variables#delete-a-variable)<br>[![](/reference_manual/variables/set_50p.png)](/fr/reference_manual/variables#set-variable) [![](/reference_manual/variables/change_50p.png)](/fr/reference_manual/variables#change-variable)<br>[![](/reference_manual/variables/initlocal_50p.png)](/fr/reference_manual/variables#initialize-local) |
| --- | --- |

## ajouter une variable {.tabset}

### Description

![](/reference_manual/variables/addvar.png)  
Ce bloc est en réalité un bouton. Il permet de créer une nouvelle variable globale.

Si une variable portant le même nom existe déjà, la nouvelle sera créée avec le même nom suivi du chiffre 2.  
Par exemple : si une variable nommée **test** existe et qu'une autre est créée avec le même nom, la nouvelle s'appellera **test2**.

### Exemple

Les deux images ci-dessous illustrent la création de la variable **test**, suivie de son apparition dans la liste des variables.

![](/reference_manual/variables/createvar.png) ![](/reference_manual/variables/createvar2.png)

## supprimer une variable {.tabset}

### Description

![](/reference_manual/variables/delvar.png)  
Ce bloc est en réalité un bouton. Il n'est normalement pas visible, sauf si au moins une variable a été créée. Une fois une variable créée, ce bouton permet de la supprimer.

### Exemple

Les deux images ci-dessous illustrent le processus de suppression d'une variable.

Lorsque vous cliquez sur le bouton SUPPRIMER UNE VARIABLE, une liste de toutes les variables globales s'affiche. Ici, la variable **total** doit être supprimée. Elle est sélectionnée et cliquée.

![](/reference_manual/variables/deletevar.png)

La deuxième image montre l'état de l'affichage des variables avec les variables restantes.

![](/reference_manual/variables/createvar2.png)

## définir la variable {.tabset}

### Description

![](/reference_manual/variables/set.png)  
Ce bloc est utilisé pour attribuer des valeurs aux variables. Son menu de sélection affiche une liste de toutes les variables globales et locales.

![](/reference_manual/variables/set2.png)

Pour afficher les noms des variables locales dans le menu de sélection, ce bloc doit être physiquement attaché à la séquence de blocs où le bloc INITIALISER LA VARIABLE LOCALE est utilisé.

![](/reference_manual/variables/set3.png)

En plus d'afficher les noms des variables, le menu de sélection propose également une option pour ajouter une variable. Cela permet d'ajouter des variables tout en éditant le code du programme, sans avoir à basculer vers les options de la catégorie Variables.

### Exemple

Le code d'exemple montre la création d'une variable locale **var** et l'attribution de la valeur 123 à la variable globale **test**.

![](/reference_manual/variables/code_setvar.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_setvar.ubp)

## modifier la variable {.tabset}

### Description

![](/reference_manual/variables/change.png)  
Ce bloc modifie la valeur de n'importe quelle variable, globale ou locale, de la quantité spécifiée dans la zone de saisie. La valeur de modification peut être un nombre positif ou négatif.

### Exemple

Le programme modifie les valeurs des deux variables **test** et **var**.

![](/reference_manual/variables/code_changevar.png)

[Lien de téléchargement](https://wiki.microblocks.fun/reference_manual/examples/code_changevar.ubp)

## initialiser la variable locale {.tabset}

### Description

![](/reference_manual/variables/initlocal.png)  
Ce bloc est utilisé pour créer et initialiser une variable locale. Une variable locale ne peut être utilisée que dans le script où elle apparaît et elle est réinitialisée à chaque exécution du script ; sa valeur n'est PAS conservée. Les variables locales portant le même nom dans différents scripts sont entièrement indépendantes les unes des autres.

Le nom par défaut de la variable **var** peut être modifié en cliquant sur le nom et en saisissant un nouveau nom dans la boîte de dialogue qui s'ouvre.

![](/reference_manual/variables/initlocal2.png)

Les blocs **définir la variable** ou **modifier la variable** peuvent être utilisés pour changer la valeur de la variable locale n'importe où dans le script.

### Variables globales vs Variables locales

Une variable **globale** possède :

1. **Une portée globale** : Une variable globale peut être utilisée dans n'importe quel script qui ne possède pas de variable locale du même nom qui la remplace.
2. **Une longue durée de vie** : Une variable globale est créée explicitement et existe jusqu'à ce qu'elle soit explicitement supprimée. Elle conserve sa valeur lorsque les scripts démarrent et s'arrêtent, et même lorsqu'aucun script n'est en cours d'exécution. Cependant, cliquer sur le bouton « stop » réinitialise toutes les variables globales à zéro. Les variables globales sont également initialisées à zéro lors de leur création et lors du chargement d'un projet.

En revanche, une variable **locale** possède :

1. **Une portée locale** : Une variable locale ne peut être utilisée que dans le script où elle apparaît. Si plusieurs scripts utilisent des variables locales portant le même nom, ces variables sont indépendantes les unes des autres.
2. **Une durée de vie limitée** : Une variable locale pour un script est créée lorsque le script démarre et supprimée lorsque le script se termine. Une nouvelle variable locale est créée et réinitialisée à chaque exécution du script ; la valeur de la variable n'est pas conservée. Si une fonction s'appelle récursivement, les arguments et les variables locales de chaque appel de fonction sont indépendants les uns des autres. (C'est ce qui rend la récursivité possible.)
3. **Une priorité sur les globales** : Si une variable locale porte le même nom qu'une variable globale, la variable locale remplace la variable globale dans le script où la variable locale apparaît. Une variable est locale dans tout le script, quel que soit l'endroit où apparaît le bloc « initialiser la variable locale var à » (bien qu'il soit une bonne pratique de programmation que le bloc « initialiser la variable locale var à » précède toute autre référence à cette variable).

> Tout ce qui concerne les variables locales s'applique également aux variables de paramètres d'une fonction. Vous pouvez considérer les paramètres comme des variables locales qui ont été pré-initialisées par le script appelant.
{.is-info}

### Exemple

Voir les exemples ci-dessus.
