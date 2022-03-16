# Configuring Oh My Goat
There a basically 2 ways to configure the mod: via the config file or datapacks

## Config File
This file is located in the folder where you installed your minecraft instance under `./config` and should look similar to the following:
```toml
#Oh My Goat Common Config
[General]
	#Whether to add the goat horn to the pillager outpost chest loot.
	add_outpost_loot = true
	#Whether to show tooltips for various items.
	show_tooltips = true
["Goat Cheese Making"]
	#How long it takes to make cheese.
	#Range: 10 ~ 1200
	cheese_making_duration = 600
	#Minimum amount of goat cheese you will get from cheese making.
	#Range: 0 ~ 64
	min_goat_cheese = 1
	#Maximum amount of goat cheese you will get from cheese making.
	#Range: 0 ~ 64
	max_goat_cheese = 1
["Horned Helmets"]
	#Probability to hurt the attacker when wearing a horned helmet.
	#Range: 0.0 ~ 1.0
	hurt_attacker_probability = 0.15
	#Probability to lose your horns when hurt someone with your horns.
	#Range: 0.0 ~ 1.0
	horn_losing_probability = 0.01
	#Probability to drop the horns when losing them.
	#Range: 0.0 ~ 1.0
	drop_horns_probability = 0.85
```
When using [Configured](https://www.curseforge.com/minecraft/mc-mods/configured) (Forge Users) or [Mod Menu](https://www.curseforge.com/minecraft/mc-mods/modmenu) combined with [Cloth Config](https://www.curseforge.com/minecraft/mc-mods/cloth-config) (Fabric Users) you can also easily edit the configuration inside minecraft.

## Datapacks
First you must create a [Datapack](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack) and place it inside your world folder or use a mod like [Global Data- & Resourcepacks](https://www.curseforge.com/minecraft/mc-mods/drp-global-datapack).
After that you can edit or replace tags, recipes or loot tables from the mod (located [here](https://github.com/Affehund/OhMyGoat/src/main/resources/data/ohmygoat)).
### Example: 
If you want to add the goat horns and there functionality to another mod's helmet, you must create a file in your datapack under `./ohmygoat/tags/items` called `horned_helmets.json`, where you can add the new helmet:
```json
{
  "replace": false,
  "values": [
    "mod_id:my_modded_helmet"
  ]
}
```
