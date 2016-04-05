Souvent, vous avez besoin d'utiliser des fichiers de configuration dans vos plugins. L'API Photon permet de le faire très facilement.

# Utilisation basique
Pour utiliser un fichier de config, il faut d'abord créer un object de type `org.mcphoton.config.Configuration`. Vous avez deux possibilités:
* Une configuration au format [TOML](https://github.com/toml-lang/toml), simple à lire et à modifier par un humain. Pour utiliser ce format, créez un objet `TomlConfiguration`.
* Une configuration au format [JSON](http://json.org), très rigoureux et du coup plus compliqué à utiliser par un humain. Pour utiliser ce format, créez un objet `JSONConfiguration`.

Je recommande fortement le format TOML car il est plus facile à un humain de l'utiliser.
  
**Note:** Si vous avez développé des plugins Bukkit ou des mods Forge, vous avez peut-être l'habitude d'utiliser le format YAML. Photon ne supporte pas YAML car il a été jugé trop compliqué à utiliser correctement par les humains et par les ordinateurs.
  
**Note 2:** Si vous souhaitez créer une configuration en mémoire, vous pouvez choisir n'importe lequel des deux formats. Les données sont stockées exactement de la même façon dans la RAM, c'est juste au moment de la lecture ou de l'écriture des données sur le disque que le format choisit est appliqué.

**Note 3:** Quand vous éditez un fichier de configuration à la main, **utilisez l'encodage UTF-8** afin d'éviter tout problème avec les accents et les caractères spéciaux.

## Lire un fichier de configuration
Utilisez simplement la méthode `readFrom` de l'objet `Configuration` que vous avez créé:
```java
Configuration config = new TOMLConfiguration();//création de l'objet config
File fichier = new File("chemin/du/fichier.toml");
config.readFrom(fichier);//lecture du fichier. Ses données sont enregistrées dans l'objet config
```

## Ecrire un fichier de configuration
Utilisez la méthode `writeTo`:
```java
Configuration config = new TOMLConfiguration();//création de l'objet config
File fichier = new File("chemin/du/fichier.toml");
config.writeTo(fichier);//écriture du fichier. Les données de config sont écrites dans le fichier au format choisit
```

## Fichier de config par défaut
Chaque plugin se voit attribuer un dossier dans lequel se trouve un fichier config (au format TOML). Ce fichier a pour chemin: `dossierDuServeur/plugins/NomDuPlugin/config.toml`. Il est recommandé d'utiliser ce fichier pour stocker la configuration principale de votre plugin.  
Vous l'obtenir avec la méthode `configFile()` de votre plugin, qui renvoie un objet de type `File`.

## Exemple
```java
import org.mcphoton.plugin.JavaPlugin;
import org.mcphoton.config.TOMLConfiguration;
public class MonPlugin extends JavaPlugin {
    private final TomlConfiguration config = new TomlConfiguration();
    //sauté: méthodes name(), author(), etc.
    @Override
    public void onLoad() {
        config.readFrom(configFile());//lecture de la configuration
    }
    @Override
    public void onUnload() {
        config.writeTo(configFile());//écriture (sauvegarde) de la configuration
    }
}
```

# Utilisation avancée: correction automatique
L'API Photon propose aussi des fonctionnalités plus avancées, permettant de corriger automatiquement les valeurs d'une configuration. Les valeurs invalides écrites par l'utilisateur seront remplacées par des valeurs par défaut.
## Définir une spécification
Pour pouvoir corriger une configuration, il faut d'abord définir ce qui fait qu'une valeur de cette configuration est invalide, et par quoi la remplacer dans ce cas. Cela se fait via un objet `org.mcphoton.config.ConfigurationSpecification`, et ses méthodes `define`.
```java
ConfigurationSpecification spec = new ConfigurationSpecification(); //création d'une spécification
spec.defineBoolean("booléen", true);//Pour être valide, la valeur "booléen" doit être de type boolean. Sa valeur par défaut est true
spec.defineInt("nombre", 10, 0, 20);//Pour être valide, la valeur "nombre" être de type nombre, et sa valeur doit être comprise entre 0 et 20 inclus. Sa valeur par défaut est 10
```
Je vous encourage à lire la javadoc pour mieux comprendre, et pour avoir une liste exhaustive de toutes les méthodes `define`.

## Corriger la configuration
Maintenant que vous avez votre spécification, vous pouvez l'utiliser pour corriger automatiquement votre configuration, grâce à la méthode `correct(ConfigurationSpecification)` de votre config. Cette méthode renvoie le nombre de valeurs corrigées.
```java
int n = config.correct(spec);//corrige la configuration config, automatiquement.
```
La correction automatique a les effets suivants:
* Toute valeur qui est définie dans la spécification mais qui est invalide est remplacée par la valeur par défaut
* Toute valeur qui est définit dans la spécification mais qui n'existe pas dans la configuration y est ajoutée
* Toute valeur qui n'est pas définie dans la spécification mais qui existe dans la configuration y est supprimée