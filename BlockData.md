BlockData will work the same way as any other server and supports BlockData of custom blocks.    
For more info on BlockData in Skript, see [**Skript Docs**](https://docs.skriptlang.org/classes.html?search=#blockdata)

# Format:
BlockData, same as on a Bukkit based server, follows the Minecraft namespace system.    
`mod_name:modded_block_name[state=value;state=value]`    

# Examples:
```vb
set target block to tfc:wood/log/acacia[axis=y;natural=true]

set block data of target block to tfc:wood/log/acacia[axis=z]
```

# Visual Example:
<img width="966" alt="Screenshot 2023-10-24 at 9 51 48 AM" src="https://github.com/ShaneBeee/SkArclight/assets/20008482/7ebda9ea-dc71-4160-b65d-78f2aa52d468">
