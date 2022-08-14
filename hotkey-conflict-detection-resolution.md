UUI tries to resolve or at least detect hot key conflicts between different mods. see https://github.com/kianzarrin/UnifiedUI/blob/master/UnifiedUILib/Helpers/UUIHotkeys.cs

# Definitions
### activation hotkeys
activation hotkey enters/exits your tool/mod.

### in-mod hotkeys
these hotkeys only work when your tool/mod is activated. 
These hotkeys take priority over activation hotkeys

# Conflict resolution
in-mod hotkeys take priority over activation hotkeys
This feature does not need UnifedUI mod. the stand alone library is enough.

# Conflict detection
if the activation hotkeys of two different mods is the same, then it cannot be resolved. Instead such hotkey collisions is listed in UnifiedUI options menu (user must subscribe to mod to see the options). if the hotkey is pressed only the first mod is activated.