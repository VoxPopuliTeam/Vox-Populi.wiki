## A
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | AnyoneHasAnyNaturalWonder() |
| **bool** | AnyoneHasAnyReligion() | Has anyone founded a religion? |
| **bool** | AnyoneHasAnyWonder() |
| **bool** | AnyoneHasBelief(**BeliefType** iBeliefType) | Does anyone's majority religion contain the specified belief? |
| **bool** | AnyoneHasBuilding(**BuildingType** iBuildingType) |
| **bool** | AnyoneHasBuildingClass(**BuildingClassType** iBuildingClassType) |
| **bool** | AnyoneHasIdeology(**PolicyBranchType** iPolicyBranchType) | Contrary to the name, can be used to check for any policy branch. |
| **bool** | AnyoneHasNaturalWonder(**FeatureType** iFeatureType) | Contrary to the name, can also be used to check for regular features. |
| **bool** | AnyoneHasPantheon() |
| **bool** | AnyoneHasPolicy(**PolicyType** iPolicyType) |
| **bool** | AnyoneHasPolicyBranch(**PolicyBranchType** iPolicyBranchType) |
| **bool** | AnyoneHasProject(**ProjectType** iProjectType) |
| **bool** | AnyoneHasReachedEra(**EraType** iEraType) |
| **bool** | AnyoneHasReligion(**ReligionType** iReligionType) | Is the specified religion anyone's current religion? |
| **bool** | AnyoneHasTech(**TechType** iTechType) |
| **bool** | AnyoneHasTenet(**PolicyType** iPolicyType) | Contrary to the name, can be used to check for any policy. |
| **bool** | AnyoneHasUnit(**UnitType** iUnitType) |
| **bool** | AnyoneHasUnitClass(**UnitClassType** iUnitClassType) |
| **bool** | AnyoneHasWonder(**BuildingType** iBuildingType) | Contrary to the name, can be used to check for regular buildings. |
| **bool** | AnyoneIsInEra(**EraType** iEraType) |
## C
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | CreateGreatWork(**GreatWorkType** iGreatWorkType, **PlayerID** iOwningPlayer, **EraType** iEra, **string** sCreator | For iGreatWorkType, refer to the database table GreatWorks. Returns the index of the new great work. |
## E
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | EnhancePantheon(**PlayerID** iPlayer, **BeliefType** iBelief) | Adds a belief to the specified player's pantheon. If the player has already founded a religion, adds the belief to the religion instead. |
## G
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **PlayerID** | GetCivilizationPlayer(**CivilizationType** iCivilizationType) | Returns the player ID of the first player which is playing the specified civilization. |
| **int** | GetMinimumVassalTurns() | The minimum number of turns a player must remain a vassal. Related to the game speed. |
| **int** | GetMinimumVoluntaryVassalTurns() | The minimum number of turns a player must remain a voluntary vassal. Related to the game speed. |
| **int** | GetNumResourceTotalRequiredForUnit(**UnitType** iUnitType, **ResourceType** iResource) | What is the gross number of resources required for the unit type? Based on the database table Unit_ResourceQuantityTotals.
| **int** | GetNumTurnsBetweenVassals() | Number of turns before a player can become a vassal again after dissolving the previous vassalage. Related to the game speed. |
| **int** | GetSteamStat(**int** iSteamStat) | Returns stats related to Steam achievements. |
| **table** | GetTradeRoute(**int** iRouteIndex) | Returns a table of values related to the specified trade route index. Columns are: TradeConnectionType, Domain, FromCivilizationType, FromID, FromCityName, FromCity, ToCivilizationType, ToID, ToCityName, ToCity, FromGPT, ToGPT, ToFood, ToProduction, FromScience, ToScience, ToReligion, ToPressure, FromReligion, FromPressure, FromTourism, ToTourism, TurnsLeft, UnitID, IsRecalled, CircuitsCompleted, CircuitsToComplete, MovingForward. |
## I
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | IsAchievementUnlocked(**int** iAchievement) | Has the specified Steam achievement been unlocked? |
| **bool** | IsInSomeReligion(_opt_ **BeliefType** iBelief = -1, _opt_ *PlayerID* iPlayer = -1) | Has some religion already claimed this belief? |
| **bool** | IsResolutionPassed(**ResolutionType** iResolutionType, **int** iChoice) |
| **bool** | IsWorldWonderClass(**BuildingClassType**) | Checks if a building class has a MaxGlobalInstances defined. |
## R
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | ReloadGameDataDefines() | Causes the game to read from the database table GameDefines again. |
| **void** | ReloadCustomModOptions() | Causes the game to read from the database table CustomModOptions again. |