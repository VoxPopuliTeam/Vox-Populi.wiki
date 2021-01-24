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
| Hook | | BattleJoined(**PlayerID** iOwner, **UnitID/CityID** iUnitOrCity, **int** iRole, **bool** bIsCity) | A unit or city has joined a battle. For iRole, 0 = attacker, 1 = defender, 2 = interceptor. |
| Hook | | BattleStarted(**int** iType, **int** iPlotX, **int** iPlotY) | A battle has started. For iType, 0 = melee, 1 = ranged, 2 = air, 3 = sweep, 4 = paradrop, 5 = nuke. |
## C
| Category | Return | Event (parameters) | Description |
| --- | --- | --- | --- |
| TestAny | **bool** | CanAirliftFrom(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Sent when checking if a unit can airlift from a certain plot. iPlayer is the unit owner. Return true to enable airlifting from the plot. |
| TestAny | **bool** | CanAirliftTo(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Sent when checking if a unit can airlift to a certain plot. iPlayer is the unit owner. Return true to enable airlifting to the plot. |
| TestAll | **bool** | CanDoCommand(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iCommand, **int** iData1, **int** iData2, **int** iPlotX, **int** iPlotY, **bool** bTestVisible) | Sent when checking if a unit can perform a command. For iCommand, 0 = promotion, 1 = upgrade, 2 = automate, 3 = wake, 4 = cancel, 5 = cancel all, 6 = stop automation, 7 = delete, 8 = gift, 9 = hotkey. iData1 and iData2 changes depending on the type of command. Return false to disable the command. |
| TestAll | **bool** | CanHaveAnyUpgrade(**PlayerID** iUnitOwner, **UnitID** iUnit) | Checking if a unit can be upgraded. Same as UnitCanHaveAnyUpgrade. Return false to disable upgrading. |
| TestAll | **bool** | CanHavePromotion(**PlayerID** iUnitOwner, *UnitID** iUnit, **PromotionType** iPromotion) | Checking if a unit can have the specified promotion. Same as UnitCanHavePromotion. Return false to disable the promotion for the unit. |
| TestAll | **bool** | CanHaveUpgrade(**PlayerID** iUnitOwner, **UnitID** iUnit, **UnitClassType** iUnitClassType, **UnitType** iUnitType) | Checking if the unit can be upgraded to the specified unit class type and unit type. Same as UnitCanHaveUpgrade. Return false to disable. |
| TestAny | **bool** | CanLoadAt(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Sent to ascertain if a unit can be loaded at a certain plot. Load is a discontinued logic for loading units into transports, that may be enabled by mods in the future. Use CanRebaseTo instead. |
| TestAll | **bool** | CanMoveInto(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY, **bool** bAttack, **bool** bDeclareWar) | Sent to ascertain if a player's unit can move into a given plot. Return false to stop the unit from moving into the plot. VERY, VERY CPU INTENSIVE!!! |
| TestAll | **bool** | CannotParadropFrom(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Return true to prevent a unit from paradropping from a plot which is normally allowed. |
| TestAny | **bool** | CanParadropFrom(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Return true to allow a unit to paradrop from a plot which is normally not allowed. |
| TestAny | **bool** | CanRebaseInCity(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY) | Event when checking if a unit can rebase to a city. Return true to allow a unit to rebase to a city it normally cannot. |
| TestAny | **bool** | CanRebaseTo(**PlayerID** iUnitOwner, **UnitID** iUnit, **int** iPlotX, **int** iPlotY, **bool** bIsCity) | Event when checking if a unit can rebase to a plot. A more general version of CanRebaseInCity. Return true to allow a unit to rebase to a plot it normally cannot. |
| Hook | | CapitalChanged(**PlayerID* iPlayer, **CityID** iNewCapital, **CityID** iOldCapital) |
| Hook | | CircumnavigatedGlobe(**TeamID** iTeam) | Called when someone first circumnavigates the globe. |
| Hook | | CityBoughtPlot(**PlayerID** iCityOwner, **CityID** iCity, **int** iPlotX, **int** iPlotY, **bool** bGold,  **bool** bCulture) | Event sent when a city acquires a plot. Contrary to what the name suggests, includes both bought plots and plots acquired due to culture. |
| TestAll | **bool** | CityCanAcquirePlot(**PlayerID** iCityOwner, **CityID** iCity, **int** iPlotX, **int** iPlotY) | Event for checking if a city can acquire a plot, whether using gold or culture. Return false to make this plot unobtainable by the city. |