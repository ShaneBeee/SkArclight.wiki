This addon dynamically adds ItemTypes for all modded items. 

# Format:
The format for the ItemTypes matches Minecraft's namespace system     
`mod_name:modded_item_name` 

Example (from TerraFirmaCraft):     
`tfc:wood/lumber/acacia`

These namespaces can be found in game, when hovering over an item (assuming advanced tooltips are shown)      
<img width="966" alt="Screenshot 2023-10-24 at 9 47 33 AM" src="https://github.com/ShaneBeee/SkArclight/assets/20008482/c0b8ea67-4f83-4b6a-9b7f-cb7d94d97b8d">


# Examples:
```vb
give player 1 of tfc:wood/lumber/acacia
give player tfc:wood/log/acacia of unbreaking 3

on right click:
	if type of player's tool = tfc:wood/log/acacia:
		cancel event
```