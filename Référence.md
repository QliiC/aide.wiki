# Manuel de référence des blocs

Courtes descriptions de tous les blocs de la palette MicroBlocks.

Dans toutes les sections « Plus de détails et exemples » ci-dessous, tous les blocs d'exemples de code peuvent être glissés/déposés sur la zone de script de l'IDE MicroBlocks pour une copie et une exécution immédiates.

## SORTIE

| Bloc | Description | 
| ----- | ----- | 
| ![set_user_led](images/set_user_led.png) | Allume ou éteint la DEL de l'utilisateur. Sur le micro:bit (et les cartes qui simulent un affichage micro:bit), la DEL de l'utilisateur se trouve au centre de la première ligne de l'affichage. | 
| ![say](images/say.png) | Affiche une bulle avec la ou les valeurs fournies. | 
| ![graph](images/graph.png) | Trace la ou les valeurs données dans le panneau d'affichage du graphique de données. | 
| ![clear_graph](images/clear_graph.png) | Efface les valeurs du graphique. | 

## ENTREE

| Bloc | Description | 
| ----- | ----- | 
| ![button_a](images/button_a.png) | Renvoie l'état du bouton A. `vrai` = appuyé, `faux` = non appuyé. | 
| ![button_b](images/button_b.png) | Renvoie l'état du bouton B. `vrai` = appuyé, `faux` = non appuyé. | 
| ![timer](images/timer.png) | Renvoie les millisecondes écoulées depuis la dernière réinitialisation de la minuterie. | 
| ![reset_timer](images/reset_timer.png) | Réinitialise la minuterie à zéro. (Les blocs millisecondes et microsecondes ne sont pas affectés). | 
| ![millis](images/millis.png) | Renvoie les secondes écoulées depuis la mise sous tension de la carte ou la réinitialisation matérielle. | 
| ![micros](images/micros.png) | Renvoie les millisecondes écoulées depuis la mise sous tension de la carte ou la réinitialisation matérielle. | 
| ![uptime](images/uptime.png) | Renvoie les microsecondes écoulées depuis la mise sous tension de la carte ou la réinitialisation matérielle. | 
| ![board_type](images/board_type.png) | Renvoie le type de cet appareil (par exemple : micro:bit, ESP32 ou Clue). | 
| ![is_connected](images/is_connected.png) | Renvoie si le microcontrôleur est connecté à l'IDE. | 

## BROCHES

| Bloc | Description | 
| ----- | ----- | 
| ![read_digital_pin](images/read_digital_pin.png) | Renvoie la valeur (`vrai` ou `faux`) de la broche numérique spécifiée. | 
| ![read_analog_pin](images/read_analog_pin.png) | Renvoie la valeur (0 - 1023) de la broche analogique spécifiée. | 
| ![set_digital_pin](images/set_digital_pin.png) | Définit la valeur (`vrai` ou `faux`) de la broche numérique spécifiée. | 
| ![set_analog_pin](images/set_analog_pin.png) | Définit la valeur (0 - 1023) de la broche analogique spécifiée. | 

## COMMUNICATEUR

La catégorie Communicateur (Comm) contient des blocs qui communiquent avec des périphériques matériels via un bus I2C, un bus SPI ou le port série UART.

### Avancé

| Bloc | Description | 
| ----- | ----- | 
| ![i2c_read](images/i2c_read.png) | Renvoie la valeur du registre donné (0-255) du périphérique I2C indiqué (0-127). | 
| ![i2c_write](images/i2c_write.png) | Écrit un octet de 8 bits (0-255) sur le périphérique et le registre I2C spécifiés. | 
| ![spi_send](images/spi_send.png) | Envoie un octet au périphérique SPI. | 
| ![spi_read](images/spi_read.png) | Lit un octet à partir du périphérique SPI tout en envoyant un octet zéro, puis renvoie l'octet reçu. | 

## CONTRÔLE

| Bloc | Description | 
| ----- | ----- | 
| ![when_started](images/when_started.png) | Les blocs situés sous ce chapeau s'exécutent au démarrage de la carte ou lorsque l'icône verte DÉMARRER est cliquée. | 
| ![when_button](images/when_button.png) | Les blocs situés sous ce chapeau s'exécutent lorsque les boutons A, B ou A+B sont pressés. | 
| ![forever](images/forever.png) | Les blocs contenus dans ce bloc en C s'exécutent indéfiniment en boucle. | 
| ![repeat](images/repeat.png) | Les blocs contenus dans ce bloc en C s'exécutent le nombre de fois spécifié. | 
| ![wait_ms](images/wait_ms.png) | Attend le nombre de millisecondes spécifié avant de continuer. | 
| ![if](images/if.png) | Les blocs contenus dans ce bloc en C ne s'exécutent que si la condition donnée est vraie. | 

## OPÉRATEURS

| Bloc | Description | 
| ----- | ----- | 
| ![add](images/add.png) | Addition. | 
| ![subtract](images/subtract.png) | Soustraction. | 
| ![multiply](images/multiply.png) | Multiplication. | 
| ![divide](images/divide.png) | Division. | 
| ![mod](images/mod.png) | Renvoie le reste de la division du premier nombre par le second (modulo). | 

## VARIABLES

| Bloc | Description | 
| ----- | ----- | 
| ![set_variable](images/set_variable.png) | Attribue la valeur spécifiée à une variable. | 
| ![change_variable](images/change_variable.png) | Modifie la valeur d'une variable de la quantité spécifiée. | 

## DONNÉES

| Bloc | Description | 
| ----- | ----- | 
| ![at](images/at.png) | Renvoie le N-ième élément d'une liste, chaîne ou tableau d'octets. | 
| ![length](images/length.png) | Renvoie le nombre d'éléments dans une liste, chaîne ou tableau d'octets. | 
| ![join](images/join.png) | Combine (concatène) des chaînes, listes ou tableaux d'octets et renvoie le résultat. | 

## MES BLOCS

| Bloc | Description | 
| ----- | ----- | 
| ![custom_command](images/custom_command.png) | Crée un bloc de commande personnalisé par l'utilisateur (fonction). | 
| ![custom_reporter](images/custom_reporter.png) | Crée un bloc rapporteur de valeur personnalisé par l'utilisateur (fonction). | 

*Les catégories de blocs utilisent des codes couleur pour faciliter leur identification.*