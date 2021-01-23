The Community Patch DLL adds many new Lua methods and hooks, which modders can use to change the game in new and exciting ways. This page documents all of such.

This wiki expects the user to have at least a basic understanding of the use of Lua in Civilization 5. The [Lua and UI Reference](http://modiki.civfanatics.com/index.php?title=Lua_and_UI_Reference_(Civ5)) section of the Civilization Modding Wiki hosted at CivFanatics is a good starting point for those who do not.

Special thanks WHoward, who laid the foundation for the Community Patch DLL by [creating](https://forums.civfanatics.com/threads/dll-lua-api-requests.527958/) many of the new Lua APIs listed here.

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