# Manuel de référence des blocs : Communicateur

Descriptions courtes et détaillées de tous les blocs de la catégorie **Communicateur** (*Comm*).

La catégorie **Communicateur** contient des blocs qui communiquent avec des périphériques matériels via un bus I2C (Inter-Integrated Circuit), un bus SPI (Serial Peripheral Interface) ou le port série UART. Ces blocs avancés sont généralement utilisés par des personnes ayant de l'expérience en matériel pour créer des bibliothèques destinées à des périphériques tels que des capteurs ou le kit robotique Hummingbird:bit.

Pour utiliser ces blocs, vous devrez étudier la fiche technique (*datasheet*) du composant matériel concerné. De nombreux périphériques I2C et SPI doivent être configurés ou activés avant utilisation. Il est souvent utile de trouver et d'étudier le code source d'une bibliothèque existante pour l'appareil.

La catégorie Communicateur n'est visible que lorsque l'option **afficher les blocs avancés** a été sélectionnée.

![comm](images/comm.png)

---

## lecture I2C du registre [0] sur l'appareil [0]

![i2cReadRegister](images/i2cReadRegister.png)

### Description

Renvoie la valeur (0-255) du registre I2C spécifié (0-255) à partir de l'adresse de l'appareil I2C donnée (0-127).

### Exemple

L'exemple lit le registre d'identification (WHO_AM_I) du capteur d'accéléromètre/boussole sur une carte micro:bit v1. La valeur renvoyée est 90 (hexadécimal 0x5A), qui est l'identifiant attendu pour ce capteur.

![i2cReadRegister_example](images/i2cReadRegister_example.png)

---

## écriture I2C de la valeur [0] au registre [0] sur l'appareil [0]

![i2cWriteRegister](images/i2cWriteRegister.png)

### Description

Écrit une valeur d'un octet (0-255) dans le registre I2C spécifié (0-255) de l'appareil I2C à l'adresse donnée (0-127).

### Exemple

L'exemple écrit la valeur 8 dans le registre de contrôle 1 (0x20) de l'accéléromètre micro:bit v1 pour le sortir du mode veille (*standby*) et l'activer.

![i2cWriteRegister_example](images/i2cWriteRegister_example.png)

---

## recevoir [1] octets en I2C de l'appareil [0]

![i2cGet](images/i2cGet.png)

### Description

Lit le nombre d'octets spécifié à partir de l'appareil I2C à l'adresse donnée et les renvoie sous la forme d'un tableau d'octets (*ByteArray*).

### Exemple

L'exemple lit deux octets de données à partir de l'appareil I2C à l'adresse 25.

![i2cGet_example](images/i2cGet_example.png)

---

## envoyer les octets [données] en I2C à l'appareil [0]

![i2cSend](images/i2cSend.png)

### Description

Envoie la séquence d'octets contenue dans un tableau d'octets (*ByteArray*) à l'appareil I2C à l'adresse spécifiée.

### Exemple

L'exemple crée un tableau d'octets avec les valeurs 32 et 8, puis l'envoie à l'appareil I2C à l'adresse 25 pour configurer le composant.

![i2cSend_example](images/i2cSend_example.png)

---

## envoyer l'octet SPI [0]

![spiSend](images/spiSend.png)

### Description

Envoie un octet (0-255) sur le bus SPI.

### Exemple

Envoie la valeur 170 (hexadécimal 0xAA) au périphérique SPI.

![spiSend_example](images/spiSend_example.png)

---

## lire l'octet SPI tout en envoyant [0]

![spiRecv](images/spiRecv.png)

### Description

Envoie un octet sur le bus SPI et renvoie simultanément l'octet reçu du périphérique SPI pendant ce transfert.

### Exemple

Envoie un octet nul (0) pour cadencer le bus SPI et lire un octet en retour à partir du périphérique.

![spiRecv_example](images/spiRecv_example.png)

---

## ouvrir le port série au débit [115200]

![uartOpen](images/uartOpen.png)

### Description

Ouvre la connexion série matérielle (UART) au débit en bauds spécifié (par exemple : 9600, 115200).

### Exemple

Initialise le port série avec un débit de 115200 bauds.

![uartOpen_example](images/uartOpen_example.png)

---

## fermer le port série

![uartClose](images/uartClose.png)

### Description

Ferme le port série matériel précédemment ouvert.

### Exemple

Ferme le port série matériel.

![uartClose_example](images/uartClose_example.png)

---

## recevoir des octets du port série

![uartRead](images/uartRead.png)

### Description

Lit tous les octets actuellement disponibles sur le port série et les renvoie sous la forme d'un tableau d'octets (*ByteArray*). Si aucun octet n'est disponible, renvoie un tableau d'octets vide.

### Exemple

Lit les données arrivant sur le port série et, si des données sont reçues, les affiche ou les traite.

![uartRead_example](images/uartRead_example.png)

---

## envoyer les octets [données] sur le port série

![uartWrite](images/uartWrite.png)

### Description

Envoie les octets contenus dans le tableau d'octets ou la chaîne de caractères spécifiée sur le port série matériel.

### Exemple

Envoie le texte "Bonjour" suivi d'un retour à la ligne sur le port série.

![uartWrite_example](images/uartWrite_example.png)

---

## envoyer des octets du port série à partir de l'index [1]

![uartWriteIndex](images/uartWriteIndex.png)

### Description

Envoie une portion du tableau d'octets sur le port série matériel en commençant à l'index spécifié.

### Exemple

Envoie les octets d'un tableau de données à partir du deuxième octet (index 2).

![uartWriteIndex_example](images/uartWriteIndex_example.png)

---

## envoyer un octet [0] sur softSerial broche TX [0]

![softSerialSend](images/softSerialSend.png)

### Description

Envoie un unique octet de données de manière logicielle (*Software Serial*) sur la broche de transmission (TX) spécifiée.

### Exemple

Envoie l'octet 65 (caractère 'A') de manière logicielle sur la broche 1.

![softSerialSend_example](images/softSerialSend_example.png)

---

## recevoir des octets Duelink

![duelinkRead](images/duelinkRead.png)

### Description

Reçoit et renvoie les octets sous forme de tableau d'octets en provenance d'un périphérique Duelink connecté.

### Exemple

Lit le flux de données entrant depuis le module Duelink.

![duelinkRead_example](images/duelinkRead_example.png)

---

## envoyer des octets Duelink à partir de l'index [1]

![duelinkWrite](images/duelinkWrite.png)

### Description

Envoie les octets spécifiés à un périphérique Duelink à partir de l'index de départ indiqué.

### Exemple

Transmet un tableau d'octets de commande vers le périphérique Duelink.

![duelinkWrite_example](images/duelinkWrite_example.png)