# Manuel de référence des blocs : Opérateurs

Descriptions courtes et détaillées de tous les blocs de la catégorie **Opérateurs** (*Operators*).

## \[ \] + \[ \]

![plus](images/plus.png)

### Description

Additionne deux nombres et renvoie la somme.

### Exemple

![plus_example](images/plus_example.png)

Additionne 5 et 3, puis affiche le résultat (8).

---

## \[ \] - \[ \]

![minus](images/minus.png)

### Description

Soustrait le second nombre du premier et renvoie la différence.

### Exemple

![minus_example](images/minus_example.png)

Soustrait 3 de 10, puis affiche le résultat (7).

---

## \[ \] * \[ \]

![multiply](images/multiply.png)

### Description

Multiplie deux nombres et renvoie le produit.

### Exemple

![multiply_example](images/multiply_example.png)

Multiplie 4 par 6, puis affiche le résultat (24).

---

## \[ \] / \[ \]

![divide](images/divide.png)

### Description

Divise le premier nombre par le second et renvoie le quotient.

### Exemple

![divide_example](images/divide_example.png)

Divise 20 par 4, puis affiche le résultat (5).

---

## reste de \[ \] / \[ \]

![modulo](images/modulo.png)

### Description

Renvoie le reste de la division entière du premier nombre par le second (opération modulo).

### Exemple

![modulo_example](images/modulo_example.png)

Calcule le reste de la division de 10 par 3 et affiche le résultat (1).

---

## valeur absolue de \[ \]

![abs](images/abs.png)

### Description

Renvoie la valeur absolue d'un nombre (la valeur sans son signe négatif).

### Exemple

![abs_example](images/abs_example.png)

Renvoie 15 pour une entrée de -15.

---

## minimum de \[ \] et \[ \]

![min](images/min.png)

### Description

Compare deux nombres et renvoie la valeur la plus petite.

### Exemple

![min_example](images/min_example.png)

Compare 8 et 12, puis renvoie 8.

---

## maximum de \[ \] et \[ \]

![max](images/max.png)

### Description

Compare deux nombres et renvoie la valeur la plus grande.

### Exemple

![max_example](images/max_example.png)

Compare 8 et 12, puis renvoie 12.

---

## nombre aléatoire entre \[1\] et \[10\]

![random](images/random.png)

### Description

Renvoie un nombre entier choisi au hasard entre les deux bornes incluses.

### Exemple

![random_example](images/random_example.png)

Génère un nombre aléatoire entre 1 et 6 (comme un lancer de dé) et l'affiche.

---

## somme \[ \] \[ \]

![sum](images/sum.png)

### Description

Renvoie la somme de toutes les valeurs fournies en arguments. Vous pouvez ajouter des entrées supplémentaires en cliquant sur les flèches du bloc.

### Exemple

![sum_example](images/sum_example.png)

Additionne 1, 2, 3 et 4 pour afficher 10.

---

## \[ \] < \[ \]

![less_than](images/less_than.png)

### Description

Renvoie `vrai` si la première valeur est strictement inférieure à la seconde, sinon renvoie `faux`.

### Exemple

![less_than_example](images/less_than_example.png)

Vérifie si 3 < 5 et renvoie `vrai`.

---

## \[ \] <= \[ \]

![less_equal](images/less_equal.png)

### Description

Renvoie `vrai` si la première valeur est inférieure ou égale à la seconde, sinon renvoie `faux`.

### Exemple

![less_equal_example](images/less_equal_example.png)

Vérifie si 5 <= 5 et renvoie `vrai`.

---

## \[ \] = \[ \]

![equals](images/equals.png)

### Description

Renvoie `vrai` si les deux valeurs sont égales, sinon renvoie `faux`.

### Exemple

![equals_example](images/equals_example.png)

Vérifie si 10 = 10 et renvoie `vrai`.

---

## \[ \] != \[ \]

![not_equals](images/not_equals.png)

### Description

Renvoie `vrai` si les deux valeurs sont différentes, sinon renvoie `faux`.

### Exemple

![not_equals_example](images/not_equals_example.png)

Vérifie si 4 != 5 et renvoie `vrai`.

---

## \[ \] >= \[ \]

![greater_equal](images/greater_equal.png)

### Description

Renvoie `vrai` si la première valeur est supérieure ou égale à la seconde, sinon renvoie `faux`.

### Exemple

![greater_equal_example](images/greater_equal_example.png)

Vérifie si 7 >= 3 et renvoie `vrai`.

---

## \[ \] > \[ \]

![greater_than](images/greater_than.png)

### Description

Renvoie `vrai` si la première valeur est strictement supérieure à la seconde, sinon renvoie `faux`.

### Exemple

![greater_than_example](images/greater_than_example.png)

Vérifie si 8 > 2 et renvoie `vrai`.

---

## constante booléenne \[vrai\]

![boolean](images/boolean.png)

### Description

Renvoie directement la valeur logique sélectionnée (`vrai` ou `faux`).

### Exemple

![boolean_example](images/boolean_example.png)

Définit une condition directement à `vrai`.

---

## non <condition>

![not](images/not.png)

### Description

Renvoie l'inverse logique de la condition fournie (`vrai` devient `faux`, et `faux` devient `vrai`).

### Exemple

![not_example](images/not_example.png)

Inverse le résultat d'une condition logique.

---

