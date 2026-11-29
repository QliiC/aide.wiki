# Manuel de référence des blocs : Mes Blocs

Descriptions courtes et détaillées de tous les blocs de la catégorie **Mes Blocs** (*My Blocks*).

La catégorie **Mes Blocs** permet aux utilisateurs de créer leurs propres blocs personnalisés (fonctions et procédures) afin d'organiser le code, d'éviter la répétition et de créer de nouvelles fonctionnalités réutilisables.

---

## ajouter un bloc de commande

### Description

Ce bloc agit comme un bouton. Il lance le processus de création d'un bloc de commande personnalisé (*Command block* / procédure). Un bloc de commande exécute une série d'instructions sans renvoyer de valeur directe.

### Opérations courantes

#### Mode édition

Lorsque l'on clique sur la partie violette du bloc chapeau `définir` ou sur la partie bleu clair d'un bloc personnalisé, le bloc passe en **mode édition**. Ce mode est identifiable par le changement d'apparence des paramètres de l'en-tête ainsi que par l'apparition de triangles blancs.

![Bloc personnalisé - Vue normale](images/custom_block_normal.png)  
![Bloc personnalisé - Vue édition](images/custom_block_edit.png)

#### Ajouter des paramètres et des étiquettes

L'ajout d'éléments s'effectue en cliquant sur les triangles blancs orientés vers la droite sur l'en-tête bleu :
* En cliquant sur le triangle noir situé après le nom du bloc, un paramètre nommé `foo` est ajouté avec une valeur par défaut (par exemple `10`).
* En cliquant à nouveau sur le triangle noir après le paramètre, une petite fenêtre s'ouvre avec deux options : **champ de saisie** (*input*) et **étiquette** (*label*).
* Sélectionner **champ de saisie** adds a parameter.
* Sélectionner **étiquette** ajoute un champ de texte explicatif.

#### Supprimer des paramètres et des étiquettes

Les triangles blancs orientés vers la gauche permettent de supprimer les éléments à partir de la droite. Pour supprimer une étiquette située au milieu, double-cliquez dessus puis appuyez sur la touche Suppr. Pour supprimer un paramètre au milieu, faites un clic droit dessus et sélectionnez *Supprimer le bloc*.

#### Renommer un paramètre

Pour renommer un paramètre, cliquez sur la zone ovale marron du paramètre et saisissez le nouveau nom dans la fenêtre d'édition.

#### Afficher et masquer la définition d'un bloc

Une fois créé, le bloc apparaît dans la palette **Mes Blocs**. Pour afficher le script de définition d'un bloc dans la zone de travail, faites un clic droit sur le bloc dans la palette et sélectionnez **Afficher la définition du bloc**.

Pour masquer la définition, faites glisser le script de définition vers la zone de la palette des blocs. Cela ne supprime pas le bloc, mais masque seulement sa définition de l'espace de travail. Pour supprimer définitivement le bloc, sélectionnez **Supprimer la définition du bloc** via le menu contextuel.

### Processus de création d'un bloc personnalisé

Le processus de création comprend plusieurs étapes :

1. **Nommer le bloc** : Choisissez un nom clair décrivant l'action exécutée.
2. **Ajouter des paramètres et des étiquettes** : Configurez les entrées nécessaires à votre fonction.
3. **Changer le type des paramètres** : Définissez le type de données attendu (Nombre, Texte, Booléen, Liste, etc.).
4. **Attribuer des valeurs par défaut** : Saisissez les valeurs initiales des paramètres en mode édition.

![Exemple de définition de bloc complet](images/custom_block_full_definition.png)

---

## ajouter un bloc rapporteur

### Description

Ce bloc agit comme un bouton. Il lance le processus de création d'un bloc rapporteur personnalisé (*Reporter block* / fonction). Un bloc rapporteur effectue des calculs ou traite des données et renvoie une valeur au bloc appelant à l'aide du bloc **retourner**.

### Utilisation du bloc Retourner

Tout bloc placé après un bloc **retourner** ne sera pas exécuté. Un script peut contenir plusieurs blocs **retourner** pour gérer différentes conditions et renvoyer les valeurs correspondantes.

![Exemple de bloc rapporteur avec retourner](images/reporter_block_example.png)

---

## Édition et gestion des blocs personnalisés

### Description

Une fois créés, les blocs personnalisés apparaissent dans la palette **Mes Blocs**. Vous pouvez effectuer un clic droit sur n'importe quel bloc personnalisé pour :

* **Afficher la définition du bloc** : Ouvre le script de définition dans la zone de travail.
* **Éditer** : Modifie la structure et l'en-tête du bloc.
* **Dupliquer** : Crée une copie du bloc.
* **Supprimer la définition du bloc** : Supprime définitivement le bloc et sa définition du projet.

![Menu contextuel des blocs personnalisés](images/custom_block_context_menu.png)