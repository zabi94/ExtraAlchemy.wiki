As many of you might have noticed, there is no way of modifing brewing recipes as of today (June 9, 2017).  
The majority of my feature requests for this mod were centered around recipe customization, so of course I delivered.

Upon running this mod succesfully for the first time, 2 config files for it will be generated:  
- extraalchemy.cfg  
- extra_alchemy_recipes.cfg

This last one is where the magic happens. In this file you can define your own custom recipes for ANY potions, be it vanilla, added by this mod or added by other mods!

The syntax is pretty simple, every potion is defined by some kind of identifier.  
For instance, the vanilla awkward potion is defined as `minecraft:awkward`.  
The same can be said for items and blocks: `minecraft:dirt` represents a block of dirt.  
In this file (and this is not the standard notation) you can reference a metadata value for an item or block with an optional comma followed by the metadata. For instance: `minecraft:dye,3` represents cocoa beans, the brown (color code 3) dye. So, in order to define a new recipe you might add a line at the bottom of this file that follows this pattern:  
BasePotionIdentifier & Ingredient[,metadata] = ResultPotionIdentifier

Some examples:
```
minecraft:awkward&minecraft:dye,3=minecraft:strong_healing
minecraft:awkward & minecraft:dye,3 = minecraft:strong_healing <-- spaces don't matter near '&' and '='
minecraft:awkward & minecraft:dirt = minecraft:strong_healing <-- metadata is optional. Defaults to 0
minecraft:awkward & minecraft:dirt = extraalchemy:effect.fuse_strong <-- mod potions are supported
```

To find all supported potion identifiers you can enable the `log_potion_types` in "extraalchemy.cfg" and check the game log, they will all be listed there!