## <condition> et <condition>

![and](images/and.png)

### Description

Renvoie `vrai` uniquement si les deux conditions sont vraies en même temps.

### Exemple

![and_example](images/and_example.png)

Vérifie si le bouton A EST pressé ET si la minuterie est supérieure à 1000 ms.

---

## <condition> ou <condition>

![or](images/or.png)

### Description

Renvoie `vrai` si au moins l'une des deux conditions est vraie.

### Exemple

![or_example](images/or_example.png)

Vérifie si le bouton A OU le bouton B est pressé.

---

## convertir \[valeur\] en texte

![to_text](images/to_text.png)

### Description

Convertit une valeur numérique ou booléenne en chaîne de caractères de texte.

### Exemple

![to_text_example](images/to_text_example.png)

Convertit le nombre 123 en texte "123".

---

## \[valeur\] est de type \[nombre\]

![is_type](images/is_type.png)

### Description

Renvoie `vrai` si la valeur testée correspond au type de données sélectionné (nombre, texte, liste, booleen, etc.).

### Exemple

![is_type_example](images/is_type_example.png)

Vérifie si une variable contient un nombre.

---

## convertir \[valeur\] au type \[nombre\]

![convert_type](images/convert_type.png)

### Description

Tente de convertir la valeur donnée vers le type de données choisi dans le menu déroulant.

### Exemple

![convert_type_example](images/convert_type_example.png)

Convertit le texte "456" en valeur numérique 456.

---

# Avancé

## si <condition> alors \[valeur1\] sinon \[valeur2\]

![inline_if](images/inline_if.png)

### Description

Opérateur ternaire : évalue la condition et renvoie la première valeur si elle est vraie, ou la seconde valeur si elle est fausse.

### Exemple

![inline_if_example](images/inline_if_example.png)

Renvoie "Oui" si la condition est vraie, sinon "Non".

---

## échelonner \[valeur\] de \[min1\]..\[max1\] vers \[min2\]..\[max2\]

![scale](images/scale.png)

### Description

Mappe (rééchelonne) une valeur située dans une plage initiale `[min1..max1]` vers une plage cible `[min2..max2]`.

### Exemple

![scale_example](images/scale_example.png)

Convertit une lecture analogique (0 à 1023) en un pourcentage (0 à 100).

---

## racine carrée de \[ \]

![sqrt](images/sqrt.png)

### Description

Renvoie la racine carrée du nombre donné.

### Exemple

![sqrt_example](images/sqrt_example.png)

Calcule la racine carrée de 16 (renvoie 4).

---

## atan2 x \[ \] y \[ \]

![atan2](images/atan2.png)

### Description

Calcule l'arc tangente à deux variables (angle formé par les coordonnées x et y) et renvoie le résultat en degrés multipliés par 100.

### Exemple

![atan2_example](images/atan2_example.png)

Calcule l'angle orienté pour les coordonnées x=10 et y=10.

---

## valeur hexadécimale \[ \]

![hex_value](images/hex_value.png)

### Description

Convertit une chaîne de caractères représentant un nombre en hexadécimal (par ex. "FF") en sa valeur numérique entière (255).

### Exemple

![hex_value_example](images/hex_value_example.png)

Convertit "1A" en 26.

---

## valeur binaire \[ \]

![bin_value](images/bin_value.png)

### Description

Convertit une chaîne de caractères binaire (par ex. "1010") en sa valeur numérique entière (10).

### Exemple

![bin_value_example](images/bin_value_example.png)

Convertit "1111" en 15.

---

## \[ \] ET bit à bit \[ \]

![bit_and](images/bit_and.png)

### Description

Effectue une opération logique ET bit à bit entre deux nombres entiers.

### Exemple

![bit_and_example](images/bit_and_example.png)

Applique un masque binaire pour isoler certains bits.

---

## \[ \] OU bit à bit \[ \]

![bit_or](images/bit_or.png)

### Description

Effectue une opération logique OU bit à bit entre deux nombres entiers.

### Exemple

![bit_or_example](images/bit_or_example.png)

Combine les bits de deux valeurs entières.

---

## \[ \] XOR bit à bit \[ \]

![bit_xor](images/bit_xor.png)

### Description

Effectue une opération logique OU exclusif (XOR) bit à bit entre deux nombres entiers.

### Exemple

![bit_xor_example](images/bit_xor_example.png)

Calcule le XOR bit à bit entre deux entiers.

---

## NON bit à bit \[ \]

![bit_not](images/bit_not.png)

### Description

Effectue une inversion logique (NON) de chaque bit du nombre entier donné.

### Exemple

![bit_not_example](images/bit_not_example.png)

Inverse l'ensemble des bits d'une valeur.

---

## décalage à gauche \[ \] de \[ \] bits

![shift_left](images/shift_left.png)

### Description

Décale les bits du premier nombre vers la gauche du nombre de positions spécifié.

### Exemple

![shift_left_example](images/shift_left_example.png)

Décale les bits de 1 vers la gauche de 3 positions (multiplie par 8).

---

## décalage à droite \[ \] de \[ \] bits

![shift_right](images/shift_right.png)

### Description

Décale les bits du premier nombre vers la droite (décalage arithmétique) du nombre de positions spécifié.

### Exemple

![shift_right_example](images/shift_right_example.png)

Décale les bits de 16 vers la droite de 2 positions (divise par 4).