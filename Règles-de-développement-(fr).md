# Règles de développement
## Le code
Le code doit respecter les règles suivantes :
* Le code est clair et efficace. Mais ne cherchez pas non plus la micro-optimisation !
* Le code peut et devrait utiliser les nouveautés des dernières version de Java (7 et 8), à condition que cela ne le rende pas moins clair ni trop peu performant.
* Le code respecte [les conventions de nommage de Java](http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html).
* Le code est correctement documenté **en anglais**. Des traductions peuvent être proposées à part. Dans la version de développement (pre-release), on peut s'abstenir de documenter les méthodes "évidentes" de type getter/setter.
* Le code est indenté avec des tabulations (caractère `\t`), pas des espaces.
* Les retours à la ligne sont de type UNIX, c'est-à-dire le caractère `\n`.
* Les fichiers sont encodés en UTF-8.
* La taille d'une ligne est de 110 colonnes maximum (pour le code comme pour les commentaires).
* Le code est correctement formaté : espaces au bons endroits, code bien indenté, imports organisés, etc.
* La javadoc est également formatée.
* Les accolades ouvrantes (caractère `{`) se trouvent sur la même ligne que la fonction ou la condition.

### À propos des angles (pitch, yaw, etc.)
Pour simplifier les calculs des développeurs, tous les angles sont en **degrés**, sous forme de **float**. La conversion format mojang (unités de 1/256 tour de cercle) <-> degrés se fait dans les paquets réseaux. Toute l'API travaille avec des degrés.

### À propos des nombres entiers dans les paquets
Pour simplifier l'API, et parce que les calculs entiers sont de toute façon faits avec des ints ou des longs, les variables entières sont de type **int**, même si on n'envoie qu'un short ou qu'un byte.

## L'API
* L'API doit éviter d'inclure trop de bibliothèques externes.
* La mise à jour d'une bibliothèque externe utilisée par l'implémentation **ne doit pas** introduire d'incompatibilité avec l'API.

## L'implémentation
* L'implémentation peut utiliser autant de bibliothèques externes qu'elle le souhaite.