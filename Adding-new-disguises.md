To create a new disguise, simply open the disguise.cfg in your config folder. There should be some premade configs for vanilla mobs to help you out. We'll be breaking them down here.

# Disguise Format

    {
      "disguiseData":[
        {
          "itemData":{
            "itemName":"skull",
            "metadata":0
          },
          "entityClass":"net.minecraft.entity.monster.EntitySkeleton",
          "extraData":[
            {
              "type":0,
              "id":13,
              "value":0
            }
          ]
        }
      ]
    }

A basic disguise is broken into 3 sections: **itemData**, **entityClass**, and **extraData**.

## ItemData

The _itemData_ section is where you specify what item will be the disguise. There are only two fields in this section: **itemName** and **metadata**.

**itemName** is simply the name of the item. You can find an item's name by searching through the [Minecraft Wiki](http://minecraft.gamepedia.com/Minecraft_Wiki). By default, if you just put the item name, it will assume that it's a vanilla minecraft item. If you want to specify an item from a mod, put the mod id before the item name and separate it with a ":", such as "IC2:blockOreLead" or "TConstruct:SearedBrick".

**metadata** is where you specify the specific damage value for the disguise. If you want the item damage to be ignored, set metadata to -1.

## EntityClass

_EntityClass_ is simply where you specify which entity the disguise applies to.

## ExtraData

The _extraData_ section is the most complicated section to explain. The basic gist of the _extraData_ is to check an entity's datawatcher for specific values. An example of this is Skeletons and Wither Skeletons. Both mobs use the same entity class, but have a different value in their data watcher for id 13, 0 for regular skeletons and 1 for Wither Skeletons.

Each bit of extra data you add to the _extraData_ section is split into 3 parts: **type**, **id**, and **value**.

**Type** is where you specify what data type the **value** field is. Data watchers accept the following types:

| Type ID | Value Type |
| ------- | ---------- |
| 0       | Byte       |
| 1       | Short      |
| 2       | Integer    |
| 3       | Float      |
| 4       | String     |
| 5       | ItemStack  |
| 6       | BlockPos   |
| 7       | Rotations  |

**ID** is the integer ID for the value you're looking for in the data watcher. Side note, the id cannot be higher than 31.

**Value** is the value you're comparing the data watcher object to. If you set the type to 4 or above, you'll have to put your value in quotes, and if 5 or above you'll need to write it in a special format.

For _ItemStack_ data types, the format is the same as the **itemName** field from **itemData**. There one difference: the metadata is part of the item name. To specify metadata, you MUST include "minecraft:" or "modid:" and add the metadata at the end of name using ":" as a separator. For example, for a zombie skull you'd use "minecraft\:skull\:2".

For both _BlockPos_ and _Rotations_ data types, simply put the coordinates in quotes separated by ";". For example, for the coordinates (89, -200, 420), you'd use "89;-200;420", simple as that.