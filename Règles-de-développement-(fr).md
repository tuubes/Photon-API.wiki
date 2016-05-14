# Règles de développement
## Le code
* Le code doit évidemment être clair et efficace. Ne cherchez pas non plus la micro-optimisation !
* Le code doit être documenté **en anglais**. Des traductions peuvent être proposées à part.
* Le code doit être indenté avec des tabulations (caractère `\t`), pas des espaces.
* Les retours à la ligne doivent être de type UNIX, c'est-à-dire le caractère `\n`
* Les fichiers doivent être encodés en UTF-8
* Le code peut et devrait utiliser les nouveautés des dernières version de Java (7 et 8), à condition que cela ne le rende pas moins clair ni trop peu performant.

### À propos des angles (pitch, yaw, etc.)
Pour simplifier les calculs des développeurs, tous les angles sont en **degrés**, sous forme de **float**. La conversion format mojang (unités de 1/256 tour de cercle) <-> degrés se fait dans les paquets réseaux. Toute l'API travaille avec des degrés.

## L'API
* L'API doit éviter d'inclure trop de bibliothèques externes.
* La mise à jour d'une bibliothèque externe utilisée par l'implémentation **ne doit pas** introduire d'incompatibilité avec l'API.

## L'implémentation
* L'implémentation peut utiliser autant de bibliothèques externes qu'elle le souhaite.

## Le Github
* Le dépôt github de Photon-API est divisé en plusieurs branches:
  * master: branche stable, contient généralement la dernière release
  * develop: branche de développement. Une fois que le développement d'une version est terminé, elle est envoyée dans la branche master.
  * d'autres branches, une par nouvelle fonctionnalité. Une fois qu'une fonctionnalité est terminée, elle est envoyée dans la branche develop. Le nom d'une branche est simplement le nom de la fonctionnalité. Par exemple, l'API de commande a été développée dans la branche `command-api`.