# Introduction
The Community Patch DLL adds many new Lua methods and hooks, which modders can use to change the game in new and exciting ways. This page documents all of such.

This wiki expects the user to have at least a basic understanding of the use of Lua in Civilization 5. The [Lua and UI Reference](http://modiki.civfanatics.com/index.php?title=Lua_and_UI_Reference_(Civ5)) section of the Civilization Modding Wiki hosted at CivFanatics is a good starting point for those who do not.

# Instance Methods
Methods will be listed in alphabetical order using the following format:

**type** SomeMethod(**type** arg1, _opt_ **type** arg2, ...) - `desc`

Where:

- **type** - Variable data type.
- **SomeMethod** - Method name.
- **arg** - Arguments.
- **opt** - If you see this in front of an argument, that argument is optional.
- **desc** - Short description on the method. Not present for every method, as most are self explanatory.

## City

- **void** AddMessage(**string** sMessage, _opt_ **PlayerID** iNotifyPlayer)
- **void** ChangeCityWorkingChange(**int** iChange) - `Changes the change in plot working range due to local buildings in the city.`
- **void** ChangeTourismRateModifier(**int** iChange) - `Changes the tourism modifier for great works in the city.`
- **int** GetBaseYieldRateFromGreatWorks(**YieldType** iYieldType)
- **int** GetBaseYieldRateFromLeague(**YieldType** iYieldType)
- **int**, **bool** GetBombardRange() - `Returns both the range, and whether indirect fire is allowed.`
- **int** GetBuildingConversionModifier(**BuildingType** iBuildingType)
- **int** GetBuildingGlobalConversionModifier(**BuildingType** iBuildingType)
- **int** GetBuyPlotDistance() - How far out this city may buy plots.
- **int** GetCityWorkingChange() - `What is the change in plot working range due to local buildings?`
- **int** GetCounterSpy() - `Returns the ID of the counter spy in the city. If none exists, returns -1.`
- **int** GetNumBuildingClass(**BuildingClassType** iBuildingClassType) - `How many buildings belonging to building class type does the city have?`
- **int** GetProcessProductionTurnsLeft()
- **int** GetTourismRateModifier()
- **int** GetWorkPlotDistance() - `How far out this city may work plots.`
- **bool** HasAnyDomesticTradeRoute()
- **bool** HasAnyInternationalTradeRoute()
- **bool** HasAnyNaturalWonder()
- **bool** HasAnyReligion()
- **bool** HasAnyWonder()
- **bool** HasBelief(**BeliefType** iBeliefType)
- **bool** HasBuilding(**BuildingType** iBuildingType)
- **bool** HasBuildingClass(**BuildingClassType** iBuildingClassType)
- **bool** HasCounterSpy()
- **bool** HasDiplomat(**PlayerID** iPlayer)
- **bool** HasFeature(**FeatureType** iFeatureType)
- **bool** HasImprovement(**ImprovementType** iImprovementType)
- **bool** HasNaturalWonder(**FeatureType** iFeatureType) - `Functionally the same as HasFeature.`
- **bool** HasPlotType(**PlotType** iPlotType)
- **bool** HasReligion(**ReligionType** iReligionType)
- **bool** HasResource(**ResourceType** iResourceType) - `Does any of the plots within the city's working range contain the resource? The player must be able to see the resource. This method does not count resources granted directly by buildings.`
- **bool** HasSpecialist(**SpecialistType** iSpecialistType)
- **bool** HasSpecialistSlot(**SpecialistType** iSpecialistType)
- **bool** HasSpy(**PlayerType** iPlayer)
- **bool** HasTerrain(**TerrainType** iTerrainType)
- **bool** HasTradeRouteFrom(**City** pCity)
- **bool** HasTradeRouteFromAnyCity()
- **bool** HasTradeRouteTo(**City** pCity)
- **bool** HasTradeRouteToAnyCity()
- **bool** HasWonder(**BuildingType** iBuildingType) - `Functionally the same as HasBuilding.`
- **bool** HasWorkedFeature(**FeatureType** iFeatureType)
- **bool** HasWorkedImprovement(**ImprovementType** iImprovementType)
- **bool** HasWorkedPlotType(**PlotType** iPlotType)
- **bool** HasWorkedResource(**ResourceType** iResourceType)
- **bool** HasWorkedTerrain(**TerrainType** iTerrainType)
- **bool** IsAddsFreshWater() - `Does any of the local buildings in the city add fresh water to the addjacent plots?`
- **bool** IsAdjacentToFeature(**FeatureTypes** iFeatureType)
- **bool** IsAdjacentToImprovement, bool, iImprovementType
- **bool** IsAdjacentToPlotType(**PlotType** iPlotType)
- **bool** IsAdjacentToResource(**ResourceType** iResourceType)
- **bool** IsAdjacentToTerrain(**TerrainType** iTerrainType)
- **bool** IsCivilization(**CivilizationType** iCivilizationType)
- **bool** IsConnectedTo(**City** pCity) - `Is the city connected to the other city via road, rail, or sea connections?`
- **bool** IsConnectedToCapital() - `Is the city connected to the capital via road, rail, or sea connections?`
- **bool** IsHasBuildingClass(**BuildingClassType** iBuildingClassType)
- **bool** IsOnFeature(**FeatureType** iFeatureType)
- **bool** IsOnImprovement(**ImprovementType** iImprovementType)
- **bool** IsOnPlotType(**PlotType** iPlotType)
- **bool** IsOnResource(**ResourceType** iResourceType)
- **bool** IsOnTerrain(**TerrainType** iTerrainType)
- **bool** IsWithinDistanceOfFeature(**FeatureType** iFeatureType, **int** iDistance)
- **bool** IsWithinDistanceOfImprovement(**ImprovementType** iImprovementType, **int** iDistance)
- **bool** IsWithinDistanceOfPlotType(**PlotType** iPlotType, **int** iDistance)
- **bool** IsWithinDistanceOfResource(**ResourceType** iResourceType, **int** iDistance)
- **bool** IsWithinDistanceOfTerrain(**TerrainType** iTerrainType, **int** iDistance)
- **void** Purchase(**UnitType** iUnitType, **BuildingType** iBuildingType, **ProjectType** iProjectType, **YieldType** iYieldType) - `City purchases the unit/building/project using gold/faith. Purchase must be valid. Yields will be deducted as normal.`
- **void** SetNumFreeBuilding(**BuildingType** iBuildingType, **int** iCount) - `The city will have a number of the specified free building. Free buildings cost no maintenance and resources. Note that this method will not change any real buildings if they already exist, you'll need to take care of that in your code.`

## Player
Work in progress.