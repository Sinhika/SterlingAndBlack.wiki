# Sterling and Black

This add-on introduces two Silver alloys, Sterling Steel and Black Silver.

## 1.16.3 and later
**IMPORTANT** : This addition requires SimpleCoreLib 1.16.3-2.0.0.5+, Fusion 1.16.3-2.7.0.0+, and also has a soft dependency on _Zot's Only Silver_. _Sterling & Black_ should work with any mod that provides silver ingots, as long as they are properly tagged as "forge:ingots/silver". However, the special silver-only enchantments are only available if _Zot's Only Silver_ is installed.

## 1.14.4 to 1.15.2

**IMPORTANT** : This addition requires Simple Ores 1.15.2-2.1.9.2+, and Fusion 1.15.2-2.5.12.1, and also has a soft dependency on _Zot's Only Silver_. _Sterling & Black_ should work with any mod that provides silver ingots, as long as they are properly tagged as "forge:ingots/silver". However, the special silver-only enchantments are only available if _Zot's Only Silver_ is installed.

Sinhika has ported Zot201's OnlySilver to 1.14.4 and later; it can be found at [Zot's Only Silver](https://www.curseforge.com/minecraft/mc-mods/zots-only-silver) on CurseForge.

## 1.7.10 
The good developer Zot201 has created a Simple Ores 2 plug-in that re-introduces the metal Silver, which was in Simple Ores 1 and removed in Simple Ores 2. Zot201 has extracted the code for Silver, made some updates, and returned Silver, from Silver ore to Silver armor to Silver bows, to Minecraft.

[OnlySilver: a lost ore from SimpleOres!](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/1291079-1-7-10-onlysilver-a-lost-ore-from-simpleores-ssp)

This plug-in introduces two Silver alloys, Sterling Steel and Black Silver.

**IMPORTANT** : This addition requires Simple Core API 1.0.3+, Simple Ores 1.5.2+, and Fusion 1.5.2+, and also has a soft dependency on Only Silver. While it should have a minimum requirement of Only Silver 1.6.6 (it uses the new API file and is 1.7.2), it is recommended to use the most recent version of Only Silver.

Sterling & Black has been recently re-written to work with any mod that provides silver ingots, as long as they are properly entered in the ore dictionary as "ingotSilver". It has been verified to work with Thermal Foundation's silver ingots. However, the special silver-only enchantments are only available if OnlySilver is installed.

With Zot's kind explanation of his code, Black Silver (not Sterling Steel) is effective versus werewolves from the "Mo' Creatures" mod, just as normal Silver. Anti-werewolf effectiveness is enabled by default, but you can toggle it off via the config file: see the "general" section:

    # Black Silver affects Mo'Creatures lycanthropes like silver, true or false [default: true]
    B:"Works on MoCreatures lycanthropes"=true

Sterling & Black recipes use metadata wildcards, so coal and charcoal are interchangeable. Also, in crafting recipes, "wood sticks" are the Ore Directory entry (following AleXndr's and Zot's standards), so wood sticks from mods that are registered will work with these recipes.

## Common Information

Sterling Steel is an alloy that is durable, and largely maintains silver's high enchantability. It appears similar to iron equipment, but with a blueish tint. It can be used to create a full set of tools and armor.
Sterling Steel is stronger than standard silver, with a much higher durability, and only a small loss in enchantability.

![Sterling Steel Items](https://raw.githubusercontent.com/Sinhika/SterlingAndBlack/1.15/images/inventory.png)

Black Silver is an alloy that is very strong, being slightly more powerful than its component Onyx, and a higher enchantability. It can be used to create a full set of tools and armor.

![Black Silver Items](https://raw.githubusercontent.com/Sinhika/SterlingAndBlack/1.15/images/BlackSilverStuff.png)

Enchantability for armor is slightly higher than for tools for Sterling Steel and Black Silver.

Further, alloying silver into Sterling Steel enhances its natural magic, and the armor is innately enchanted. Wearing the Sterling Steel helmet, chest plate, and leggings together grants the magical (potion) ability Speed 1, which gives a small boost to movement speed. Wearing the Sterling Steel chest plate, leggings, and boots together grants the ability Jump 1, which increases jump height by half a block. This allows you to scale wood and stone fences. (The particle effects from the potion effects can be decreased in the game's display settings.)

Black Silver armor is similarly retains natural magic. A full set of Black Silver armor grants the temporary enchantment of Dig Speed 1.

Sterling Steel is created in the Fusion Furnace. One iron ingot and one silver ingot are mixed. Black Silver is created in a similar fashion, mixing Silver ingots with Onyx gems. The catalyst for Black Silver is a bit more unusual, being the chunks created for Sterling Steel. The refined ingots of Sterling Steel cannot be used; the raw chunks are dissolved as nucleation points for the Black Silver, leeching a small amount of Iron for durability.

![Sterling Steel & Black Silver Fusion Recipes](https://raw.githubusercontent.com/Sinhika/SterlingAndBlack/1.15/images/SterlingSteelFusionRecipes.png)

Sterling Steel: Iron + Silver : (SC) Coal / Charoal (MC) Lapis Chunk (LC) Glowstone Dust

![Black Silver fusion recipes](https://raw.githubusercontent.com/Sinhika/SterlingAndBlack/1.15/images/BlackSilverFusionRecipe.png)
Black Silver: Silver + Onyx : (SC) Small Sterling Steel Chunk (MC) Medium Sterling Steel Chunk (LC) Large Sterling Steel Chunk

Chunks follow standard compounding recipes. It is best to always try to make large chunks. Large chunks are then smelted to produce ingots.

Ingots can also be crafted into a standard storage block. The storage blocks for Sterling Steel glow.

![Glowing block of Sterling Steel](https://raw.githubusercontent.com/Sinhika/SterlingAndBlack/1.15/images/glow.jpg)

In the image above, the block is the only light source. Note that the light is not bright enough to be useful against mob spawning, but is noticeable at night or underground.

Additionally, the Sterling Steel blocks can sparkle. There is a Boolean variable in the config file, in the "general" section:

        # Make Sterling Steel blocks sparkle, true or false? [default: false]
        B:"Make Me Sparkle"=false

Change the value from "false" to "true", and when you re-start your game, particles will appear around Sterling Steel storage blocks.


Sterling Steel can be used to create rails (not Black Silver), at a higher rate of return than plain iron (24 vs 16).
