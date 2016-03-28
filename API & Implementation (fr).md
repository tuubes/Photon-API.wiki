# Structure du projet
Le projet Photon est divisé en deux grandes parties: une API publique, et une implémentation.

## API
L'API (Application Programming Interface) est un ensemble de fichiers Java, principalement des interfaces ou des classes abstraites, qui sont exposés publiquement et qui permettent d'intéragir avec l'implémentation.  
L'API définit des méthodes pour réaliser certaines actions, mais pas comment elles sont réalisées (ça, c'est l'implémentation). Pour développer des plugins, on utilise l'API.  
Une fois la première version stable sortie, l'API essaiera au maximum de rester compatible au fil des mises à jour.

## L'implémentation
L'implémentation de l'API définit le **contenu** des méthodes de l'API. L'implémentation doit définir **toutes** les méthodes de l'API. Elle peut en définir d'autres, mais elles ne seront pas utilisables par les développeurs.

## Numérotation de version
Le projet utilise la [gestion sémantique de version 2.0]([http://semver.org/lang/fr/).
Règles supplémentaires:
* L'implémentation doit utiliser les mêmes numéros de version *majeur* et *mineur* que la version implémentée de l'API.
* On incrémente le numéro de *correctif* lorsqu'un bug et corrigé de façon rétro-compatible. Cela se fait **dans l'implémentation** et non dans l'API, donc l'API devrait toujours avoir un numéro de correctif égal à zéro.
* On incrémente le numéro de *correctif* lors de la mise à jour d'une bibliothèque (library) externe, si elle corrige un bug.
* La version de l'API n'indique pas directement la version de Minecraft qui est supportée. Il convient donc de l'indiquer sur le site du projet.
* Une mise à jour majeure de Minecraft crée d'importants changements, et donc incrémente généralement la version *majeure* de l'API.

## Règles de développement
* L'API doit être documentée **en anglais**. Des traductions peuvent être proposées à part.
* L'API doit éviter d'inclure des bibliothèques externes.
* L'implémentation peut utiliser autant de bibliothèques externes qu'elle le souhaite.
* La mise à jour d'une bibliothèque externe utilisée par l'implémentation **ne doit pas** introduire d'incompatibilité avec l'API.
