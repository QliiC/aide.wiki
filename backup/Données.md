# Manuel de référence des blocs : Données

Descriptions courtes et détaillées de tous les blocs de la catégorie **Données** (*Data*).

## élément \[1\] de \[liste\]

![element_of](images/element_of.png)

### Description

Renvoie le N-ième élément d'une liste, d'une chaîne de caractères ou d'un tableau d'octets. L'indexation commence à 1.

### Exemple

![element_of_example](images/element_of_example.png)

Extrait le premier élément d'une liste de nombres et l'affiche.

## taille de \[liste\]

![length_of](images/length_of.png)

### Description

Renvoie le nombre total d'éléments contenus dans une liste, une chaîne de caractères ou un tableau d'octets.

### Exemple

![length_of_example](images/length_of_example.png)

Affiche le nombre d'éléments présents dans une liste.

## joindre \[élément1\] \[élément2\]

![join](images/join.png)

### Description

Combine (concatène) deux chaînes de caractères, listes ou tableaux d'octets pour former une seule chaîne, liste ou tableau d'octets.

### Exemple

![join_example](images/join_example.png)

Combine "Bonjour " et "le monde" pour former le texte "Bonjour le monde".

## liste \[élément1\] \[élément2\]

![list](images/list.png)

### Description

Crée et renvoie une nouvelle liste contenant les éléments spécifiés. Vous pouvez ajouter des entrées supplémentaires en cliquant sur les flèches du bloc.

### Exemple

![list_example](images/list_example.png)

Crée une liste contenant les éléments 10, 20 et 30.

## ajouter \[valeur\] à \[liste\]

![add_to_list](images/add_to_list.png)

### Description

Ajoute un nouvel élément à la fin d'une liste existante. La taille de la liste augmente de 1.

### Exemple

![add_to_list_example](images/add_to_list_example.png)

Ajoute la valeur 100 à la fin de la liste `mes_mesures`.

## remplacer l'élément \[1\] de \[liste\] par \[valeur\]

![replace_item](images/replace_item.png)

### Description

Remplace l'élément situé à l'index spécifié dans une liste par une nouvelle valeur. L'option "tout" dans la liste déroulante permet de remplacer tous les éléments d'un coup.

### Exemple

![replace_item_example](images/replace_item_example.png)

Remplace le premier élément de la liste par la valeur 50.

## supprimer l'élément \[1\] de \[liste\]

![delete_item](images/delete_item.png)

### Description

Supprime l'élément situé à l'index spécifié dans une liste. Les éléments suivants sont décalés vers la gauche et la taille de la liste diminue de 1. L'option "tout" permet de vider entièrement la liste.

### Exemple

![delete_item_example](images/delete_item_example.png)

Supprime le premier élément d'une liste.

## position de \[élément\] dans \[liste\]

![find_in_list](images/find_in_list.png)

### Description

Recherche un élément dans une liste ou une sous-chaîne dans un texte, et renvoie son index de position (en commençant à 1). Si l'élément n'est pas trouvé, le bloc renvoie -1.

### Exemple

![find_in_list_example](images/find_in_list_example.png)

Cherche la position du mot "MicroBlocks" dans une chaîne de texte.

## copier de \[1\] à \[5\] de \[liste\]

![copy_from_to](images/copy_from_to.png)

### Description

Renvoie une sous-portion d'une liste, d'une chaîne de caractères ou d'un tableau d'octets, allant de l'index de départ jusqu'à l'index de fin spécifiés.

### Exemple

![copy_from_to_example](images/copy_from_to_example.png)

Extrait du 2ème au 4ème caractère d'une chaîne de texte.

## séparer \[texte\] par \[séparateur\]

![split](images/split.png)

### Description

Découpe une chaîne de caractères en une liste de plusieurs éléments en utilisant le séparateur spécifié.

### Exemple

![split_example](images/split_example.png)

Découpe une chaîne de mots séparés par des virgules pour créer une liste de mots.

# Avancé

La section avancée contient des blocs pour la manipulation bas niveau des types de données, des chaînes Unicode, des tableaux d'octets et de la mémoire.

## joindre la liste \[liste\] avec le séparateur \[ \]

![join_list_with_delimiter](images/join_list_with_delimiter.png)

### Description

Combine tous les éléments d'une liste en une seule chaîne de caractères, en insérant optionnellement le séparateur spécifié entre chaque élément.

### Exemple

![join_list_with_delimiter_example](images/join_list_with_delimiter_example.png)

Transforme une liste d'éléments en un texte mis en forme avec des virgules.

## code Unicode du caractère \[1\] de \[texte\]

![unicode_code_of](images/unicode_code_of.png)

### Description

Renvoie la valeur numérique du code Unicode (ASCII) du N-ième caractère d'une chaîne de texte.

### Exemple

![unicode_code_of_example](images/unicode_code_of_example.png)

Renvoie 65 pour le caractère "A".

## caractère Unicode \[65\]

![unicode_as_letter](images/unicode_as_letter.png)

### Description

Renvoie le caractère correspondant à la valeur du code Unicode (ASCII) spécifiée.

### Exemple

![unicode_as_letter_example](images/unicode_as_letter_example.png)

Renvoie le caractère "A" pour la valeur 65.

## nouvelle liste de taille \[10\]

![new_list](images/new_list.png)

### Description

Crée et renvoie une nouvelle liste d'une taille fixe spécifiée, avec tous ses éléments initialisés à 0.

### Exemple

![new_list_example](images/new_list_example.png)

Crée une liste vide réservée pour 10 éléments.

## nouveau tableau d'octets de taille \[10\]

![new_byte_array](images/new_byte_array.png)

### Description

Crée et renvoie un nouveau tableau d'octets (*ByteArray*) de la taille spécifiée, initialisé avec des zéro.

### Exemple

![new_byte_array_example](images/new_byte_array_example.png)

Initialise une mémoire tampon (*buffer*) de 16 octets.

## tableau d'octets de \[texte\]

![byte_array_from_string](images/byte_array_from_string.png)

### Description

Convertit une chaîne de texte en un tableau d'octets (*ByteArray*) contenant les codes de caractères correspondants.

### Exemple

![byte_array_from_string_example](images/byte_array_from_string_example.png)

Convertit le texte "ABC" en un tableau d'octets [65, 66, 67].

## mémoire disponible

![free_memory](images/free_memory.png)

### Description

Renvoie des informations sur la quantité de mémoire dynamique disponible (mots de 32 bits) sur le microcontrôleur.

### Exemple

![free_memory_example](images/free_memory_example.png)

Affiche l'état de la mémoire RAM restante sur le système.