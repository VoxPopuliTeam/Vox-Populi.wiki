## A
| Category | Return | Event (parameters) | Description |
| --- | --- | --- | --- |
| Value | **TechType** | AiOverrideChooseNextTech(**PlayerID** iPlayer, **bool** bFreeTech) | Sent to allow Lua to override the AI's choice of tech. bFreeTech = true to override the choice of free tech. |
| TestAll | **bool** | AreaCanHaveAnyResource(**PlayerID** iPlayer, **AreaID** iArea) | Sent to ascertain if an area can have civ specific resources. Return false to prevent the area from having civ specific resources. |
## B
| Category | Return | Event (parameters) | Description |
| --- | --- | --- | --- |
| TestAll | **bool** | BarbariansCanFoundCamp(**int** iPlotX, **int** iPlotY) | Sent when checking if a plot is a valid location to create a barbarian camp. Return false to make the check invalid. |
| Hook | | BarbariansCampFounded(**int** iPlotX, **int** iPlotY) | A barbarian camp has been founded. |
| Hook | | BarbariansCampCleared(**int** iPlotX, **int** iPlotY) | A barbarian camp has been cleared. |
| TestAll | **bool** | BarbariansCampCanSpawnUnit(**int** iPlotX, **int** iPlotY) | Sent when checking if a barbarian camp can spawn units. Return false to prevent the camp at the plot from spawning units. |
| Value | **UnitType** | BarbariansCampGetSpawnUnit(**int** iPlotX, **int** iPlotY) | Called when determining what unit to spawn for a barbarian camp. Return a unit type ID to force a unit type to be spawned. |
| Hook | | BarbariansSpawnedUnit(**int** iPlotX, **int** iPlotY, **UnitType** iUnitType) | A barbarian camp has spawned a unit. |
| Value | **int** | BattleDamageDelta(**int** iRole, **int** iBaseDamage) | Sent when battle damage is being calculated. Allows the modder to increase or decrease the amount of damage dealt. For iRole, 0 = attacker, 1 = defender, 2 = interceptor. |
| Hook | | BattleFinished() |
| Hook | | BattleJoined(**PlayerID** iPlayer, **UnitID/CityID** iUnitOrCity, **int** iRole, **bool** bIsCity) | A unit or city has joined a battle. For iRole, 0 = attacker, 1 = defender, 2 = interceptor. |
| Hook | | BattleStarted(**int** iType, **int** iPlotX, **int** iPlotY) | A battle has started. For iType, 0 = melee, 1 = ranged, 2 = air, 3 = sweep, 4 = paradrop, 5 = nuke. |
## C
| Category | Return | Event (parameters) | Description |
| --- | --- | --- | --- |
| TestAny | **bool** | CanAirliftFrom(**PlayerID** iPlayer, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Sent when checking if a unit can airlift from a certain plot. iPlayer is the unit owner. Return true to enable airlifting from the plot. |
| TestAny | **bool** | CanAirliftTo(**PlayerID** iPlayer, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Sent when checking if a unit can airlift to a certain plot. iPlayer is the unit owner. Return true to enable airlifting to the plot. |
| TestAll | **bool** | CanDoCommand(**PlayerID** iPlayer, **UnitID** iUnit, **int** iCommand, **int** iData1, **int** iData2, **int** iPlotX, **int** iPlotY, **bool** bTestVisible) | Sent when checking if a unit can perform a command. For iCommand, 0 = promotion, 1 = upgrade, 2 = automate, 3 = wake, 4 = cancel, 5 = cancel all, 6 = stop automation, 7 = delete, 8 = gift, 9 = hotkey. iData1 and iData2 changes depending on the type of command. Return false to disable the command. |
| TestAll | **bool** | CanHaveAnyUpgrade(**PlayerID** iPlayer, **UnitID** iUnit) | Checking if a unit can be upgraded. Same as UnitCanHaveAnyUpgrade. Return false to disable upgrading. |
| TestAll | **bool** | CanHavePromotion(**PlayerID** iPlayer, *UnitID** iUnit, **PromotionType** iPromotion) | Checking if a unit can have the specified promotion. Same as UnitCanHavePromotion. Return false to disable the promotion for the unit. |
| TestAll | **bool** | CanHaveUpgrade(**PlayerID** iPlayer, **UnitID** iUnit, **UnitClassType** iUnitClassType, **UnitType** iUnitType) | Checking if the unit can be upgraded to the specified unit class type and unit type. Same as UnitCanHaveUpgrade. Return false to disable. |
| TestAny | **bool** | CanLoadAt(**PlayerID** iPlayer, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Sent to ascertain if a unit can be loaded at a certain plot. Load is a discontinued logic for loading units into transports, that may be enabled by mods in the future. Use CanRebaseTo instead. |
| TestAll | **bool** | CanMoveInto(**PlayerID** iPlayer, **UnitID** iUnit, **int** iPlotX, **int** iPlotY, **bool** bAttack, **bool**bDeclareWar) | Sent to ascertain if a unit can move into a given plot - VERY, VERY CPU INTENSIVE!!! |