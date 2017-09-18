Description du script d'exécution des test 
==========================================

Pour qu'INGInious puisse lancer les exercices, il faut lui fournir un script écrit en `bash` qui lui donnera les instructions sur comment compiler, exécuter et traiter les valeurs de retour des classes java.

Pas de panique, inutile d'avoir des connaissances en bash, nous vous avons écrit un template dans lequel il suffira de modifier une ou deux variables d'entête pour le faire fonctionner correctement, **pour peu que vous ayez respecté les conventions énoncées dans [la section qui leur est dédiée](https://github.com/UCL-INGI/LFSAB1401/wiki/Conventions-utilis%C3%A9es)**.

Ce template est le fichier `run` disponible **[ICI](https://github.com/UCL-INGI/LFSAB1401/blob/master/run)**. Il vous suffira de le télécharger (ou de le copier/coller), puis de le modifier sur votre ordinateur pour qu'il corresponde à vos tests.

Comment utiliser le template
============================

Pour faire en sorte que le template fonctionne avec vos tests, il suffit de modifier ces variables :

-   La variable `EXERCICE` qui contient un String avec le nom de la classe principale dans laquelle sont écrits les méthodes de tests et la méthode `main`. Si la classe principale s'appelle par exemple `ClasseInginious`, vous modifierez la valeur de la variable comme ceci :

    ~~~~ {.sourceCode .bash}
    EXERCICE="ClasseInginious"
    ~~~~

    C'est tout ce qu'il faut faire pour que le script puisse parser le fichier `ClasseInginiousVide`, le mettre dans un nouveau fichier `ClasseInginiousStu` qu'il aura créé et exécuter la méthode `main`, de la classe `ClasseInginious` contenant les tests. La variable `EXERCICE` est donc la seule variable qu'il faut modifier si vous faites un test classique (une seule sous-question, pas de classe `Corr`, pas de script custom à exécuter) et que vous avez respecté toutes les conventions.

-   La variable `CORR`, qu'il faut mettre à 1 si vous avez créé une classe `Corr` pour cet exercice, pour que le script la compile. Laissez cette variable à 0 si vous n'utilisez pas de classe `Corr`

-   La variable `EXECCUSTOM`, qu'il faut mettre à 1 si vous comptez exécuter un script custom écrit en `shell` avant de compiler le code de l'étudiant. Cela pourra s'avérer utile si vous voulez interdire l'utilisation d'une certaine méthode dans un exercices et que vous voulez rechercher dans le code de l'étudiant s'il n'y fait pas appel, avec un [`grep`](http://linuxcommand.org/man_pages/grep1.html), par exemple. Dans la plupart des cas, il suffit de laisser cette variable à zéro.

-   La variable `NEXERCICES`, qui contient le nombre de sous-questions auxquelles l'étudiant doit répondre dans une même tâche INGInious. Il est en général recommandé de laisser cette variable à 1 etde n'avoir qu'une seule sous-question dans votre exercice. Il est impératif d'appeler votre sous-question "`q1`" si vous voulez que le script fonctionne parfaitement. Nous évoquerons plus tard comment gérer le fait d'avoir plusieurs sous-questions dans une même tâche INGInious. 

