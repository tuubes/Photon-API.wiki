Every type of block, item and entity is identified by a number called "ID". This page explains how it works.

# Blocks
In addition to an ID, each block has 4 bits of additional data called "metadata". This metadata is commonly used to create variants of blocks, with different directions or growth levels for instance.  

## Terminology
* **block id**: the simple block id, without the metadata.
* **block metadata**: the metadata, without the id.
* **block full id**: the block id + the metadata, grouped together like this:
```java
int fullId = id << 4 | (metadata & 15); // The 4 low bits define the metadata, the rest define the id.
```

# Items and stacks
Each stack of item has - among other things - 16 bits of data that define its damage (_the damage isn't part of the item's type but only of the stack!_) What's interesting is that damage can be used like the block's metadata: to create variants of items, with different colors for instance.  

Note: sometimes on the web, item's damage is referred to as "item's metadata".  
Help: You can find a description of the stack's format on [wiki.vg](http://wiki.vg/Slot_Data).

# Entities
In the protocol there are two big categories of entities: mobs and objects, which are spawned with two different packets: [SpawnObject](http://wiki.vg/Protocol#Spawn_Object) and [SpawnMob](http://wiki.vg/Protocol#Spawn_Mob).
It seems that objects and entities have distinct lists of IDs, which is problematic. It could be that the SpawnObject packet isn't needed at all and that "objects" can be spawned with SpawnMob. This has to be tested.  

Note: the IDs found on various websites, like [the minecraft wiki](http://minecraft.gamepedia.com/Minecraft_Wiki), seem to be those that are used by the SpawnMob packet.