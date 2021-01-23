# Introduction
The Community Patch DLL adds many new Lua methods and hooks, which modders can use to change the game in new and exciting ways. This page documents all of such.

This wiki expects the user to have at least a basic understanding of the use of Lua in Civilization 5. The [Lua and UI Reference](http://modiki.civfanatics.com/index.php?title=Lua_and_UI_Reference_(Civ5)) section of the Civilization Modding Wiki hosted at CivFanatics is a good starting point for those who do not.

Special thanks WHoward, who laid the foundation for the Community Patch DLL by [creating](https://forums.civfanatics.com/threads/dll-lua-api-requests.527958/) many of the new Lua APIs listed here.

# Instance Methods
Methods will be listed in alphabetical order using the following format:

| Return | Method (arguments) | Description |
| --- | --- | --- |
| **type** | SomeMethod(**type** arg1, _opt_ **type** arg2, ...) | desc |

Where:

- **type** - Variable data type.
- **SomeMethod** - Method name.
- **arg** - Arguments.
- **opt** - If you see this in front of an argument, that argument is optional.
- **desc** - Short description on the method. Not present for every method, as most are self explanatory.



## Player

| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | AddMessage(**string** sMessage) |
| **bool** | CanAdoptIdeology(**PolicyBranchType** iIdeologyBranch) |
| **bool** | CanAdoptTenet(**PolicyType** iTenetPolicy, _opt_ **bool** bIgnoreCost) | Functionally the same as CanAdoptPolicy. |
| **void** | ChangeCityWorkingChange(**int** iChange) | Change how much change to the city working range the player has. |
| **void** | DismissNotification(**int** iIndex, **bool** bUserInvoked) |
| **void** | DoForceDefPact(**PlayerID** iOtherPlayer) |
| **void** | DoSwapGreatWorks(**YieldType** iFocusYield) |
| **void** | EspionageCreateSpy() |
| **void** | EspionagePromoteSpy(**int** iSpyIndex) |
| **void** | EspionageSetOutcome(**int** iSpyIndex, **int** iSpyResult, **bool** bAffectsDiplomacy) | Forces an outcome of an external espionage activity. For iSpyResult, 0 = Undetected, 1 = Detected, 2 = Identified, 3 = Killed, 4 = Eliminated. |
| **void** | EspionageSetPassive(**int** iSpyIndex, **bool** bPassive) | Passive spies will not attempt to rig elections or steal technology. |
| **table** | GetBeliefsInPantheon() | If the player has founded a religion, will return all beliefs from the religion instead. |
| **int** | GetBuyPlotDistance() |
| **int** | GetCityWorkingChange() | What is the player|level change to the city working range? |
| **int** | GetGreatDiplomatRateModifier() | Player|level change to the Great Diplomat rate due to Policies. |
| **int** | GetHappinessFromVassals() |
| **int** | GetJerk() | Returns the City State 'forced peace' duration if you attack a City State without provocation |
| **int** | GetJONSCulturePerTurnFromVassals() |
| **int** | GetLeagueCultureCityModifier() |
| **int** | GetMaxStockpile() |
| **int** | GetMilitaryAggressivePosture(**PlayerID** iOtherPlayer) | Returns a number between 0 and 4, a higher number means a more aggresive posture. |
| **int** | GetNumDenouncements() | How many players has the current player denounced? |
| **int** | GetNumDenouncementsofPlayer() | How many of the other players have denounced the current player? |
| **int** | GetPlayerMoveTroopsRequestCounter(**PlayerType** iOtherPlayer) | The number of turns remaining before the other player's request to move troops from its borders expires. |
| **int** | GetPolicyConversionModifier(**PolicyType** iPolicyType) | The religious conversion modifier due to the specified Policy. |
| **int** | GetPolicyGreatDiplomatRateModifier() |
| **table** | GetPotentialInternationalTradeRouteDestinationsFrom(**Unit** pUnit, **City** pCity) |
| **int** | GetScienceFromVassalTimes100() |
| **int** | GetScienceRateFromLeagueAid() |
| **int** | GetScienceRateFromMinorAllies() |
| **int** | GetScoreFromVassals() |
| **int** | GetSpecificBuildingType(**string** sBuildingClass) | Given a building class, get the player's specific building of that class. |
| **int** | GetSpecificUnitType(**string** sUnitClass) | Given a unit class, get the player's specific unit of that class. |
| **int** | GetVassalGoldMaintenance() |
| **int** | GetWorkPlotDistance() | Returns the plot working range player's cities.v
| **bool** | HasAnyDomesticTradeRoute() |
| **bool** | HasAnyHolyCity() |
| **bool** | HasAnyInternationalTradeRoute() |
| **bool** | HasAnyNaturalWonder() |
| **bool** | HasAnyReligion() |
| **bool** | HasAnyTradeRoute() |
| **bool** | HasAnyTradeRouteWith(**PlayerID** iPlayer) |
| **bool** | HasAnyWonder() |
| **bool** | HasBuilding(**BuildingType** iBuildingType) |
| **bool** | HasBuildingClass(**BuildingClassType** iBuildingClassType) |
| **bool** | HasBelief(**BeliefType** iBeliefType) |
| **bool** | HasCapturedHolyCity(**ReligionType** iReligionType) |
| **bool** | HasEmbassyWith(**PlayerID** iOtherPlayer) | Does this player has an embassy at the other player's capital? |
| **bool** | HasEnhancedReligion() | Is the player's majority religion enhanced? |
| **bool** | HasHolyCity(**ReligionType** iReligionType) |
| **bool** | HasIdeology(**PolicyBranchType** iPolicyBranchType) | Functionally the same as HasPolicyBranch. |
| **bool** | HasNaturalWonder(**FeatureType** iFeatureType) |
| **bool** | HasPantheon() |
| **bool** | HasPolicyBranch(**PolicyBranchType** iPolicyBranchType) |
| **bool** | HasProject(**ProjectType** iProjectType) |
| **bool** | HasReachedEra(**EraType** iEraType) |
| **bool** | HasReligion(**ReligionType** iReligionType) | Is the specified religion the player's majority religion? |
| **bool** | HasSpecialist(**SpecialistType** iSpecialistType) |
| **bool** | HasSpecialistSlot(**SpecialistType** iSpecialistType) |
| **bool** | HasTech(**TechType** iTechType) |
| **bool** | HasTenet(**PolicyType** iPolicyType) | Functionally the same as HasPolicy. |
| **bool** | HasTrait(**TraitType** iTraitType) |
| **bool** | HasUnit(**UnitType** iUnitType) |
| **bool** | HasUnitClass(**UnitClassType** iUnitClassType) |
| **bool** | HasWonder(**BuildingType** iBuildingType) | Functionally the same as HasBuilding. |
| **bool** | IsAtPeace() | Excludes Barbarians. |
| **bool** | IsAtPeaceAllMajors() |
| **bool** | IsAtPeaceAllMinors() | Excludes Barbarians. |
| **bool** | IsAtPeaceWith(**PlayerID** iPlayer) |
| **bool** | IsAtWar() | Excludes Barbarians. |
| **bool** | IsAtWarAnyMajor() |
| **bool** | IsAtWarAnyMinor() | Excludes Barbarians. |
| **bool** | IsAtWarWith(**PlayerID** iPlayer) |
| **bool** | IsCityNameValid(**string** sName, _opt_ **bool** bTestDestroyed) | Name is valid if no other city on the map has the exact same name. Set bTestDestroyed to true to include destroyed cities as well. |
| **bool** | IsCivilization(**CivilizationType** iCivilizationType) |
| **bool** | IsConnectedTo(**PlayerID** iPlayer) | Connected via road or rail. |
| **bool** | IsInEra(**EraType** iEraType) |
| **bool** | IsPlotConnectedToPlot(**Plot** pFromPlot, **Plot** pToPlot) | Connected via road, rail, or sea. |
| **bool** | IsTraitAnyBelief() | Does the player's civilization have a trait that allows it to pick beliefs, even if they are already in another religion? |
| **bool** | IsVassalageAcceptable(**PlayerID** iOtherPlayer) | Does the current player want to become the other player's voluntary vassal? If the current player is human, this will always return false. |
| **bool** | MoveRequestTooSoon(**PlayerID** iOtherPlayer) | Is it too soon for the current player to ask the other player to move its troops from the current player's borders? |
| **void** | SetPersonality(**int** iPersonality) | Set the city state player's personality. 0 = friendly, 1 = neutral, 2 = hostile, 3 = irrational. |

## Plot

| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | AddArchaeologicalRecord(**GreatWorkArtifactType** iArtifactClass, **EraType** iEra, **PlayerID** iPlayer1, _opt_ **PlayerID** iPlayer2) | For iArtifactClass, check the database table GreatWorkArtifactClasses. |
| **void** | AddMessage(**string** sMessage, _opt_ **PlayerID** iNotifyPlayer) |
| **void** | AddPopupMessage(**string** sMessage, _opt_ **float** fDelay, _opt_ **PlayerID** iNotifyPlayer) | Popup messages are texts which appear directly on the map. |
| **int** | GetIndex() |
| **PlayerID** | GetPlayerResponsibleForImprovement() | Returns the player who pays the maintenance for the improvement. |
| **PlayerID** | GetPlayerThatBuiltImprovement() |
| **PlayerID** | GetPlayerResponsibleForRoute() | Returns the player who pays the maintenance for the route. |
| **PlayerID** | GetPlayerThatClearedBarbCampHere() | Who is the last player who cleared a barbarian camp on this plot? Returns -1 if there is no player. |
| **int** | GetTurnDamage(**bool** bIgnoreTerrainDamage, **bool** bIgnoreFeatureDamage, **bool** bExtraTerrainDamage, **bool** bExtraFeatureDamage) |
| **int** | GetUnitLimit() | How many units can be stacked at this plot? |
| **bool** | HasImprovement(**ImprovementType** iImprovementType) |
| **bool** | HasPlotType(**PlotType** iPlotType) |
| **bool** | HasResource(**ResourceType** iResourceType) |
| **bool** | HasRoute(**RouteType** iRouteType) |
| **bool** | HasTerrain(**TerrainType** iTerrainType) |
| **bool** | IsAdjacentToFeature(**FeatureType** iFeatureType) |
| **bool** | IsAdjacentToIce() |
| **bool** | IsAdjacentToImprovement(**ImprovementType** iImprovementType) |
| **bool** | IsAdjacentToPlotType(**PlotType** iPlotType) |
| **bool** | IsAdjacentToResource(**ResourceType** iResourceType) |
| **bool** | IsAdjacentToTerrain(**TerrainType** iTerrainType) |
| **bool** | IsBlockaded(**PlayerID** iPlayer) | Is the plot blockaded by the specified player? |
| **bool** | IsCivilization(**CivilizationType** iCivilizationType) | Is the plot owner the specified civilization? |
| **bool** | IsFeatureAtoll() |
| **bool** | IsFeatureFallout() |
| **bool** | IsFeatureFloodPlains() |
| **bool** | IsFeatureForest() |
| **bool** | IsFeatureJungle() |
| **bool** | IsFeatureLake() |
| **bool** | IsFeatureIce() |
| **bool** | IsFeatureMarsh() |
| **bool** | IsFeatureOasis() |
| **bool** | IsFeatureRiver() |
| **bool** | IsFriendlyCityOrPassableImprovement(**Unit** pUnit, **bool** bCheckImprovement) | Can the owner of the unit pass through the plot using naval units? bCheckImprovement does nothing, it is only for backwards compatibility. |
| **bool** | IsImprovementEmbassy() | Used by the city state diplomacy mod. |
| **bool** | IsNaturalWonder() |
| **bool** | IsPlotHill() | Is the plot type PLOT_HILLS? |
| **bool** | IsPlotHills() | Is the plot type PLOT_HILLS? |
| **bool** | IsPlotLand() |
| **bool** | IsPlotMountain() | Is the plot type PLOT_MOUNTAIN? |
| **bool** | IsPlotMountains() | Is the plot type PLOT_MOUNTAIN? |
| **bool** | IsPlotOcean() |
| **bool** | IsRouteRailroad() |
| **bool** | IsRouteRoad() |
| **bool** | IsTerrainCoast() |
| **bool** | IsTerrainDesert() |
| **bool** | IsTerrainGrass() |
| **bool** | IsTerrainHill() | Is the TerrainType TERRAIN_HILL? |
| **bool** | IsTerrainHills() | Is the TerrainType TERRAIN_HILL? |
| **bool** | IsTerrainMountain() | Is the TerrainType TERRAIN_MOUNTAIN? |
| **bool** | IsTerrainMountains() | Is the TerrainType TERRAIN_MOUNTAIN? |
| **bool** | IsTerrainOcean() |
| **bool** | IsTerrainPlains() |
| **bool** | IsTerrainSnow() |
| **bool** | IsTerrainTundra() |
| **bool** | IsWithinDistanceOfFeature(**FeatureType** iFeatureType, **int** iDistance) |
| **bool** | IsWithinDistanceOfImprovement(**ImprovementType** iImprovementType, **int** iDistance) |
| **bool** | IsWithinDistanceOfPlotType(**PlotType** iPlotType, **int** iDistance) |
| **bool** | IsWithinDistanceOfResource(**ResourceType** iResourceType, **int** iDistance) |
| **bool** | IsWithinDistanceOfTerrain(**TerrainType** iTerrainType, **int** iDistance) |
| **bool** | HasAnyNaturalWonder() |
| **bool** | HasDig() | Does the plot have an artifact resource on it? |
| **bool** | HasFeature(**FeatureType** iFeatureType)
| **bool** | HasNaturalWonder(**FeatureType** iFeatureType)
| **void** | SetPlayerThatBuiltImprovement(**PlayerID** iPlayer) |
| **void** | SetPlayerResponsibleForImprovement(**PlayerID** iPlayer) | Set the specified player to pay for the maintenance for the improvement on the plot. |
| **void** | SetPlayerResponsibleForRoute(**PlayerID** iPlayer) | Set the specified player to pay for the maintenance for the route on the plot. |
| **void** | SetPlayerThatClearedBarbCampHere(**PlayerID** iPlayer) | The game will remember the specified player as the one who has cleared a barbarian camp on the plot, even if there was never a camp on the plot. This will remain until another player clears a camp on the plot. |