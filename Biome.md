> [!IMPORTANT] 
> As of SkArclight 1.1.0, this has been removed.     
> Skript handles this as of Skript 2.9+

Custom biomes will be registered and work alongside Skript's biomes.

# Format:
Biomes, same as on a Bukkit based server, follows the Minecraft namespace system.    
`mod_name:biome_name`    

# Examples:
```vb
set biome of block at player to tfc:rolling_hills

if biome of target block = tfc:inverted_badlands:
```