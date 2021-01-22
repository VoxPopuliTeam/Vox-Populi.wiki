# Introduction
The Community Patch DLL adds many new Lua methods and hooks, which modders can use to change the game in new and exciting ways.

# Lua Instance Methods
Simply referred as Lua methods in short. Methods are functions that belong to an object. Instance methods are invoked through a colon, as in `caller:SomeMethod(<args>)`, where caller is one of the following categories below.

A colon implictly passes the caller object as the first argument. That is, the former call is equivalent to this one: `caller.SomeMethod(caller, <args>)`.

## City

- **void** AddMessage(**string** sMessage, **int** iNotifyPlayer)
- **void** ChangeCityWorkingChange(**int** iChange)

    ChangeTourismRateModifier, void, iChange
    GetBaseYieldRateFromGreatWorks, int, iYield
    GetBaseYieldRateFromLeague, int, iYield
    GetBombardRange, int -- returns iRange, bIndirectFire
    GetBuildingConversionModifier, int, iBuildingType
    GetBuildingGlobalConversionModifier, int, iBuildingType
    GetBuyPlotDistance, int
    GetCityWorkingChange, int
    GetCounterSpy, int
    GetNumBuildingClass, int, iBuildingClassType
    GetProcessProductionTurnsLeft, int
    GetTourismRateModifier, int
    GetWorkPlotDistance, int
    HasAnyDomesticTradeRoute, bool
    HasAnyInternationalTradeRoute, bool
    HasAnyNaturalWonder, bool
    HasAnyReligion, bool
    HasAnyWonder, bool
    HasBelief, bool, iBeliefType
    HasBuilding, bool, iBuildingType
    HasBuildingClass, bool, iBuildingClassType
    HasCounterSpy, bool
    HasDiplomat, bool, iPlayer
    HasFeature, bool, iFeatureType
    HasImprovement, bool, iImprovementType
    HasNaturalWonder, bool, iFeatureType
    HasPlotType, bool, iPlotType
    HasReligion, bool, iReligionType
    HasResource, bool, iResourceType
    HasSpecialist, bool, iSpecialistType
    HasSpecialistSlot, bool, iSpecialistType
    HasSpy, bool, iPlayer
    HasTerrain, bool, iTerrainType
    HasTradeRouteFrom, bool, pCity
    HasTradeRouteFromAnyCity, bool
    HasTradeRouteTo, bool, pCity
    HasTradeRouteToAnyCity, bool
    HasWonder, bool, iBuildingType
    HasWorkedFeature, bool, iFeatureType
    HasWorkedImprovement, bool, iImprovementType
    HasWorkedPlotType, bool, iPlotType
    HasWorkedResource, bool, iResourceType
    HasWorkedTerrain, bool, iTerrainType
    IsAddsFreshWater, bool
    IsAdjacentToFeature, bool, iFeatureType
    IsAdjacentToImprovement, bool, iImprovementType
    IsAdjacentToPlotType, bool, iPlotType
    IsAdjacentToResource, bool, iResourceType
    IsAdjacentToTerrain, bool, iTerrainType
    IsCivilization, bool, iCivilizationType
    IsConnectedTo, bool, pCity
    IsConnectedToCapital, bool
    IsHasBuildingClass, bool, iBuildingClassType
    IsOnFeature, bool, iFeatureType
    IsOnImprovement, bool, iImprovementType
    IsOnPlotType, bool, iPlotType
    IsOnResource, bool, iResourceType
    IsOnTerrain, bool, iTerrainType
    IsWithinDistanceOfFeature, bool, iFeatureType, iDistance
    IsWithinDistanceOfImprovement, bool, iImprovementType, iDistance
    IsWithinDistanceOfPlotType, bool, iPlotType, iDistance
    IsWithinDistanceOfResource, bool, iResourceType, iDistance
    IsWithinDistanceOfTerrain, bool, iTerrainType, iDistance
    Purchase, void, iUnitType, iBuildingType, iProjectType, iYieldType
    SetNumFreeBuilding, void, iBuildingType, iCount