# Manuel de référence des blocs : Contrôle

Descriptions courtes et détaillées de tous les blocs de la catégorie **Contrôle** (*Control*).

---

## quand le programme démarre

### Description

![quand le programme démarre](images/when_started.png)

Les blocs situés sous ce chapeau s'exécutent au démarrage de la carte ou lorsque l'icône verte DÉMARRER est cliquée dans l'IDE.

---

## quand le bouton [A] est pressé

### Description

![quand le bouton A est pressé](images/when_button.png)

Les blocs situés sous ce chapeau s'exécutent lorsque le bouton spécifié (A, B ou A+B) est pressé.

---

## répéter indéfiniment

### Description

![répéter indéfiniment](images/forever.png)

Les blocs contenus dans ce bloc en C s'exécutent indéfiniment en boucle tant que le programme est actif.

---

## répéter [10] fois

### Description

![répéter 10 fois](images/repeat.png)

Les blocs contenus dans ce bloc en C s'exécutent le nombre de fois spécifié.

---

## attendre [1000] ms

### Description

![attendre 1000 ms](images/wait_ms.png)

Interrompt l'exécution du script pendant le nombre de millisecondes spécifié avant de continuer.

---

## si <condition> alors

### Description

![si alors](images/if.png)

Les blocs contenus dans ce bloc en C ne s'exécutent que si la condition donnée est évaluée à `vrai`.

---

## quand <condition>

### Description

![quand condition](images/when.png)

Les blocs situés sous ce chapeau s'exécutent de manière autonome dès que la condition spécifiée devient vraie.

---

## attendre jusqu'à <condition>

### Description

![attendre jusqu'à](images/wait_until.png)

Mets en pause l'exécution du script actuel jusqu'à ce que la condition spécifiée devienne vraie.

---

## retourner [valeur]

### Description

![retourner](images/return.png)

Arrête l'exécution de la fonction ou du script actuel et renvoie la valeur spécifiée au bloc appelant.

---

## quand je reçois le message [message]

### Description

![quand je reçois le message](images/when_broadcast.png)

Les blocs situés sous ce chapeau s'exécutent lorsqu'un message du nom spécifié est diffusé.

---

## envoyer le message [message] à tous

### Description

![envoyer le message à tous](images/broadcast.png)

Diffuse un message à tous les scripts du projet qui écoutent ce nom de message spécifique.

---

## remarque [note]

### Description

![remarque](images/comment.png)

Ce bloc n'a aucun effet sur l'exécution du programme. Il est utilisé pour ajouter des explications, des notes et de la documentation à l'intérieur des scripts.

---

## de [1] à [10]

### Description

![de 1 à 10](images/range.png)

Génère une plage de nombres de la valeur de départ à la valeur de fin. Utilisé comme contrôle de paramètre dans la boucle `pour`.

---

## pour [i] dans la plage de [1] à [10]

### Description

![pour i dans la plage](images/for.png)

Exécute les blocs contenus dans la boucle pour chaque valeur de la plage spécifiée. La variable d'itération prend successivement chaque valeur de la plage.

---

## répéter jusqu'à <condition>

### Description

![répéter jusqu'à](images/repeat_until.png)

Les blocs contenus dans la boucle s'exécutent en boucle tant que la condition donnée est fausse, et s'arrêtent dès qu'elle devient vraie.

---

## arrêter ce script

### Description

![arrêter ce script](images/stop_script.png)

Arrête immédiatement l'exécution du script dans lequel ce bloc est placé.

---

## arrêter les autres scripts

### Description

![arrêter les autres scripts](images/stop_other_scripts.png)

Arrête tous les autres scripts du projet actuellement en cours d'exécution, tout en laissant le script présent continuer son exécution.

---

## Avancé

---

## attendre [100] µs

### Description

![attendre 100 µs](images/wait_us.png)

Interrompt l'exécution du script pendant le nombre de microsecondes spécifié.

---

## dernier message reçu

### Description

![dernier message reçu](images/last_broadcast.png)

Renvoie le nom du dernier message diffusé et reçu.

---

## valeur de l'argument [nom]

### Description

![valeur de l'argument](images/arg_value.png)

Renvoie la valeur transmise à l'argument nommé spécifié au sein d'une fonction ou d'un bloc personnalisé.

---

## appeler la fonction [nom]

### Description

![appeler la fonction](images/call.png)

Exécute le bloc de commande personnalisé nommé avec les arguments fournis.

---

## résultat de l'appel [nom]

### Description

![résultat de l'appel](images/call_reporter.png)

Exécute le bloc rapporteur personnalisé nommé et renvoie la valeur de retour obtenue.