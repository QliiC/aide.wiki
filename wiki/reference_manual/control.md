---
title: Contrôle
description: 
published: true
date: 2026-12-01T00:47:24.970Z
tags: 
editor: markdown
dateCreated: 2020-12-17T18:52:33.697Z
---
# Contrôle {.tabset}

| ![](/images/fr/reference_manual/menus/menu_control_70p.png) | <br>[![](/images/fr/reference_manual/control/whenstarted_50p.png)](/fr/reference_manual/control#when-started) [![](/images/fr/reference_manual/control/whenbutton_50p.png)](/fr/reference_manual/control#when-button-pressed) [![](/images/fr/reference_manual/control/forever_50p.png)](/fr/reference_manual/control#forever) [![](/images/fr/reference_manual/control/repeat_50p.png)](/fr/reference_manual/control#repeat) [![](/images/fr/reference_manual/control/waitmillis_50p.png)](/fr/reference_manual/control#wait-millisecs)<br>[![](/images/fr/reference_manual/control/if_50p.png)](/fr/reference_manual/control#if) [![](/images/fr/reference_manual/control/when_50p.png)](/fr/reference_manual/control#when) [![](/images/fr/reference_manual/control/waituntil_50p.png)](/fr/reference_manual/control#wait-until) [![](/images/fr/reference_manual/control/return_50p.png)](/fr/reference_manual/control#return) [![](/images/fr/reference_manual/control/whenreceived_50p.png)](/fr/reference_manual/control#when-received)<br>[![](/images/fr/reference_manual/control/broadcast_50p.png)](/fr/reference_manual/control#broadcast) [![](/images/fr/reference_manual/control/comment_50p.png)](/fr/reference_manual/control#comment) [![](/images/fr/reference_manual/control/for_50p.png)](/fr/reference_manual/control#for) [![](/images/fr/reference_manual/control/repeatuntil_50p.png)](/fr/reference_manual/control#repeat-until)<br>[![](/images/fr/reference_manual/control/stopthis_50p.png)](/fr/reference_manual/control#stop-this-task) [![](/images/fr/reference_manual/control/stopother_50p.png)](/fr/reference_manual/control#stop-other-tasks) [![](/images/fr/reference_manual/control/waitmicros_50p.png)](/fr/reference_manual/control#wait-microseconds) [![](/images/fr/reference_manual/control/lastmsg_50p.png)](/fr/reference_manual/control#last-message)<br>[![](/images/fr/reference_manual/control/arg_50p.png)](/fr/reference_manual/control#arg) [![](/images/fr/reference_manual/control/call-cmd_50p.png)](/fr/reference_manual/control#call-custom-command) [![](/images/fr/reference_manual/control/call-rep_50p.png)](/fr/reference_manual/control#call-custom-reporter) |
| --- | --- |

## when started {.tabset}

### Description

![](/images/fr/reference_manual/control/whenstarted.png)  
 Les blocs chapeau appartiennent à un groupe de blocs de contrôle qui démarrent leur exécution lorsque l'on clique sur l'icône DÉMARRER ![](/images/fr/reference_manual/common/runicon.png). Ces blocs chapeau surveillent diverses conditions indiquées dans leur libellé. Celui-ci s'active lorsque la condition de démarrage du programme devient vraie. D'autres vérifient l'état d'un bouton ou des conditions booléennes avant d'exécuter les blocs placés en dessous d'eux.

### Exemple

Exemple simple pour détecter une condition de démarrage du programme.

![](/images/fr/reference_manual/control/code_whenstarted.png)

## when button pressed {.tabset}

### Description

![](/images/fr/reference_manual/control/whenbutton.png)  
 Ce bloc chapeau surveille l'état des boutons du microcontrôleur et exécute le code placé en dessous lorsqu'un des boutons de l'appareil est pressé.  
 Il se déclenche une fois à chaque pression du bouton. Si vous maintenez le bouton enfoncé, il ne se redéclenche pas tant que vous ne relâchez pas le bouton et ne le pressez pas à nouveau.

**Remarque :** tous les microcontrôleurs ne possèdent pas de boutons. Votre code pourrait ne pas fonctionner correctement selon l'appareil cible.

### Exemple

L'état du bouton B est surveillé, et lorsqu'il est pressé, la lettre B s'affiche sur la matrice de LED.

![](/images/fr/reference_manual/control/code_whenb.png) ![](/images/fr/reference_manual/control/code_whenb2.png)

## forever {.tabset}

### Description

![](/images/fr/reference_manual/control/forever.png)  
 Les blocs en C appartiennent à un groupe de blocs de contrôle qui exécutent le code placé à l'intérieur tant que les conditions indiquées dans leur libellé sont vraies. On les appelle également blocs de BOUCLE. Celui-ci exécute les blocs qu'il contient indéfiniment. Il est couramment utilisé pour tracer des graphiques de valeurs ou surveiller en continu les valeurs d'un port, etc.

### Exemple

Le programme dit et fait défiler la température mesurée par le microcontrôleur.

![](/images/fr/reference_manual/control/code_forever.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_forever.ubp)

## repeat {.tabset}

### Description

![](/images/fr/reference_manual/control/repeat.png)  
 Ce bloc en C exécute le code placé à l'intérieur un nombre spécifié de fois.

### Exemple

Le programme calcule la somme des 5 premiers nombres en effectuant une boucle 5 fois. À chaque répétition, la variable **num** est incrémentée de 1 et ajoutée à la variable **total**. À la fin, **total** contient le résultat de 1+2+3+4+5 = 15. Le total est affiché à l'aide des blocs SAY et SCROLL.

![](/images/fr/reference_manual/control/code_repeat.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_repeat.ubp)

## wait millisecs {.tabset}

### Description

![](/images/fr/reference_manual/control/waitmillis.png)  
 Ce bloc met en pause le flux d'exécution pendant un nombre spécifié de millisecondes. Il sert à interrompre et reprendre l'exécution du code de manière contrôlée.

### Exemple

Une pause de 1000 millisecondes (1 s) est utilisée pour faire clignoter la LED du microcontrôleur à intervalles d'une seconde. Le même programme peut être modifié pour fonctionner avec une plus grande précision à l'aide du bloc **wait microsecs**.

![](/images/fr/reference_manual/control/code_waitmillis.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_setuserled.ubp)

## if {.tabset}

### Description

![](/images/fr/reference_manual/control/if.png)  
 Le bloc IF vérifie la condition booléenne et exécute les blocs qu'il contient une seule fois si la condition booléenne est évaluée à vrai. Le triangle noir permet d'étendre le bloc IF en ajoutant plusieurs conditions ELSE IF. Si le IF précédent ou les branches ELSE IF ne sont pas vraies, chacune des conditions ELSE IF suivantes est successivement évaluée et exécutée.

### Exemple

La variable **num** reçoit un nombre aléatoire entre 1 et 10. L'opération MOD est utilisée pour tester la parité du nombre. Si le reste de la division de **num** par 2 est égal à 0, le nombre est pair, sinon il est impair.

![code_if.png](/images/fr/reference_manual/control/code_if.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_if.ubp)

## when {.tabset}

### Description

![](/images/fr/reference_manual/control/when.png)  
 Lorsque le bloc chapeau WHEN est en cours d'exécution, il vérifie de manière répétée une condition booléenne. Lorsque la condition devient vraie, les blocs situés sous le bloc chapeau sont exécutés. Si la condition est toujours vraie à la fin de l'exécution, les blocs sont exécutés à nouveau, et ce processus se répète jusqu'à ce que la condition devienne fausse.

**Remarque :** Le bloc chapeau WHEN inclut une attente de 10 millisecondes entre chaque cycle. Cela est utile pour filtrer les rebonds d'entrées bruitées (par exemple les boutons), mais limite les performances à un maximum de 100 itérations par seconde. Pour gérer des événements plus rapides, utilisez une instruction IF à l'intérieur d'une boucle FOREVER.

### Exemple

Le même exemple que pour le bloc IF est programmé ici avec le bloc WHEN. Les conditions booléennes sont définies sur les résultats de l'opération MOD. Les trois blocs chapeau (WHEN STARTED, le 1er et le 2e WHEN) démarrent simultanément lorsque l'on clique sur l'icône DÉMARRER. Le bloc FOREVER sous le bloc WHEN STARTED génère en continu des nombres aléatoires. Et les deux blocs WHEN s'exécutent en continu, évaluant leurs conditions et affichant les résultats correspondants.

![](/images/fr/reference_manual/control/code_when.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_when.ubp)

## wait until {.tabset}

### Description

![](/images/fr/reference_manual/control/waituntil.png)  
 Ce bloc de contrôle met en pause l'exécution du programme et attend que la condition booléenne spécifiée devienne vraie. Il peut être utilisé pour synchroniser des blocs de code s'exécutant en parallèle, en fonction d'événements surveillés.

### Exemple

Dans cet exemple, le niveau de lumière ambiante est surveillé à l'aide du capteur de lumière intégré du microcontrôleur. Le capteur de lumière a une plage de 0 à 255, 0 correspondant à l'obscurité et 255 à une forte luminosité.

Lorsque l'on clique sur RUN, les deux blocs WHEN BUTTON PRESSED commencent à s'exécuter et à vérifier l'état des boutons.

Lors de l'appui sur le bouton A, la surveillance de la lumière démarre et le programme attend que les capteurs du microcontrôleur indiquent un niveau de lumière < 75. Lorsque cette condition devient vraie, un message d'alerte demandant d'allumer les lumières est émis.

Le bouton B est programmé pour arrêter le processus de surveillance. Lorsqu'il est pressé, il interrompt l'exécution de cette branche du programme.

![](/images/fr/reference_manual/control/code_waituntil.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_waituntil.ubp)

## return {.tabset}

### Description

![](/images/fr/reference_manual/control/return.png)  
 Le bloc RETURN sert à renvoyer une valeur spécifiée dans sa zone d'entrée. Il peut s'agir de n'importe quel type de données. Bien qu'il soit possible d'utiliser le bloc RETURN n'importe où dans un programme pour afficher une valeur, à l'instar du bloc SAY, son utilisation correcte et la plus courante consiste à l'utiliser dans une fonction (ou un bloc personnalisé de type rapporteur) pour renvoyer une valeur résultant du traitement effectué. Les blocs personnalisés qui renvoient une valeur sont appelés RAPPORTEUR (REPORTER) pour cette raison. Notez que les blocs placés après le bloc RETURN ne seront pas exécutés.

### Exemple

Pour illustrer l'utilisation réelle du bloc RETURN, un bloc personnalisé appelé « it's HOT » est programmé. La valeur du capteur de température du microcontrôleur est utilisée comme entrée de la fonction. Arbitrairement, si la température est supérieure à 27 °C, la fonction renvoie vrai (signifiant qu'il fait CHAUD). Pour toute autre valeur de température, la fonction renvoie simplement la température d'entrée.

Pour utiliser le bloc personnalisé dans le programme, deux blocs WHEN sont programmés pour surveiller et réagir aux variations de température. Un bloc WHEN surveille la valeur vrai renvoyée par le bloc personnalisé. Lorsqu'elle est détectée, il affiche l'alerte « time to cool off. ».

L'autre bloc WHEN surveille la condition opposée, c'est-à-dire lorsque vrai n'est PAS renvoyé. Dans ce cas, le programme affiche un message indiquant la température actuelle.

Pour tester le programme, tenez simplement le processeur du microcontrôleur entre vos doigts et laissez sa température augmenter grâce à la chaleur de votre corps. Vous pouvez également appliquer une petite source de chaleur sur la zone du capteur.

![](/images/fr/reference_manual/control/code_return.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_return.ubp)

## when received {.tabset}

### Description

![](/images/fr/reference_manual/control/whenreceived.png)  
 Ce bloc et son binôme fonctionnel BROADCAST sont généralement utilisés ensemble pour établir un moyen de communication au sein du programme. Tout message envoyé avec la commande BROADCAST est détecté et reçu via le bloc WHEN RECEIVED. Ainsi, les blocs placés sous ce bloc seront exécutés à la réception du message correspondant. Les messages peuvent être des chaînes de caractères ou des nombres. De plus, le bloc LAST MESSAGE contient le dernier message diffusé et reçu.

Diffuser un message est superficiellement similaire à l'appel d'une fonction dans la mesure où les deux invoquent une action nommée, mais ils fonctionnent différemment et servent des objectifs distincts.

Les appels de fonction :

- peuvent passer des paramètres et, pour un bloc rapporteur, renvoyer un résultat
- sont de type un-à-un : il doit y avoir exactement une fonction définie avec le nom donné
- sont synchrones : le script appelant ne passe pas au bloc suivant tant que la fonction n'a pas renvoyé de résultat

Les diffusions de messages (Broadcast) :

- ne peuvent pas passer de paramètres ni renvoyer de résultats
- sont de type un-à-plusieurs : il peut y avoir zéro, un ou plusieurs scripts « when _ received » pour un message donné
- sont asynchrones : le script appelant continue sans attendre la fin des scripts déclenchés
- lancent des tâches : les scripts déclenchés sont lancés comme des tâches qui s'exécutent simultanément avec l'appelant et entre elles

L'idée de diffusion de messages a été inventée pour Scratch afin de coordonner plusieurs lutins indépendants. Mais la diffusion est également utile dans MicroBlocks pour démarrer une ou plusieurs tâches simultanées.

La diffusion est aussi utilisée comme mécanisme de communication par messages entre MicroBlocks et d'autres systèmes. Par exemple, nous utilisons la diffusion avec TeachableMachine pour que les projets MicroBlocks réagissent aux résultats de reconnaissance d'images d'un ordinateur portable. Nous utilisons le même mécanisme pour communiquer entre MicroBlocks et Snap! ainsi qu'entre MicroBlocks et MIT App Inventor exécuté sur des appareils mobiles (via Bluetooth BLE dans ce dernier cas).

### Exemple

Cet exemple utilise tous les blocs liés aux messages de la catégorie Contrôle. Lorsque l'on clique sur DÉMARRER, le programme attend 2 secondes puis envoie le message « test ». Le bloc WHEN RECEIVED surveille les messages et recherche spécifiquement le message « test ». Lorsqu'il le reçoit, il exécute les blocs situés en dessous. Le message reçu défile sur la matrice de LED du microcontrôleur et s'affiche dans l'IDE.

![](/images/fr/reference_manual/control/code_broadcast.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_broadcast.ubp)

## broadcast {.tabset}

### Description

![](/images/fr/reference_manual/control/broadcast.png)  
 Voir WHEN RECEIVED ci-dessus. Ce bloc envoie le contenu du message spécifié dans le contexte du programme. Tous les blocs WHEN RECEIVED ayant le même contenu de message recevront le message et agiront en conséquence.

### Exemple

Cet exemple utilise tous les blocs liés aux messages de la catégorie Contrôle. Lorsque l'on clique sur DÉMARRER, le programme attend 2 secondes puis envoie le message « test ». Le bloc WHEN RECEIVED surveille les messages et recherche spécifiquement le message « test ». Lorsqu'il le reçoit, il exécute les blocs situés en dessous. Le message reçu défile sur la matrice de LED du microcontrôleur et s'affiche dans l'IDE.

![](/images/fr/reference_manual/control/code_broadcast.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_broadcast.ubp)

## comment {.tabset}

### Description

![](/images/fr/reference_manual/control/comment.png)  
 Il s'agit d'un bloc simple qui n'effectue aucune action particulière. Il sert à placer des commentaires dans les séquences de blocs du programme.

## range {.tabset}

### Description

![](/images/fr/reference_manual/control/range.png)  
 Ce bloc sert à définir un paramètre de plage pour la boucle FOR.  
 Le paramètre caché « by » permet d'ajuster la valeur d'incrémentation (+ ou -).  
 Après avoir ajusté les valeurs du bloc, placez-le dans le second paramètre du bloc de boucle FOR.

Notez que le bloc range peut être utilisé en **ordre croissant ou décroissant avec des nombres**.

![](/images/fr/reference_manual/control/code_forrange.png)

![](/images/fr/reference_manual/control/code_rangefwdbwd.png)

> **REMARQUE :** le résultat du bloc range est une liste de nombres allouée au moment de l'exécution du bloc. Si cette fonctionnalité est utilisée avec de très grandes plages de nombres, la pré-allocation peut poser des problèmes de disponibilité de la mémoire. Vérifiez la taille de la liste résultante avant de l'intégrer à votre code.  
>  ![code_rangeerror.png](/images/fr/reference_manual/control/code_rangeerror.png)
{.is-warning}

## for {.tabset}

### Description

![](/images/fr/reference_manual/control/for.png)

Ce bloc est l'un des blocs de boucle en C. Il fonctionne de deux manières différentes selon le type d'entrée spécifié.

Si l'**entrée est un NOMBRE**, les blocs placés à l'intérieur sont exécutés autant de fois que ce nombre. À chaque itération de la boucle, en commençant par un, le paramètre de contrôle **i** est incrémenté de un. Cette valeur peut être utilisée dans le code du programme comme vous le souhaitez.

Le nom du paramètre de contrôle peut être modifié en cliquant sur **i** et en saisissant un nouveau nom.

Si l'**entrée est une LISTE**, les blocs placés à l'intérieur sont exécutés autant de fois qu'il y a d'éléments dans la liste. À chaque itération, le paramètre de contrôle **i** prend successivement la valeur de chaque élément de la liste.

### Exemple

L'exemple illustre les deux utilisations du bloc FOR.

Le premier groupe de blocs montre que le paramètre d'entrée est de type **NOMBRE**. Par conséquent, à chaque itération de la boucle, **i** prend les valeurs 1, 2, 3 ; et le bloc SAY affiche les valeurs 1, 2, 3.

Le second groupe de blocs montre que le paramètre d'entrée est de type **LISTE**. Le nom du paramètre de contrôle **i** a été remplacé par **item** pour mieux correspondre au type liste. Par conséquent, à chaque itération de la boucle, **item** prend successivement les valeurs cat, dog, bird ; et le bloc SAY affiche les valeurs cat, dog, bird.

![](/images/fr/reference_manual/control/code_for.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_for.ubp)

## repeat until {.tabset}

### Description

![](/images/fr/reference_manual/control/repeatuntil.png)  
 Ce bloc de boucle en C sert à exécuter les blocs placés à l'intérieur jusqu'à ce que la condition booléenne spécifiée devienne vraie. À ce moment-là, le bloc suivant après le bloc en C s'exécute.

### Exemple

L'état du bouton A est vérifié dans le bloc REPEAT UNTIL, et un message texte est affiché. Lorsque le bouton A est pressé, « Button A detected » s'affiche.

![](/images/fr/reference_manual/control/code_repeatuntil1.png) ![](/images/fr/reference_manual/control/code_repeatuntil2.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_repeatuntil.ubp)

## stop this task {.tabset}

### Description

![](/images/fr/reference_manual/control/stopthis.png)  
 Ce bloc, ainsi que son binôme STOP OTHER TASKS, servent tous deux à contrôler l'exécution du programme. Ce bloc arrête l'exécution de tous les blocs dont il fait partie, ou qui se trouvent sous le même bloc chapeau. Une fois ce bloc exécuté dans un groupe de blocs, rien d'autre ne s'exécutera dans ce groupe. Toutes les autres parties / groupes de blocs du programme continueront de s'exécuter.

### Exemple

L'exemple illustre l'utilisation des deux blocs d'arrêt :

> ![](/images/fr/reference_manual/control/stopthis_50p.png)  
>  ![](/images/fr/reference_manual/control/stopother_50p.png)
{.is-info}

Le groupe de blocs de droite est dans une boucle continue qui compte à rebours et décrémente sa variable locale **num**.

Le groupe de blocs de gauche est également dans une boucle continue, comptant à rebours et décrémentant sa variable locale **num**.

Cependant, lorsque **num = 10** dans le compte à rebours, la séquence de gauche prend le contrôle de l'autre groupe et l'arrête à l'aide du bloc STOP OTHER TASKS. Cela se voit par le fait que la boucle forever de l'autre bloc et son compte à rebours s'arrêtent à num = 10, comme affiché.

La séquence de blocs de gauche continue de s'exécuter tout en vérifiant la condition **num <= 0**. Lorsqu'elle atteint ce point, elle exécute le bloc STOP THIS TASK et termine sa propre exécution, après avoir affiché le message « Stopping at 0 ».

Notez que le tout dernier bloc SAY de la séquence de gauche n'est JAMAIS exécuté. Une fois que STOP THIS TASK est exécuté, toutes les activités du bloc de gauche sont terminées. Par conséquent, le message « After the FOREVER loop » ne s'affiche pas.

![](/images/fr/reference_manual/control/code_stop.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_stopthis.ubp)

## stop other tasks {.tabset}

### Description

![](/images/fr/reference_manual/control/stopother.png)  
 Ce bloc, ainsi que son binôme STOP THIS TASK, servent tous deux à contrôler l'exécution du programme. Ce bloc arrête l'exécution de tous les autres blocs du programme. Une fois ce bloc exécuté dans un groupe de blocs, toutes les autres parties / groupes de blocs du programme cessent de s'exécuter. Le groupe de blocs dans lequel se trouve ce bloc, ou qui est sous le même bloc chapeau, continuera de s'exécuter.

### Exemple

L'exemple illustre l'utilisation des deux blocs d'arrêt :

> ![](/images/fr/reference_manual/control/stopthis_50p.png)  
>  ![](/images/fr/reference_manual/control/stopother_50p.png)
{.is-info}

Le groupe de blocs de droite est dans une boucle continue qui compte à rebours et décrémente sa variable locale **num**.

Le groupe de blocs de gauche est également dans une boucle continue, comptant à rebours et décrémentant sa variable locale **num**.

Cependant, lorsque **num = 10** dans le compte à rebours, la séquence de gauche prend le contrôle de l'autre groupe et l'arrête à l'aide du bloc STOP OTHER TASKS. Cela se voit par le fait que la boucle forever du bloc de droite et son compte à rebours s'arrêtent à num = 10. Vous pouvez l'observer lorsque vous exécutez le code.

La séquence de blocs de gauche continue de s'exécuter tout en vérifiant la condition **num = 10**. Lorsqu'elle atteint ce point, elle exécute le bloc STOP THIS TASK et termine sa propre exécution, après avoir affiché le message « Stopping at 0 ».

Notez que le tout dernier bloc SAY de la séquence de gauche n'est JAMAIS exécuté. Une fois que STOP THIS TASK est exécuté, toutes les activités du bloc de gauche sont terminées. Par conséquent, le message « After the FOREVER loop » ne s'affiche pas.

![](/images/fr/reference_manual/control/code_stop.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_stopthis.ubp)

## Avancé

## wait microsecs {.tabset}

### Description

![](/images/fr/reference_manual/control/waitmicros.png)  
 Ce bloc met en pause le flux d'exécution pendant un nombre spécifié de microsecondes. Il sert à interrompre et reprendre l'exécution du code de manière contrôlée.

### Exemple

Voir **wait millisecs** ci-dessus pour le programme d'exemple.

## last message {.tabset}

### Description

![](/images/fr/reference_manual/control/lastmsg.png)  
 Renvoie le dernier message jamais envoyé dans l'ensemble du programme, chronologiquement parlant.

Notez qu'il ne s'agit PAS du dernier message reçu par une séquence de blocs particulière du programme, et qu'il est indépendant de l'exécution du bloc WHEN RECEIVED.

Il n'y a pas de file d'attente pour les messages dans le système. S'il n'y a aucun bloc WHEN RECEIVED **correspondant** en attente lorsqu'un message est envoyé, il sera manqué et écrasé par le message suivant.

### Exemple

La séquence de blocs de gauche envoie trois messages d'affilée avec des pauses de 50 millisecondes entre chaque. La séquence de blocs de droite rapporte le dernier message rencontré lorsqu'elle reçoit le message « one ».

Lors de l'exécution, on voit le message **« three »**, mais jamais le message **« one »**, même si le bloc WHEN RECEIVED est activé lorsque le message **« one »** est reçu. Cela est dû au bloc WAIT 500 MILLISECS dans le code. Le délai est si long que même si l'ensemble de blocs s'exécute lorsque le message **« one »** est reçu (à ce moment-là, **last message = one**), au moment où SAY s'exécute, deux autres messages ont été reçus et le dernier message n'est plus « one » mais « three ».

![](/images/fr/reference_manual/control/code_lastmsg.png)

[Télécharger l'exemple](https://wiki.microblocks.fun/reference_manual/examples/code_lastmsg.ubp)

## call custom command {.tabset}

### Description

![](/images/fr/reference_manual/control/call-cmd.png)  
 Appelle le bloc personnalisé nommé (nom de la fonction), éventuellement avec une liste de paramètres.

Le bloc personnalisé appelé est défini dans la catégorie Mes blocs. S'il possède des paramètres d'entrée, ceux-ci peuvent lui être passés dans le bloc d'appel via la liste de paramètres. Même un paramètre unique doit être au format liste.

Le champ **function name** liste tous les blocs personnalisés définis lorsque la flèche vers le bas est sélectionnée.

### Exemple

Nous avons défini un bloc personnalisé appelé **blink**. Nous allons l'exécuter à l'aide du bloc d'appel.  
 **blink** n'a aucun paramètre, nous n'utilisons donc pas cette section du bloc d'appel.

L'image montre la définition de **blink**, son format d'utilisation et l'instruction d'appel avec le nom de la fonction sélectionné.

![](/images/fr/reference_manual/control/code-callcmd-final.png)

## call custom reporter {.tabset}

### Description

![](/images/fr/reference_manual/control/call-rep.png)  
 Appelle le bloc personnalisé nommé (nom de la fonction), éventuellement avec une liste de paramètres, et renvoie le résultat de l'appel. Normalement, ce résultat est affecté à une variable pour un traitement ultérieur.

Le bloc personnalisé appelé est défini dans la catégorie Mes blocs. S'il possède des paramètres d'entrée, ceux-ci peuvent lui être passés dans le bloc d'appel via la liste de paramètres. Même un paramètre unique doit être au format liste.

Le champ **function name** liste tous les blocs personnalisés définis lorsque la flèche vers le bas est sélectionnée.

### Exemple

Nous avons défini un bloc personnalisé appelé **concatenate**. Il est programmé pour prendre deux chaînes de caractères en entrée et en renvoyer une autre qui les place l'une après l'autre.  
 Nous allons l'exécuter à l'aide du bloc d'appel.

**concatenate** possède deux paramètres, nous utilisons donc la section de liste de paramètres du bloc d'appel pour les lui transmettre. Comme les paramètres doivent être au format liste, nous utilisons le bloc **list** de la catégorie Données pour les convertir en type liste.

L'image montre la définition de **concatenate**, son format d'utilisation et l'instruction d'appel avec le nom de la fonction sélectionné. Le résultat de l'appel est également affiché.

![](/images/fr/reference_manual/control/code-callrep-final.png)

## arg

![](/images/fr/reference_manual/control/arg.png)

Utile pour travailler avec des arguments optionnels. Renvoie l'argument donné ou defaultValue si l'argument n'a pas été fourni par l'appelant.
