**This type is no longer used:** the methods that used it were removed together with the war damage levels (use Player:GetWarDamageValue instead). The table below is kept for older mods.

The WarDamageLevelType pseudo-type is actually a regular integer. Pseudo-types do not exist in Lua, they only serve a documentation purpose on the wiki.

| Value | Type |
| --- | --- |
| -1 | NO_WAR_DAMAGE_LEVEL_VALUE |
| 0 | WAR_DAMAGE_LEVEL_NONE |
| 1 | WAR_DAMAGE_LEVEL_MINOR |
| 2 | WAR_DAMAGE_LEVEL_MAJOR |
| 3 | WAR_DAMAGE_LEVEL_SERIOUS |
| 4 | WAR_DAMAGE_LEVEL_CRIPPLED |