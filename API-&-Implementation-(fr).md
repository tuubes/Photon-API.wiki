# Structure du projet
Le projet Photon est divisé en deux grandes parties: une API publique, et une implémentation.

## API
L'API (Application Programming Interface) est un ensemble de fichiers Java, principalement des interfaces ou des classes abstraites, qui sont exposés publiquement et qui permettent d'intéragir avec l'implémentation.  
L'API définit des méthodes pour réaliser certaines actions, mais pas comment elles sont réalisées (ça, c'est l'implémentation). Pour développer des plugins, on utilise l'API.  
Une fois la première version stable sortie, l'API essaiera au maximum de rester compatible au fil des mises à jour.

## L'implémentation
L'implémentation de l'API définit le **contenu** des méthodes de l'API. L'implémentation doit définir **toutes** les méthodes de l'API. Elle peut en définir d'autres, mais elles ne seront pas utilisables par les développeurs de plugins.

## Règles de développement
### Le code
* Le code doit évidemment être clair et efficace. Ne cherchez pas non plus la micro-optimisation !
* Le code doit être documenté **en anglais**. Des traductions peuvent être proposées à part.
* Le code doit être indenté avec des tabulations (caractère `\t`), pas des espaces.
* Les retours à la ligne doivent être de type UNIX, c'est-à-dire le caractère `\n`
* Les fichiers doivent être encodés en UTF-8
* Le code peut et devrait utiliser les nouveautés des dernières version de Java (7 et 8), à condition que cela ne le rende pas moins clair ni trop peu performant.

#### À propos des angles (pitch, yaw, etc.)
Pour simplifier les calculs des développeurs, tous les angles sont en **degrés**, sous forme de **float**. La conversion format mojang (unités de 1/256 tour de cercle) <-> degrés se fait dans les paquets réseaux. Toute l'API travaille avec des degrés.

### L'API
* L'API doit éviter d'inclure trop de bibliothèques externes.
* La mise à jour d'une bibliothèque externe utilisée par l'implémentation **ne doit pas** introduire d'incompatibilité avec l'API.

### L'implémentation
* L'implémentation peut utiliser autant de bibliothèques externes qu'elle le souhaite.

### Le Github
* Le dépôt github de Photon-API est divisé en plusieurs branches:
  * master: branche stable, contient généralement la dernière release
  * develop: branche de développement. Une fois que le développement d'une version est terminé, elle est envoyée dans la branche master.
  * d'autres branches, une par nouvelle fonctionnalité. Une fois qu'une fonctionnalité est terminée, elle est envoyée dans la branche develop. Le nom d'une branche est simplement le nom de la fonctionnalité. Par exemple, l'API de commande a été développée dans la branche `command-api`.

## Numérotation de version
Le projet utilise la [gestion sémantique de version 2.0]([http://semver.org/lang/fr/).
Règles supplémentaires:
* L'implémentation doit utiliser les mêmes numéros de version *majeur* et *mineur* que la version implémentée de l'API.
* On incrémente le numéro de *correctif* lors de la mise à jour d'une bibliothèque (library) externe, si elle corrige un bug.
* La version de l'API n'indique pas directement la version de Minecraft qui est supportée. Ça, c'est indiqué dans la classe `org.mcphoton.Photon` et dans le `README.md`.
