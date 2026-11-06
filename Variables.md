# Manuel de référence des blocs : Variables

Descriptions courtes et détaillées de tous les blocs de la catégorie **Variables**.

## mettre [variable] à [0]

![mettre la variable](images/variables/set_variable.png)

### Description

Attribue la valeur spécifiée à une variable. Si la variable n'existe pas encore, elle est créée automatiquement.

### Exemple

![exemple mettre la variable](images/variables/set_variable_example.png)

Définit la variable `score` à 10 au démarrage du script.

---

## ajouter [1] à [variable]

![ajouter à la variable](images/variables/change_variable.png)

### Description

Modifie la valeur d'une variable numérique en lui ajoutant la quantité spécifiée. Pour soustraire, utilisez un nombre négatif.

### Exemple

![exemple ajouter à la variable](images/variables/change_variable_example.png)

Incrémente la variable `compteur` de 1 à chaque fois que le bouton A est pressé.

---

# Avancé

La section avancée contient des blocs supplémentaires pour la gestion des variables locales au sein d'un script ou d'un bloc personnalisé.

## variable locale [nom] = [0]

![variable locale](images/variables/local_variable.png)

### Description

Déclare et initialise une variable locale qui n'est accessible que dans le script ou la fonction où elle a été créée. Elle n'interfère pas avec les variables globales portant le même nom.

### Exemple

![exemple variable locale](images/variables/local_variable_example.png)

Crée une variable locale `index` utilisée uniquement à l'intérieur d'une boucle ou d'une fonction spécifique.