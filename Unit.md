## A
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | AddMessage(**string** sMessage, _opt_ **PlayerID** iNotifyPlayer) | If no player ID is specified, defaults to the owner of the unit. |
## C
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | CanCreateGreatWork(**Plot** pPlot) | Can this unit create a Great Work at the specified plot? |
| **bool** | CanCrossIce() |
| **bool** | CanCrossMountains() |
| **bool** | CanCrossOceans() |
| **bool** | CanPlunderTradeRoute(**Plot** pPlot) | Can this unit plunder a trade route while at the specified plot? |
| **bool** | CanUpgradeTo(**UnitType** iUpgradeUnitType, _opt_ **bool** bTestVisible = false) | If bTestVisible is set to true, then it only checks if the upgrade can show up in the UI. |
| **bool** | CanUpgradeInTerritory(_opt_ **bool** bTestVisible) | Can this unit upgrade to anything right now? If bTestVisible is set to true, then it only checks if the upgrade can show up in the UI. |
| **bool** | CreateGreatWork() |
## E
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | EndTrader() | The unit ends its trade route. |
| **bool** | ExtraFeatureDamage() | Does this unit take extra damage from features? Usually due to promotions. |
| **bool** | ExtraTerrainDamage() | Does this unit take extra damage from terrain? Usually due to promotions. |
## G
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **ImprovementType** | GetCombatBonusImprovement() | What is the improvement type which gives this unit a combat bonus? |
| **int** | GetExtraReconRange() | What is the extra range we can see invisible units? Usually due to promotions. |
| **int** | GetMonopolyAttackBonus() | What is the attack bonus due to the player having resource monopolies? |
| **int** | GetMonopolyDefenseBonus() | What is the defence bonus due to the player having resource monopolies? |
| **int** | GetNearbyImprovementBonusRange() | What is the maximum distance from the improvement where the unit still has a combat bonus? |
| **int** | GetNearbyImprovementCombatBonus() | How much combat bonus does this unit get when near a certain improvement? |
| **UnitCombatType** | GetUnitPromotionType() | Which combat class's promotion tree does this unit use? This can be different than the unit's actual combat class in CPDLL. |
| **int** | GetNumResourceTotalNeededToUpgrade(**ResourceType** iResource , _opt_ **UnitType** iUnitType) | What is the gross number of resources required before the unit can be upgraded to the specified unit type? If no unit type is specified, the method will determine based on the default upgrade unit type. Related to the database table Unit_ResourceQuantityTotals. |
| **int** | GetTradeRouteIndex() | Fetches the trade route index performed by this unit. Returns -1 if no valid value can be found. |
## H
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | HasPromotion(**PromotionType** iPromotionType) |
## I
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | IgnoreFeatureDamage() |
| **bool** | IgnoreTerrainDamage() |
| **bool** | IsAdjacentToFeature(**FeatureType** iFeatureType) |
| **bool** | IsAdjacentToImprovement(**ImprovementType** iImprovementType) |
| **bool** | IsAdjacentToPlotType(**PlotType** iPlotType) |
| **bool** | IsAdjacentToResource(**ResourceType** iResourceType) |
| **bool** | IsAdjacentToTerrain(**TerrainType** iTerrainType) |
| **bool** | IsCivilization(**CivilizationType** iCivilizationType) | Is this unit's owner the specified civilization type? |
| **bool** | IsWithinDistanceOfResource(**ResourceType** iResourceType, **int** iDistance)
| **bool** | IsFeatureHalfMove(**FeatureType** iFeatureType) |
| **bool** | IsFoundAbroad() | Can this unit start a city on a continent other than one with capital? |
| **bool** | IsHoveringUnit() |
| **bool** | IsOnFeature(**FeatureType** iFeatureType) |
| **bool** | IsOnImprovement(**ImprovementType** iImprovementType) |
| **bool** | IsOnPlotType(**PlotType** iPlotType) |
| **bool** | IsOnResource(**ResourceType** iResourceType) |
| **bool** | IsOnTerrain(**TerrainType** iTerrainType) |
| **bool** | IsRecalledTrader() |
| **bool** | IsTerrainHalfMove(**TerrainType** iTerrainType) |
| **bool** | IsUnit(**UnitType** iUnitType) |
| **bool** | IsUnitClass(**UnitClassType** iUnitClassType) |
| **bool** | IsWithinDistanceOfCity(**int** iDistance, **bool** bIsFriendly, **bool** bIsEnemy) | Boolean arguments tells method whether to include friendly and enemy cities. |
| **bool** | IsWithinDistanceOfFeature(**FeatureType** iFeatureType, **int** iDistance) |
| **bool** | IsWithinDistanceOfImprovement(**ImprovementType** iImprovementType, **int** iDistance) |
| **bool** | IsWithinDistanceOfPlotType(**PlotType** iPlotType, **int** iDistance) |
| **bool** | IsWithinDistanceOfTerrain(**TerrainType** iTerrainType, **int** iDistance) |
## P
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | PerAdjacentUnitCombatAttackMod() | What is the unit's attack bonus due to having adjacent unit combats? Related to UnitPromotions_CombatModPerAdjacentUnitCombat. |
| **int** | PerAdjacentUnitCombatDefenseMod() | What is the unit's defense bonus due to having adjacent unit combats? Related to UnitPromotions_CombatModPerAdjacentUnitCombat. |
| **int** | PerAdjacentUnitCombatModifier() | What is the unit's combat modifier bonus due to having adjacent unit combats? Related to UnitPromotions_CombatModPerAdjacentUnitCombat. |
## R
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | RebaseAt(**int** iPlotX, **int** iPlotY) | Rebases the unit if it is an air unit, and it is valid to rebase to the plot at the specified coordinates. |
| **void** | RecallTrader(**bool** bImmediate) | Stops this unit's trade route. |
## P
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | PlunderTradeRoute() | This unit attempts to plunders all trade routes at its current plot. Returns true if at least one trade route has been plundered. |
## S
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | SetActivityType(**int** iActivityType) | 0 = awake, 1 = hold, 2 = sleep, 3 = heal, 4 = guard, 5 = intercept, 6 = mission. |
| **void** | SetConversionStrength(**int** iStrength) | Set this unit's religious conversion strength. |
| **void** | SetReligion(**ReligionType** iReligion) | Set this unit's religion. |
| **void** | SetSpreadsLeft(**int** iSpreads) | Set the number of times this unit can spread religion. |
## U
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **Unit** | Upgrade(_opt_ **bool** bIsFree = false) | Upgrades the unit to the normal upgrade unit type. Does not check if this unit actually has a valid unit type to upgrade to, and also does not check if the player has enough gold. If bFree is false, it will attempt to deduct gold even if the player does not have enough. Returns the upgrade unit instance. |
| **Unit** | UpgradeTo(**UnitType** iUpgradeUnitType, _opt_ **bool** bIsFree = false) | Same as Upgrade, except the upgrade unit type can be specified. |