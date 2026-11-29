---
title: Contrôle
description: 
published: true
date: 2026-11-29T19:48:28.306Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:52:33.697Z
---
# Contrôle {.tabset}

| ![](/reference_manual/menus/menu_control_70p.png) | <br>[![](/reference_manual/control/whenstarted_50p.png)](/fr/reference_manual/control#when-started) [![](/reference_manual/control/whenbutton_50p.png)](/fr/reference_manual/control#when-button-pressed) [![](/reference_manual/control/forever_50p.png)](/fr/reference_manual/control#forever) [![](/reference_manual/control/repeat_50p.png)](/fr/reference_manual/control#repeat) [![](/reference_manual/control/waitmillis_50p.png)](/fr/reference_manual/control#wait-millisecs)<br>[![](/reference_manual/control/if_50p.png)](/fr/reference_manual/control#if) [![](/reference_manual/control/when_50p.png)](/fr/reference_manual/control#when) [![](/reference_manual/control/waituntil_50p.png)](/fr/reference_manual/control#wait-until) [![](/reference_manual/control/return_50p.png)](/fr/reference_manual/control#return) [![](/reference_manual/control/whenreceived_50p.png)](/fr/reference_manual/control#when-received)<br>[![](/reference_manual/control/broadcast_50p.png)](/fr/reference_manual/control#broadcast) [![](/reference_manual/control/comment_50p.png)](/fr/reference_manual/control#comment) [![](/reference_manual/control/for_50p.png)](/fr/reference_manual/control#for) [![](/reference_manual/control/repeatuntil_50p.png)](/fr/reference_manual/control#repeat-until)<br>[![](/reference_manual/control/stopthis_50p.png)](/fr/reference_manual/control#stop-this-task) [![](/reference_manual/control/stopother_50p.png)](/fr/reference_manual/control#stop-other-tasks) [![](/reference_manual/control/waitmicros_50p.png)](/fr/reference_manual/control#wait-microseconds) [![](/reference_manual/control/lastmsg_50p.png)](/fr/reference_manual/control#last-message)<br>[![](/reference_manual/control/arg_50p.png)](/fr/reference_manual/control#arg) [![](/reference_manual/control/call-cmd_50p.png)](/fr/reference_manual/control#call-custom-command) [![](/reference_manual/control/call-rep_50p.png)](/fr/reference_manual/control#call-custom-reporter) |
| --- | --- |

## when started {.tabset}

### Description

![](/reference_manual/control/whenstarted.png)  
 Les blocs chapeaux font partie d'un groupe de blocs de contrôle qui commencent à s'exécuter lorsque l'icône DÉMARRER ![](/reference_manual/common/runicon.png) est cliquée. Ces blocs chapeaux surveillent diverses conditions décrites dans leur intitulé. Celui-ci en particulier s'active lorsque la condition de démarrage du programme est remplie. D'autres vérifient l'état d'un bouton ou des conditions booléennes avant d'exécuter les blocs placés en dessous.

### Exemple

Exemple simple pour détecter une condition de démarrage de programme.

![](/reference_manual/control/code_whenstarted.png)

## when button pressed {.tabset}

### Description

![](/reference_manual/control/whenbutton.png)  
 Ce bloc chapeau surveille l'état des boutons du micro-périphérique et exécute le code placé en dessous lorsqu'un des boutons est pressé.  
 Il se déclenche une fois par pression. Si vous maintenez le bouton enfoncé, il ne se déclenchera pas à nouveau tant que vous ne relâcherez pas le bouton pour appuyer à nouveau.

**Note :** tous les micro-périphériques n'ont pas de boutons. Votre code pourrait ne pas fonctionner correctement selon la carte utilisée.

### Exemple

L'état du bouton B est surveillé, et lorsqu'il est pressé, la lettre B est affichée sur le panneau LED.

![](/reference_manual/control/code_whenb.png) ![](/reference_manual/control/code_whenb2.png)

## forever {.tabset}

### Description

![](/reference_manual/control/forever.png)  
 Les blocs en C appartiennent à un groupe de blocs de contrôle qui exécutent le code placé à l'intérieur tant que les conditions décrites dans leur intitulé sont vraies. On les appelle aussi blocs de BOUCLE. Celui-ci exécutera indéfiniment les blocs contenus à l'intérieur. Il est couramment utilisé pour représenter des valeurs graphiquement ou surveiller en continu les valeurs des ports, etc.

### Exemple

Le programme dit et fait défiler la température mesurée par le micro-périphérique.

![](/reference_manual/control/code_forever.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_forever.ubp)

## repeat {.tabset}

### Description

![](/reference_manual/control/repeat.png)  
 Ce bloc en C exécute le code placé à l'intérieur un nombre de fois spécifié.

### Exemple

Le programme calcule le total des 5 premiers nombres en bouclant 5 fois. À chaque répétition, la variable **num** est incrémentée de 1 et ajoutée à la variable **total**. À la fin, **total** contient le résultat de 1+2+3+4+5 = 15. Le total est affiché en utilisant les blocs DIRE et DÉFILER.

![](/reference_manual/control/code_repeat.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_repeat.ubp)

## wait millisecs {.tabset}

### Description

![](/reference_manual/control/waitmillis.png)  
 Ce bloc met en pause le flux d'exécution pendant un nombre de millisecondes spécifié. Il est utilisé pour mettre en pause et reprendre l'exécution du code de manière contrôlée.

### Exemple

Une attente de 1000 millisecondes (1 sec) est utilisée pour faire clignoter la LED du micro-périphérique par intervalles d'une seconde. Le même programme peut être modifié pour fonctionner avec une résolution plus fine grâce au bloc **wait microsecs**.

![](/reference_manual/control/code_waitmillis.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_setuserled.ubp)

## if {.tabset}

### Description

![](/reference_manual/control/if.png)  
 Le bloc SI vérifie une condition booléenne et exécute les blocs à l'intérieur une fois si la condition est vraie. Le triangle noir permet d'étendre le bloc SI avec plusieurs conditions SINON SI. Dans le cas où les branches SI ou SINON SI précédentes ne sont pas vraies, alors chacune des branches SINON SI suivantes est successivement évaluée et exécutée.

### Exemple

La variable **num** se voit attribuer un nombre aléatoire entre 1 et 10. L'opération MOD est utilisée pour tester si le nombre est pair ou impair. Si le reste de la division de **num** par 2 donne 0, le nombre est pair, sinon il est impair.

![code_if.png](/reference_manual/control/code_if.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_if.ubp)

## when {.tabset}

### Description

![](/reference_manual/control/when.png)  
 Lorsque le bloc chapeau QUAND est en cours d'exécution, il vérifie de manière répétée une condition booléenne. Lorsque la condition devient vraie, les blocs sous le chapeau sont exécutés. Si la condition est toujours vraie à la fin de l'exécution, les blocs sont exécutés à nouveau, et ce processus se répète jusqu'à ce que la condition devienne fausse.

**Note :** Le bloc chapeau QUAND inclut une attente de 10 millisecondes entre chaque cycle. Cela est utile pour filtrer les entrées instables (ex. boutons), mais limite les performances à un maximum de 100 itérations par seconde. Pour gérer des événements plus rapides, utilisez une instruction SI dans une boucle POUR TOUJOURS.

### Exemple

Le même exemple que dans le bloc SI est programmé ici en utilisant le bloc QUAND. Les conditions booléennes sont définies sur les résultats de l'opération MOD. Les trois blocs chapeaux (QUAND DÉMARRÉ, 1er et 2ème QUAND) commencent à s'exécuter simultanément lorsque l'icône DÉMARRER est cliquée. Le bloc POUR TOUJOURS sous le bloc QUAND DÉMARRÉ continue de générer des nombres aléatoires. Et les deux blocs QUAND s'exécutent en continu, évaluant leurs conditions et affichant les résultats correspondants.

![](/reference_manual/control/code_when.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_when.ubp)

## wait until {.tabset}

### Description

![](/reference_manual/control/waituntil.png)  
 Ce bloc de contrôle met en pause l'exécution du programme et attend jusqu'à ce que la condition booléenne spécifiée devienne vraie. Il peut être utilisé pour synchroniser des blocs de code s'exécutant en parallèle, en fonction des événements surveillés.

### Exemple

Dans cet exemple, le niveau de lumière ambiante est surveillé en utilisant le capteur de lumière intégré du micro-périphérique. Le capteur de lumière a une plage de 0 à 255, 0 étant sombre et 255 étant lumineux.

Lorsque l'on clique sur DÉMARRER, les deux blocs QUAND BOUTON PRESSÉ commencent à s'exécuter et vérifient l'état des boutons.

Lors de la pression sur le bouton A, la surveillance de la lumière démarre et le programme attend que les capteurs du micro-périphérique rapportent un niveau de lumière < 75. Lorsque cette condition devient vraie, un message d'alerte pour allumer la lumière est émis.

Le bouton B est programmé pour éteindre le processus de surveillance. Lorsqu'il est pressé, il arrête l'exécution de cette branche du programme.

![](/reference_manual/control/code_waituntil.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_waituntil.ubp)

## return {.tabset}

### Description

![](/reference_manual/control/return.png)  
 Le bloc RETOURNER est utilisé pour renvoyer une valeur spécifiée dans sa zone d'entrée. Cela peut être n'importe quel type de donnée. Bien qu'il soit possible d'utiliser le bloc RETOURNER n'importe où dans un programme pour afficher une valeur, de manière similaire au bloc DIRE, son utilisation correcte et la plus courante se fait dans une fonction (ou un bloc personnalisé rapporteur) pour renvoyer une valeur en tant que résultat du traitement effectué. Les blocs personnalisés qui renvoient une valeur sont appelés RAPPORTEUR à cause de cela. Notez que les blocs placés après le bloc RETOURNER ne seront pas exécutés.

### Exemple

Pour démontrer l'utilisation réelle du bloc RETOURNER, une fonction de bloc personnalisé appelée "c'est CHAUD" est programmée. La valeur du capteur de température du micro-périphérique est utilisée comme entrée pour la fonction. Arbitrairement, si la température est supérieure à 27°C, la fonction renvoie vrai (signifiant qu'il fait CHAUD). Toute autre valeur de température fait simplement renvoyer la valeur de température en entrée par la fonction.

Pour utiliser le bloc personnalisé dans le programme, deux blocs QUAND sont programmés pour surveiller et réagir aux changements de température. Un bloc QUAND surveille la valeur "vrai" renvoyée par le bloc personnalisé. Lorsqu'elle est détectée, il alerte "il est temps de se rafraîchir".

L'autre bloc QUAND surveille la condition opposée, c'est-à-dire quand "vrai" n'est PAS renvoyé. Dans ce cas, le programme affiche un message indiquant la température actuelle.

Pour tester le programme, maintenez simplement le processeur du micro-périphérique entre vos doigts et laissez sa température monter selon la température de votre corps. Alternativement, appliquez une petite source de chaleur sur la zone du capteur.

![](/reference_manual/control/code_return.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_return.ubp)

## when received {.tabset}

### Description

![](/reference_manual/control/whenreceived.png)  
 Ce bloc et son partenaire fonctionnel DIFFUSER sont généralement utilisés ensemble pour assurer une communication au sein du programme. Tout message envoyé avec la commande DIFFUSER est détecté et reçu via le bloc QUAND REÇU. Ainsi, les blocs placés sous ce bloc seront exécutés lors de la réception du message correspondant. Les messages peuvent être des chaînes de caractères ou des nombres. De plus, le bloc DERNIER MESSAGE contient le dernier message diffusé et reçu.

La diffusion est superficiellement similaire à l'appel d'une fonction, car les deux invoquent des actions nommées, mais ils fonctionnent différemment et servent des objectifs différents.

Appels de fonction :
- peuvent passer des paramètres et, pour un rapporteur, renvoyer un résultat
- sont un-à-un : il doit y avoir exactement une fonction définie avec le nom donné
- sont synchrones : le script appelant ne passe pas au bloc suivant tant que la fonction n'a pas renvoyé de valeur

Diffusion :
- ne peut pas passer de paramètres ni renvoyer de résultats
- est un-à-plusieurs : il peut y avoir zéro, un ou plusieurs scripts "quand _ reçu" pour une diffusion donnée
- est asynchrone : le script appelant continue sans attendre que les scripts déclenchés se terminent
- lance des tâches : les scripts déclenchés sont lancés en tant que tâches s'exécutant simultanément avec l'appelant et entre eux

L'idée de la diffusion a été inventée pour Scratch comme moyen de coordonner plusieurs sprites indépendants. Mais la diffusion est aussi utile dans MicroBlocks comme moyen de démarrer une ou plusieurs tâches simultanées.

La diffusion est également utilisée comme mécanisme de communication de messages entre MicroBlocks et d'autres systèmes. Par exemple, nous utilisons la diffusion avec TeachableMachine pour que les projets MicroBlocks répondent aux résultats de reconnaissance d'images d'un ordinateur portable. Nous utilisons le même mécanisme pour communiquer entre MicroBlocks et Snap!, ainsi qu'entre MicroBlocks et MIT App Inventor exécuté sur des appareils mobiles (via Bluetooth BLE dans ce dernier cas).

### Exemple

Cet exemple utilise tous les blocs liés aux messages de la catégorie Contrôle. Lorsque DÉMARRER est cliqué, le programme attend 2 secondes puis envoie le message "test". Le bloc QUAND REÇU surveille les messages et recherche spécifiquement le message "test". Lorsqu'il le reçoit, il exécute les blocs placés en dessous. Le message reçu sera fait défiler sur le panneau LED du micro-périphérique et affiché dans l'IDE.

![](/reference_manual/control/code_broadcast.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_broadcast.ubp)

## broadcast {.tabset}

### Description

![](/reference_manual/control/broadcast.png)  
 Voir QUAND REÇU ci-dessus. Ce bloc envoie le contenu du message spécifié dans le contexte du programme. Tous les blocs de message QUAND REÇU ayant le même contenu recevront le message et agiront en conséquence.

### Exemple

Cet exemple utilise tous les blocs liés aux messages de la catégorie Contrôle. Lorsque DÉMARRER est cliqué, le programme attend 2 secondes puis envoie le message "test". Le bloc QUAND REÇU surveille les messages et recherche spécifiquement le message "test". Lorsqu'il le reçoit, il exécute les blocs placés en dessous. Le message reçu sera fait défiler sur le panneau LED du micro-périphérique et affiché dans l'IDE.

![](/reference_manual/control/code_broadcast.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_broadcast.ubp)

## comment {.tabset}

### Description

![](/reference_manual/control/comment.png)  
 Il s'agit d'un bloc simple qui ne fait rien en particulier. Il est utilisé pour insérer des commentaires dans les séquences de blocs du programme.

## range {.tabset}

### Description

![](/reference_manual/control/range.png)  
 Ce bloc est utilisé pour définir un paramètre de plage pour la boucle POUR.  
 Le paramètre masqué "par" est utilisé pour ajuster la valeur d'incrémentation + ou -.  
 Après avoir ajusté les valeurs des blocs, placez le bloc dans le second paramètre du bloc de boucle POUR.

Notez que le bloc plage peut être utilisé dans un **ordre croissant ou décroissant avec des nombres**.

![](/reference_manual/control/code_forrange.png)

![](/reference_manual/control/code_rangefwdbwd.png)

> **NOTE** que le résultat du bloc plage est une liste de nombres et qu'elle est allouée au moment de l'exécution du bloc. Si cette fonctionnalité est utilisée avec de très grandes plages de nombres, la pré-allocation peut poser des problèmes de mémoire disponible. Vérifiez la taille de la liste résultante avant de valider votre code.  
>  ![code_rangeerror.png](/reference_manual/control/code_rangeerror.png)
{.is-warning}

## for {.tabset}

### Description

![](/reference_manual/control/for.png)

Ce bloc est l'un des blocs en C de boucle. Il fonctionne de deux manières différentes selon le type d'entrée spécifié.

Si l'**entrée est un NOMBRE**, les blocs placés à l'intérieur seront exécutés autant de fois que le nombre. À chaque itération de la boucle, en commençant par un, le paramètre de contrôle **i** sera incrémenté de un. Cette valeur peut être utilisée dans le code du programme comme bon vous semble.

Le nom du paramètre de contrôle peut être modifié en cliquant sur le **i** et en tapant un nouveau nom.

Si l'**entrée est une LISTE**, les blocs placés à l'intérieur seront exécutés autant de fois qu'il y a d'éléments dans la liste. À chaque itération, le paramètre de contrôle **i** prendra successivement la valeur de chaque élément de la liste.

### Exemple

L'exemple démontre les deux utilisations du bloc POUR.

Le premier groupe de blocs montre que le paramètre d'entrée est de type **NOMBRE**. Par conséquent, à chaque itération de la boucle, **i** prend les valeurs 1, 2, 3 ; et le bloc DIRE affiche les valeurs 1, 2, 3.

Le second groupe de blocs montre que le paramètre d'entrée est de type **LISTE**. Le nom du paramètre de contrôle **i** a été changé en **élément** pour mieux correspondre au type de liste. Par conséquent, à chaque itération de la boucle, **élément** prend successivement les valeurs chat, chien, oiseau ; et le bloc DIRE affiche les valeurs chat, chien, oiseau.

![](/reference_manual/control/code_for.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_for.ubp)

## repeat until {.tabset}

### Description

![](/reference_manual/control/repeatuntil.png)  
 Ce bloc en C de boucle est utilisé pour exécuter les blocs placés à l'intérieur, jusqu'à ce que la condition booléenne spécifiée devienne vraie. À ce stade, le bloc suivant le bloc en C sera exécuté.

### Exemple

L'état du bouton A est vérifié dans le bloc RÉPÉTER JUSQU'À, et un message texte est affiché. Lorsque le bouton A est pressé, "Bouton A détecté" est affiché.

![](/reference_manual/control/code_repeatuntil1.png) ![](/reference_manual/control/code_repeatuntil2.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_repeatuntil.ubp)

## stop this task {.tabset}

### Description

![](/reference_manual/control/stopthis.png)  
 Ce bloc, ainsi que son partenaire ARRÊTER LES AUTRES TÂCHES, sont tous deux utilisés pour contrôler l'exécution du programme. Ce bloc arrête l'exécution de tous les blocs dont il fait partie, ou qui se trouvent sous le même bloc chapeau. Une fois ce bloc exécuté dans un groupe de blocs, rien d'autre ne sera exécuté dans ce groupe. Toutes les autres parties / groupes de blocs du programme continueront de s'exécuter.

### Exemple

L'exemple démontre l'utilisation des deux blocs d'arrêt :

> ![](/reference_manual/control/stopthis_50p.png)  
>  ![](/reference_manual/control/stopother_50p.png)
{.is-info}

Le groupe de blocs à droite est dans une boucle continue comptant à rebours et décrémentant sa variable locale **num**.

Le groupe de blocs de gauche est également dans une boucle continue, comptant à rebours et décrémentant sa variable locale **num**.

Cependant, à **num = 10** dans le compte à rebours, la séquence de gauche exerce un contrôle sur l'autre groupe et l'arrête en utilisant le bloc ARRÊTER LES AUTRES TÂCHES. Cela est prouvé par le fait que la boucle POUR TOUJOURS et le compte à rebours de l'autre bloc se terminent à num = 10, tel qu'affiché.

La séquence de blocs de gauche continue de s'exécuter, tout en vérifiant la condition **num <= 0**. Lorsqu'elle atteint ce point, elle exécute le bloc ARRÊTER CETTE TÂCHE et termine sa propre exécution, après avoir affiché le message "Arrêt à 0".

Remarquez que le tout dernier bloc DIRE dans la séquence de gauche n'est JAMAIS exécuté. Une fois que ARRÊTER CETTE TÂCHE est émis et terminé, toutes les activités du bloc de gauche sont terminées. D'où l'absence d'affichage du message "Après la boucle POUR TOUJOURS".

![](/reference_manual/control/code_stop.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_stopthis.ubp)

## stop other tasks {.tabset}

### Description

![](/reference_manual/control/stopother.png)  
 Ce bloc, ainsi que son partenaire ARRÊTER CETTE TÂCHE, sont tous deux utilisés pour contrôler l'exécution du programme. Ce bloc arrête l'exécution de tous les autres blocs du programme. Une fois ce bloc exécuté dans un groupe de blocs, toutes les autres parties / groupes de blocs du programme cesseront de s'exécuter. Le groupe de blocs dans lequel se trouve ce bloc, ou ceux placés sous le même bloc chapeau, continueront de s'exécuter.

### Exemple

L'exemple démontre l'utilisation des deux blocs d'arrêt :

> ![](/reference_manual/control/stopthis_50p.png)  
>  ![](/reference_manual/control/stopother_50p.png)
{.is-info}

Le groupe de blocs à droite est dans une boucle continue comptant à rebours et décrémentant sa variable locale **num**.

Le groupe de blocs de gauche est également dans une boucle continue, comptant à rebours et décrémentant sa variable locale **num**.

Cependant, à **num = 10** dans le compte à rebours, la séquence de gauche exerce un contrôle sur l'autre groupe et l'arrête en utilisant le bloc ARRÊTER LES AUTRES TÂCHES. Cela est prouvé par le fait que la boucle POUR TOUJOURS et le compte à rebours du bloc de droite se terminent à num = 10. Cela s'observe lorsque vous exécutez le code.

La séquence de blocs de gauche continue de s'exécuter, tout en vérifiant la condition **num = 10**. Lorsqu'elle atteint ce point, elle exécute le bloc ARRÊTER CETTE TÂCHE et termine sa propre exécution, après avoir affiché le message "Arrêt à 0".

Remarquez que le tout dernier bloc DIRE dans la séquence de gauche n'est JAMAIS exécuté. Une fois que ARRÊTER CETTE TÂCHE est émis et terminé, toutes les activités du bloc de gauche sont terminées. D'où l'absence d'affichage du message "Après la boucle POUR TOUJOURS".

![](/reference_manual/control/code_stop.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_stopthis.ubp)

## Avancé

## wait microsecs {.tabset}

### Description

![](/reference_manual/control/waitmicros.png)  
 Ce bloc met en pause le flux d'exécution pendant un nombre de microsecondes spécifié. Il est utilisé pour mettre en pause et reprendre l'exécution du code de manière contrôlée.

### Exemple

Voir les **millisecondes** ci-dessus pour le programme exemple.

## last message {.tabset}

### Description

![](/reference_manual/control/lastmsg.png)  
 Renvoie le dernier message envoyé dans tout le programme, chronologiquement parlant.

Notez que ce n'est PAS le dernier message reçu par une séquence de blocs particulière du programme, et c'est indépendant de l'exécution du bloc QUAND REÇU.

Il n'y a pas de mise en file d'attente des messages dans le système. S'il n'y a pas de bloc QUAND REÇU **correspondant** en attente lorsqu'un message est envoyé, il sera manqué et écrasé par le message suivant.

### Exemple

La séquence de blocs de gauche envoie trois messages à la suite avec des pauses de 50 millisecondes entre chaque. La séquence de blocs de droite rapporte le dernier message rencontré lorsqu'elle reçoit le message "un".

Lors de l'exécution, on voit le message **"trois"**, mais jamais le message **"un"**, même si le bloc QUAND REÇU est activé lorsque le message **"un"** est reçu. C'est à cause du bloc ATTENDRE 500 MILLISECONDES dans le code. Le délai est si long que même si l'ensemble des blocs s'exécute lorsque le message **"un"** est reçu (à ce moment-là, **dernier message = un**), au moment où le bloc DIRE s'exécute, deux messages supplémentaires ont été reçus et le dernier message n'est plus "un" mais "trois".

![](/reference_manual/control/code_lastmsg.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_lastmsg.ubp)

## call custom command {.tabset}

### Description

![](/reference_manual/control/call-cmd.png)  
 Appelle le bloc personnalisé nommé (nom de la fonction), éventuellement avec une liste de paramètres.

Le bloc personnalisé appelé est défini dans la catégorie Mes blocs. S'il possède des paramètres d'entrée, ceux-ci peuvent lui être passés dans le bloc d'appel via la liste de paramètres. Même un seul paramètre doit être au format d'une liste.

L'entrée **nom de la fonction** listera tous les blocs personnalisés définis lorsque la flèche vers le bas est sélectionnée.

### Exemple

Nous avons défini un bloc personnalisé appelé **clignoter**. Nous allons l'exécuter en utilisant le bloc d'appel.  
 Clignoter n'a aucun paramètre, nous n'utilisons donc pas cette section du bloc d'appel.

L'image montre la définition de **clignoter**, son format en utilisation, et l'instruction d'appel avec le nom de la fonction sélectionné.

![](/reference_manual/control/code-callcmd-final.png)

## call custom reporter {.tabset}

### Description

![](/reference_manual/control/call-rep.png)  
 Appelle le bloc personnalisé nommé (nom de la fonction), éventuellement avec une liste de paramètres ; et renvoie le résultat de l'appel. Normalement, cela serait assigné à une variable pour un traitement ultérieur.

Le bloc personnalisé appelé est défini dans la catégorie Mes blocs. S'il possède des paramètres d'entrée, ceux-ci peuvent lui être passés dans le bloc d'appel via la liste de paramètres. Même un seul paramètre doit être au format d'une liste.

L'entrée **nom de la fonction** listera tous les blocs personnalisés définis lorsque la flèche vers le bas est sélectionnée.

### Exemple

Nous avons défini un bloc personnalisé appelé **concaténer**. Il est programmé pour prendre deux entrées textuelles et en renvoyer une autre qui les place l'une après l'autre.  
 Nous allons l'exécuter en utilisant le bloc d'appel.

Concaténer a deux paramètres, nous utilisons donc la section liste de paramètres du bloc d'appel pour les lui passer. Comme les paramètres doivent être au format liste, nous utilisons le bloc de la catégorie Données **liste** pour les convertir en type liste.

L'image montre la définition de **concaténer**, son format en utilisation, et l'instruction d'appel avec le nom de la fonction sélectionné. Le résultat de l'appel est également affiché.

![](/reference_manual/control/code-callrep-final.png)

## arg

![](/reference_manual/control/arg.png)

Utile pour travailler avec des arguments optionnels. Renvoie l'argument donné ou une valeur par défaut si l'argument n'a pas été fourni par l'appelant.
