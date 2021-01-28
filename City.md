## A
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | AddMessage(**string** sMessage, _opt_ **PlayerID** iNotifyPlayer) |
## C
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | ChangeCityAutomatonWorkersChange(**int** iChange) | Change the change in the number of automaton workers in the city. |
| **void** | ChangeCityWorkingChange(**int** iChange) | Changes the change in plot working range due to local buildings in the city. |
| **void** | ChangeTourismRateModifier(**int** iChange) | Changes the tourism modifier for great works in the city. |
## G
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | GetBaseYieldRateFromGreatWorks(**YieldType** iYieldType) |
| **int** | GetBaseYieldRateFromLeague(**YieldType** iYieldType) |
| **int**, **bool** | GetBombardRange() | Returns both the range, and whether indirect fire is allowed. |
| **int** | GetBuildingConversionModifier(**BuildingType** iBuildingType) |
| **int** | GetBuildingGlobalConversionModifier(**BuildingType** iBuildingType) |
| **int** | GetBuyPlotDistance() | How far out this city may buy plots. |
| **int** | GetCityAutomatonWorkersChange() | What are the changes to the number of automaton workers in the city? Includes from the city, player, and team levels. |
| **int** | GetCityWorkingChange() | What is the change in plot working range due to local buildings? |
| **int** | GetCounterSpy() | Returns the ID of the counter spy in the city. If none exists, returns -1. |
| **int** | GetNumBuildingClass(**BuildingClassType** iBuildingClassType) | How many buildings belonging to building class type does the city have? |
| **int** | GetProcessProductionTurnsLeft() |
| **int** | GetTourismRateModifier() |
| **int** | GetWorkPlotDistance() | How far out this city may work plots. |
| **int** | GetYieldPerPopInEmpireTimes100(**YieldType** iYield) | Related to the database table Building_YieldChangesPerPopInEmpire. |
## H
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | HasAnyDomesticTradeRoute() |
| **bool** | HasAnyInternationalTradeRoute() |
| **bool** | HasAnyNaturalWonder() |
| **bool** | HasAnyReligion() |
| **bool** | HasAnyWonder() |
| **bool** | HasBelief(**BeliefType** iBeliefType) |
| **bool** | HasBuilding(**BuildingType** iBuildingType) |
| **bool** | HasBuildingClass(**BuildingClassType** iBuildingClassType) |
| **bool** | HasCounterSpy() |
| **bool** | HasDiplomat(**PlayerID** iPlayer) |
| **bool** | HasFeature(**FeatureType** iFeatureType) |
| **bool** | HasImprovement(**ImprovementType** iImprovementType) |
| **bool** | HasNaturalWonder(**FeatureType** iFeatureType) | Functionally the same as HasFeature. |
| **bool** | HasPlotType(**PlotType** iPlotType) |
| **bool** | HasReligion(**ReligionType** iReligionType) |
| **bool** | HasResource(**ResourceType** iResourceType) | Does any of the plots within the city's working range contain the resource? The player must be able to see the resource. This method does not count resources granted directly by buildings. |
| **bool** | HasSpecialist(**SpecialistType** iSpecialistType) |
| **bool** | HasSpecialistSlot(**SpecialistType** iSpecialistType) |
| **bool** | HasSpy(**PlayerType** iPlayer) |
| **bool** | HasTerrain(**TerrainType** iTerrainType) |
| **bool** | HasTradeRouteFrom(**City** pCity) |
| **bool** | HasTradeRouteFromAnyCity() |
| **bool** | HasTradeRouteTo(**City** pCity) |
| **bool** | HasTradeRouteToAnyCity() |
| **bool** | HasWonder(**BuildingType** iBuildingType) | Functionally the same as HasBuilding. |
| **bool** | HasWorkedFeature(**FeatureType** iFeatureType) |
| **bool** | HasWorkedImprovement(**ImprovementType** iImprovementType) |
| **bool** | HasWorkedPlotType(**PlotType** iPlotType) |
| **bool** | HasWorkedResource(**ResourceType** iResourceType) |
| **bool** | HasWorkedTerrain(**TerrainType** iTerrainType) |
## I
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | IsAddsFreshWater() | Does any of the local buildings in the city add fresh water to the addjacent plots? |
| **bool** | IsAdjacentToFeature(**FeatureTypes** iFeatureType) |
| **bool** | IsAdjacentToImprovement(**ImprovementType** iImprovementType) |
| **bool** | IsAdjacentToPlotType(**PlotType** iPlotType) |
| **bool** | IsAdjacentToResource(**ResourceType** iResourceType) |
| **bool** | IsAdjacentToTerrain(**TerrainType** iTerrainType) |
| **bool** | IsBlockadedTest() | Is the city being blockaded? |
| **bool** | IsCivilization(**CivilizationType** iCivilizationType) |
| **bool** | IsConnectedTo(**City** pCity) | Is the city connected to the other city via road, rail, or sea connections? |
| **bool** | IsConnectedToCapital() | Is the city connected to the capital via road, rail, or sea connections? |
| **bool** | IsHasBuildingClass(**BuildingClassType** iBuildingClassType) |
| **bool** | IsOnFeature(**FeatureType** iFeatureType) |
| **bool** | IsOnImprovement(**ImprovementType** iImprovementType) |
| **bool** | IsOnPlotType(**PlotType** iPlotType) |
| **bool** | IsOnResource(**ResourceType** iResourceType) |
| **bool** | IsOnTerrain(**TerrainType** iTerrainType) |
| **bool** | IsWithinDistanceOfFeature(**FeatureType** iFeatureType, **int** iDistance) |
| **bool** | IsWithinDistanceOfImprovement(**ImprovementType** iImprovementType, **int** iDistance) |
| **bool** | IsWithinDistanceOfPlotType(**PlotType** iPlotType, **int** iDistance) |
| **bool** | IsWithinDistanceOfResource(**ResourceType** iResourceType, **int** iDistance) |
| **bool** | IsWithinDistanceOfTerrain(**TerrainType** iTerrainType, **int** iDistance) |
## P
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | Purchase(**UnitType** iUnitType, **BuildingType** iBuildingType, **ProjectType** iProjectType, **YieldType** iYieldType) | City purchases the unit/building/project using gold/faith. Purchase must be valid. Yields will be deducted as normal. |
## S
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | SetNumFreeBuilding(**BuildingType** iBuildingType, **int** iCount) | The city will have a number of the specified free building. Free buildings cost no maintenance and resources. Note that this method will not change any real buildings if they already exist, you'll need to take care of that in your code. |