Due to Skript's use for entity types, and how Bukkit registers entity types from mods,     
this addon adds a custom syntax and type for modded entities. 
   
On load, all custom entities will be registered.
This also supports Minecraft entities as well.

# Format
The format follows the Minecraft namespace system     
`mod_name:entity_type_name`     

## Format Example
`tfc:turkey`     
`minecraft:sheep`

# Spawning
## Spawn Effect
Due to a custom type, this addon comes with it's own custom effect to spawn entities.    
`mod[ded] spawn [%-number% of] %modentitytype% [%directions% %locations%]`     
Basically the same as Skript's spawn effect, but with "mod[ded]" in front.

## Example usage:
```vb
mod spawn tfc:turkey above target block
mod spawn tfc:duck at player
mod spawn tfc:black_bear at location(1,100,1)
mod spawn minecraft:cow at player
```

# Getting
To get the type of a custom entity, we also have an expression:     
```
mod[ded] entity type of %entities% 
%entities%'[s] mod[ded] entity type
```

## Example Usage:
```vb
set {_type} to mod entity type of target entity

if mod entity type of target entity = tfc:turkey:
    kill target entity

if mod entity type of target entity = tfc:turkey, tfc:cow or minecraft:sheep:
    kill target entity
```