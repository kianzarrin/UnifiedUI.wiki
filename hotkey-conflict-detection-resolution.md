UUI tries to resolve or at least detect hot key conflicts between different mods. see [UUIHotkeys.cs](https://github.com/kianzarrin/UnifiedUI/blob/master/UnifiedUILib/Helpers/UUIHotkeys.cs)

# Definitions
### Activation hotkeys
activation hotkey enters/exits your tool/mod.

### In-mod hotkeys
these hotkeys only work when your tool/mod is activated. 

# Conflict resolution
[[In-mod hotkeys | hotkey-conflict-detection-resolution#in-mod-hotkeys]] take priority over [[Activation hotkeys | hotkey-conflict-detection-resolution#activation-hotkeys]].

This feature does not need UnifedUI mod. The stand alone library is enough.

# Conflict detection
if the [[Activation hotkeys | hotkey-conflict-detection-resolution#activation-hotkeys]] of two different mods collide (are the same), then it cannot be resolved. Instead such hotkey collisions are listed in UnifiedUI options menu (user must subscribe to mod to see the options) and can be modified in the same place. if such hotkey is pressed only the first (depending on the load order) mod is activated.