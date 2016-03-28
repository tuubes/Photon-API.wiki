L'API est divisée en plusieurs parties, chacune dans son *package*.
Ce document présente ces différentes parties, dans l'ordre alphabétique.

# Block
Actions sur les blocs du jeu.
* `BlockRegistry`: permet d'ajouter des types de blocs au jeu
* `BlockType`: définit un type de bloc
* `BlockEntity`: entité (= objet avec des informations supplémentaires sur l'objet)

# Config
Gestion des configurations.
* `Configuration`: interface pour les configurations. Étend `java.util.Map`.
* `ConfigurationSpecification`: définit une spécification pour une configuration. On peut par exemple spécifier les valeurs qui doivent être présentes dans la configuration, leur type, etc. On peut ensuite corriger une configuration pour qu'elle soit conforme à la spécification, avec la méthode `Configuration.correct(ConfigurationSpecification)``
* `BaseConfiguration`: classe abstraite à partir de laquelle sont construites les autres configurations
* `TomlConfiguration`: une configuration qui peut être sauvegardée dans un fichier TOML. C'est le type de configuration recommandé.
* `JsonConfiguration`: une configuration qui peut être sauvegardée dans un fichier JSON.

# Entity
Actions sur les entités du jeu.
* `Entity`: classe abstraite pour toute entité (animal, monstre, joueur, objet plus ou moins animé)
* `EntityRegistry`: permet d'ajouter des types d'entités au jeu
* `EntityType`: définit un type d'entité

# Event
Gestion des évènements.
* `Event`: interface de base pour tout évènement
* `EventsManager`: permet d'enregistrer des EventHandler pour qu'ils soient prévenus de tel ou tel type d'évènement.

# Item
Actions sur les objets (items) et les inventaires du jeu.
* `Inventory`: interface de base pour tout inventaire. Un inventaire est un truc qui peut contenir des objets
* `ItemType`: définit un type d'objet
* `ItemRegistry`: permet d'ajouter des types d'objet au jeu
* `ItemStack`: un groupe d'objets

# Messaging
Gestion du chat du jeu.
* `ChatMessage`: classe abstraite pour tout message pouvant être écrit sur le chat
* `Color`: enum avec les couleurs utilisables dans le chat
* `TextChatMessage`: un message contenant du texte. C'est le type de message le plus utilisé.
* `ScoreChatMessage`: un message de score
* `Messageable`: interface pour les trucs auxquels on peut envoyer des messages

# Network
Gestion de la partie réseau.
* `Client`: un client de jeu connecté au serveur
* `ConnectionState`: enum avec les états possibles d'une connexion client/serveur
* `Packet`: définit un paquet dans le protocole du jeu
* `PacketRegistry`: permet d'ajouter des paquets
* `PacketService`: permet d'envoyer et de lire des paquets
* `ProtocolHelper`: classe utilitaire qui permet de traiter facilement certains types de données utilisés dans le protocole de Minecraft
* `ProtocolOutputStream`: un OutpuStream qui peut utiliser les types de données du protocole de Minecraft.

# Permissions
Gestion des permissions.
* `Permissible`: un truc qui peut avoir des permissions. **Attention:** cette classe sera très problablement supprimée dans une prochaine mise à jour. On utilisera plus des permissibles mais des simples `Object` ou `Identifiable`.
* `PermissionSetting`: définit un réglage d'une permission
* `PermissionsManager`: gère les permissions de chaque `Permissible` de Photon.

# Plugin
Bases de la gestion et de la création de plugins.
* `PluginsManager`: gère les plugins de Photon
* `Plugin`: interface de base pour tout plugin
* `JavaPlugin`: interface de base pour tout plugin java

# Server
* `BansManager`: gère les banissements
* `Server`: représente le serveur photon
* `WhitelistManager`: gère la liste blanche

# World
Actions sur les mondes du jeu.
* `Area`: une zone bien délimitée du jeu
* `BiomeRegistry`: permet d'ajouter des types de biomes au jeu
* `BiomeType`: définit un type de biome
* `Chunk`: un tronçon de 16x256x16 blocs (surface à la base de 16x16, 256 blocs de hauteur)
* `Location`: une position précise dans un monde
* `World`: représente un monde du jeu

## World.protection
Gestion de la protection des mondes.
* `QueryableBlockAccess`: permet de vérifier si on peut faire telle ou telle action
* `ReadOnlyBlockAccess`: un accès au monde en lecture seule. Seules les actions de lecture sont possibles, on ne peut rien modifier dans le monde.
* `UnlockedAreaAccess`: un accès illimité à une zone du monde.
* `WorldAccess`: un accès à un monde entier. Cet accès peut être restreint, ou pas. C'est à l'implémentation de cet interface d'en décider.
* `WorldAccessManager`: donne les accès aux mondes et aux zones du jeu.
