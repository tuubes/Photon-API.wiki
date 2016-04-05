Avant toute chose, sachez qu'il est **nécessaire** d'avoir les bases de la programmation Java pour pouvoir développer des plugins Photon. Il existe de très bon cours sur internet: sur [sur OpenClassroom](https://openclassrooms.com/courses/apprenez-a-programmer-en-java), [sur jmdoudoux.fr](http://www.jmdoudoux.fr/accueil_java.htm#dej), [sur developpez.net](http://java.developpez.com/cours/)

# Mise en place de l'environnement
Je vous recommande d'utiliser un IDE tel que NetBeans, Eclipse ou IntelliJ IDEA. Prenez celui que vous préférez !  
*la suite bientôt*

# Classe principale
Chaque plugin est définit par une classe qui implémente l'interface `Plugin`. Pour les plugins faits en Java, il est plus simple d'étendre la classe abstraite `JavaPlugin`:
```java
import org.mcphoton.plugin.JavaPlugin;

public class MonPlugin extends JavaPlugin {
    @Override
    public String name() {
        return "MonPlugin";//Définissez ici le nom de votre plugin
    }

    @Override
    public String author() {
        return "TheElectronWill";//Définissez ici le nom de l'auteur du plugin (votre nom)
    }

    @Override
    public String version() {
        return "1.0";//Définissez ici la version de votre plugin, sans "v" au début.
    }

    @Override
    public String dependancies() {
        return "";//Définissez ici les dépendances de votre plugin. Ici il n'y en a pas
    }

    @Override
    public void onLoad() {
        //La méthode onLoad() est appelée quand le plugin est chargé
        //Vous pouvez par exemple lire votre fichier de configuration ici (voir page du wiki sur les configurations)
    }

    @Override
    public void onUnload() {
        //La méthode onUnload() est appelée quand le plugin est déchargé
        //Vous pouvez par exemple sauvegarder votre configuration ici
    }

}
```
Et voilà ! Votre plugin est défini. Il n'y a pas besoin de définir un fichier plugin.yml, votre classe MonPlugin sera détectée toute seule par le serveur Photon.

