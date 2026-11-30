## A
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | AddMessage(**string** sMessage) |
| **int** | AddNotificationName(**string** sNotificationName, **string** sMessage, **string** sSummary, **int** iPlotX, **int** iPlotY, **int** iGameDataIndex, _opt_ **int** iExtraGameData = -1) | Adds a notification to the list and returns its ID. |
## C
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | CalculateDefensivePactLimit() |  |
| **bool** | CanAdoptIdeology(**PolicyBranchType** iIdeologyBranch) | Always true unless disabled via Lua using the GameEvent PlayerCanAdoptTenet. |
| **bool** | CanAdoptTenet(**PolicyType** iTenetPolicy, _opt_ **bool** bIgnoreCost) | Functionally the same as CanAdoptPolicy. |
| **bool** | CanCreateFranchiseInCity(**City** pOrigin, **City** pDestination) | Can this player create a franchise at the destination city due to a trade route? |
| **bool** | CanLiberatePlayer(**PlayerID** iPlayer) |  |
| **bool** | CanMajorMarry(**PlayerID** iMajor) | Can the specified player perform a diplomatic marriage with this player? |
| **bool** | CanMoveSpyTo(**City** pCity, **int** spyID, _opt_ **bool** bAsDiplomat = false) |  |
| **bool** | CanRequestCoopWar(**PlayerID** iAlly, **PlayerID** iTarget) | Can the player request an ally to join a coop war against a target player? |
| **void** | ChangeContractTurns(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract, **int** iChange) | Method for JFDLC. |
| **void** | ChangeCityAutomatonWorkersChange(**int** iChange) | Change the change to the number of automaton workers at the player level. |
| **void** | ChangeCityWorkingChange(**int** iChange) | Change how much change to the city working range the player has. |
| **void** | ChangeGovernmentCooldown(**int** iChange) | Method for JFDLC. |
| **void** | ChangeGovernmentCooldownRate(**int** iChange) | Method for JFDLC. |
| **void** | ChangeInfluenceOnAllPlayers(**int** iInfluence, _opt_ **bool** bApplyModifier = true, _opt_ **bool** bModifyForGameSpeed = false) | Changes the cultural influence of the player on every other civilization. |
| **void** | ChangeInfluenceOnPlayer(**PlayerID** iOtherPlayer, **int** iInfluence, _opt_ **bool** bApplyModifier = true, _opt_ **bool** bModifyForGameSpeed = false) | Changes the cultural influence of the player on the specified player. |
| **void** | ChangeJONSCultureTimes100(**int** iChange) |  |
| **void** | ChangeOverflowResearch(**int** iOverflow) | Changes the overflow research, which is the leftover science after completing a technology. |
| **void** | ChangePiety(**int** iValue) | Method for JFDLC. |
| **void** | ChangePietyRate(**int** iValue) | Method for JFDLC. |
| **void** | ChangeReformCooldown(**int** iValue) | Method for JFDLC. |
| **void** | ChangeReformCooldownRate(**int** iValue) | Method for JFDLC. |
| **void** | ChangeSovereignty(**int** iValue) | Method for JFDLC. |
| **void** | ChangeUnitSupplyFromExpendedGreatPeople(**int** iChange) | Changes how much unit supply has been obtained by expending Great People |
| **void** | ChangeWarWeariness(**PlayerID** iPlayer, **int** iChange) |  |
| **int** | CountAggressiveMilitaryScore(**PlayerID** iOtherPlayer) |  |
| **int** | CountAllFeature(**FeatureType** iFeature) | Counts the number of plots with the specified feature within the player's territory. |
| **int** | CountAllImprovement(**ImprovementType** iImprovement, **bool** bOnlyCreated) | Counts the number of plots with the specified improvement within the player's territory. Can be toggled to count only the improvements created by this player. |
| **int** | CountAllPlotType(**PlotType** iPlot) | Counts the number of plots with the specified type within the player's territory. |
| **int** | CountAllResource(**ResourceType** iResource) | Counts the number of plots with the specified resource within the player's territory. |
| **int** | CountAllTerrain(**TerrainType** iTerrain) | Counts the number of plots with the specified terrain within the player's territory. |
| **int** | CountAllWorkedFeature(**FeatureType** iFeature) | Counts the number of worked plots with the specified feature within the player's territory. |
| **int** | CountAllWorkedImprovement(**ImprovementType** iImprovement) | Counts the number of plots with the specified improvement within the player's territory. |
| **int** | CountAllWorkedPlotType(**PlotType** iPlot) | Counts the number of worked plots with the specified type within the player's territory. |
| **int** | CountAllWorkedResource(**ResourceType** iResource) | Counts the number of worked plots with the specified resource within the player's territory. |
| **int** | CountAllWorkedTerrain(**TerrainType** iTerrain) | Counts the number of worked plots with the specified terrain within the player's territory. |
## D
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | DisbandContractUnits(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract) | Method for JFDLC. |
| **void** | DismissNotification(**int** iIndex, **bool** bUserInvoked) |
| **void** | DoCancelEventChoice(**EventChoiceType** iEventChoice) | Deactivates the specified event choice. |
| **void** | DoEventChoice(**EventChoiceType** iEventChoice, _opt_ **EventType** iParentEvent = -1) | Activates the specified event choice, whether or not the parent event is currently active. |
| **void** | DoForceDefPact(**PlayerID** iOtherPlayer) |
| **void** | DoInstantYield(**YieldType** iYieldType, **int** iYield, _opt_ **bool** bSuppress = false, _opt_ **CityID** iCity = -1) | Grants an instant yield to all of the player's cities. Yield amount scales with game speed, but not with era. Can be toggled to suppress the notification. A city can be specified so that only that city gets the yield. |
| **void** | DoMarriage(**PlayerID** iMajor) | Performs a diplomatic marriage between the specified civilization and this city state. Game will attempt to subtract the marriage cost from the civilization's treasury. |
| **void** | DoSetDisableAutomaticFaithPurchase(**bool** bValue) |  |
| **void** | DoStartEvent(**EventType** iEvent) | Activates the specified player event without checking for its prerequisites. |
| **void** | DoSwapGreatWorks(**YieldType** iFocusYield) | Triggers the AI routine to decide what Great Work swapping should take place (including placing Great Works up for swap from another player). |
| **void** | DoSwapGreatWorksHuman(**bool** bSwap) | Triggers the automatic routine for human players to decide Great Work locations. The argument is for whether to place Great Works up for swap from another player. |
## E
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | EndContract(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract) | Method for JFDLC. |
| **void** | EspionageCreateSpy(_opt_ **bool** bScaling = false) |  |
| **void** | EspionagePromoteSpy(**int** iSpyIndex) |
| **void** | EspionageSetPassive(**int** iSpyIndex, **bool** bPassive) | Passive spies will not attempt to rig elections or steal technology. |
## F
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | FindTechPathLength(**TechType** iTech) |  |
## G
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **table** | GetActiveCityEventChoices() | Returns a Lua table with information about the player's active city event choices. Columns are 'EventChoice', 'Duration', ParentEvent', 'CityX', 'CityY'. Does not include events with only one choice. |
| **table** | GetActivePlayerEventChoices() | Returns a Lua table with information about the player's active player event choices. Columns are 'EventChoice', 'Duration, 'ParentEvent'. Does not include events with only one choice. |
| **int** | GetArtsyGreatPersonRateModifier() | What is the bonus to Great Writer, Artist, and Musician rates (due to active league proposal)? |
| **int** | GetAveragePopulation100() |  |
| **int** | GetBaseBuildingMaintenance() | Returns the total gold maintenace cost for buildings, before modifiers. |
| **int** | GetBaseUnitMaintenance() | Returns the total cost of maintenance for units, after subtracting units which are maintenance free, but before discounts and the increase in cost due to elapsed turns. |
| **table** | GetBeliefsInPantheon() | Returns all the beliefs in the player's pantheon (can return more than one if the player has an enhanced pantheon). If the player has founded a religion, will return all beliefs from the religion instead. |
| **int** | GetBlastGAP(**UnitType** iUnit) |  |
| **int** | GetBlastTourism(**UnitType** iUnit) |  |
| **int** | GetBlastTourismTurns(**UnitType** iUnit) |  |
| **int** | GetBuildingTechEnhancedYields(**BuildingType** iBuilding, **YieldType** iYield) |  |
| **int** | GetBuyPlotDistance() |
| **int** | GetCapitalNeedModifier() |  |
| **int** | GetCityAutomatonWorkersChange() | What is the change to the number of automaton workers? Includes the player level only. |
| **int** | GetCityResourceBonus(**City** pOriginCity, **City** pDestCity, **bool** bOrigin) |  |
| **string** | GetCitySecurityTooltip(**City** pCity) |  |
| **City** | GetCityWithSpy(**int** iSpyIndex) |  |
| **int** | GetCityWorkingChange() | What is the player level change to the city working range? |
| **int** | GetCivilizationBuilding(**int** iBuildingClass) |  |
| **[MajorCivOpinionType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MajorCivOpinionType)** | GetCivOpinion(**PlayerID** iOtherPlayer) | What is this player's (controlled by AI) opinion towards the other player? |
| **int** | GetCombatBonusVsHigherPop() | Returns the combat bonus against civilizations with more population than the player, due to the player's civilization traits. |
| **int** | GetCombatExperienceTimes100() |  |
| **int** | GetCombinedChangeValue(**int** iCityID, **int** iR1, **int** iR2, **int** iR3, **int** iR4) |  |
| **int** | GetContractGoldMaintenance() | Method for JFDDLC. |
| **int** | GetContractTurnsRemaining(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract) | Method for JFDLC. |
| **int** | GetCultureBombBoost() |  |
| **int** | GetCulturePerTurnFromAnnexedMinors() |  |
| **int** | GetCurrency() | Method for JFDLC. |
| **string** | GetCurrencyName() | Method for JFDLC. |
| **int** | GetBonusHappinessFromLuxuriesFlat() | What is the total happiness due to luxuries before applying the population modifier? Includes happiness from global monopolies. |
| **int** | GetBonusHappinessFromLuxuriesFlatForUI() | What is the total happiness due to luxuries before applying the population modifier divided by the number of owned luxuries? Includes happiness from global monopolies. |
| **UnitClassType** | GetBullyUnit() | What unit class will this city state give to civilizations which bully it for units? |
| **int** | GetCachedValueOfPeaceWithHuman() | What is this AI controlled player willing to give or receive for peace with the active human player? |
| **CorporationType** | GetCorporation() | Returns the corporation founded by this player. |
| **int** | GetCorporationFoundedTurn() | Returns the turn when the player's current corporation was founded. |
| **string** | GetCurrentOfficeBenefit() | Returns a string describing the current benefits to cities with the player's corporation's office. |
| **table** | GetDiplomacyEvaluation() |  |
| **string** | GetDisabledTooltip(**EventChoiceType** iEventChoice) | Returns a string describing the reasons this player event choice is disabled. |
| **int** | GetDiscoverScience(**UnitType** iUnit) |  |
| **int** | GetDominationResistance(**PlayerID** iOtherPlayer) | What is this player's combat bonus towards the other player due that player's warmongering? |
| **int** | GetEconomicStrengthComparedToUs(**PlayerID** iPlayer) |  |
| **int** | GetEmpireHappinessFromCities() |  |
| **string** | GetEspionageValues(**CityEventType** iEvent, **int** iSpyIndex) |  |
| **int** | GetEventChoiceCooldown(**EventChoiceType** iEventChoice) | What is the minimum number of turns before this player have activate the specified event choice again? |
| **int** | GetEventCooldown(**EventType** iEvent) | What is the minimum number of turns before this player can have the specified event activate again? |
| **int** | GetEventHappiness() |  |
| **int** | GetExpensePerTurnFromVassalTaxes() | What is the amount this player is paying per turn to its master? |
| **int** | GetExplorePercent(**PlayerID** iMajor, **[MinorCivQuestType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MinorCivQuestType)** iMinorCivQuestType) | Returns the percent of plots required to be explored by the specified civilization for a city state quest. |
| **int** | GetExtraYieldWorldWonder(**BuildingType** iBuilding, **YieldType** iYield) | Checks if the specified building is a world wonder, then checks if the player has a bonus to world wonder yields for the specified yield type, then returns the bonus amount. Returns -1 if the instance is invalid. |
| **int** | GetFaithPerTurnFromAnnexedMinors() |  |
| **int** | GetFaithTimes100() |  |
| **int** | GetFractionOriginalCapitalsUnderControl(_opt_ **int** iCapitalCount = 0) | Divides the argument for the number of original capitals with the total number of civilizations, times 100. |
| **int** | GetFreeResourceFromPolicies(**ResourceType** iResource) |  |
| **int** | GetGAPFromCities() | Returns the golden age points per turn from cities. |
| **int** | GetGAPFromCitiesTimes100() |  |
| **int** | GetGAPFromReligion() | Returns the golden age points per turn due to religion. |
| **int** | GetGAPFromTraits() | Returns the golden age points per turn due to civilizaiton traits. |
| **int** | GetGoldenAgeProgressMeterTimes100() |  |
| **int** | GetGoldPerTurnFromAnnexedMinors() |  |
| **int** | GetGoldTimes100() |  |
| **int** | GetGreatDiplomatRateModifier() | Player level change to the Great Diplomat rate due to Policies. |
| **int** | GetGoldenAgeGreatDiplomatRateModifier() | What is the player's modifier to great diplomat rates during golden ages? |
| **int** | GetGoldenAgeGreatEngineerRateModifier() | What is the player's modifier to great engineer rates during golden ages? |
| **int** | GetGoldenAgeGreatMerchantRateModifier() | What is the player's modifier to great merchant rates during golden ages? |
| **int** | GetGoldenAgeGreatScientistRateModifier() | What is the player's modifier to great scientist rates during golden ages? |
| **int** | GetGoldenAgeModifier() | Returns the player's modifier to the golden age duration. This method was in the unmodded game, however in Commuunity Patch it now includes modifiers due to sources other than buildings and policies as well. |
| **int** | GetGoldPerTurnFromMinorCivs() | Returns the total amount of gold per turn obtained from city states. |
| **int** | GetGovernment() | Method for JFDLC. |
| **int** | GetGovernmentCooldown() | Method for JFDLC. |
| **int** | GetGovernmentCooldownRate() | Method for JFDLC. |
| **int** | GetGreatPersonRateModifier(**GreatPersonType** iGreatPerson) |  |
| **int** | GetHandicapHappiness() | What is the starting happiness for the player, adjusted for difficulty settings? |
| **int** | GetHappinessForGAP() |  |
| **int** | GetHappinessFromAnnexedMinors() |  |
| **int** | GetHappinessFromCitizenNeeds() | Returns the sum of local happiness from each of the player's cities. |
| **int** | GetHappinessFromImprovements() |  |
| **int** | GetHappinessFromMilitaryUnits() |  |
| **int** | GetHappinessFromResourceMonopolies() | Returns the total happiness from all global monoplies of the player. |
| **int** | GetHappinessFromVassals() |
| **int** | GetHappinessFromWarsWithMajors() |  |
| **int** | GetHappinessRatioRawPercent() |  |
| **int** | GetHighestWarWearinessPercent() |  |
| **int** | GetHighestWarWearinessPlayer() |  |
| **int** | GetHistoricEventTourism(**HistoricEventType** iHistoricEvent, _opt_ **int** iCity = -1) |  |
| **int** | GetImprovementBuilderCost(**BuildType** iBuild) | How many builder charges does the specified build cost? |
| **table** | GetImprovementOptions(**int** iX, **int** iY) |  |
| **int** | GetInfluenceOnTimes100(**PlayerID** iPlayer) |  |
| **int** | GetInfluenceTradeRouteGoldBonus(**PlayerID** iPlayer) | Returns the bonus to trade routes to the specified player due to the cultural influence the player has over the other player. |
| **string** | GetInstantYieldHistoryTooltip(**int** iNumTurns) | Generates a tooltip summarising the total amount of instant yields obtained by this player for the last specified number of turns. |
| **int** | GetInternalTradeRouteGoldBonus() | Returns the total bonus gold due to domestic trade routes. Bonus from policy. |
| **int** | GetInternationalTradeRouteCorporationModifier(**City** pOrigin, **City** pDestination, **bool** bOrigin) | Returns the modifier to the gold yields in the origin city due to a trade route between the two specified cities from a corporations owned by the origin player. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetInternationalTradeRouteCorporationModifierScience(**City** pOrigin, **City** pDestination, **bool** bOrigin) | Returns the modifier to the science yields in the origin city due to a trade route between the two specified cities from a corporations owned by the origin player. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetInternationalTradeRouteCulture(**City** pOrigin, **City** pDestination, **DomainType** iDomain, **bool** bOrigin) | Returns the culture yields from a this player's trade route between the two specified cities. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetInternationalTradeRouteFood(**City** pOrigin, **City** pDestination, **DomainType** iDomain, **bool** bOrigin) | Returns the food yields from this player's trade route between the two specified cities. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetInternationalTradeRouteProduction(**City** pOrigin, **City** pDestination, **DomainType** iDomain, **bool** bOrigin) | Returns the production yields from this player's trade route between the two specified cities. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetJerkTurnsRemaining(**TeamID** iTeam) |  |
| **int** | GetJONSCultureEverGeneratedTimes100() |  |
| **int** | GetJONSCultureTimes100() |  |
| **int** | GetLastTurnInfluenceOnTimes100(**PlayerID** iPlayer) |  |
| **int** | GetLastTurnLifetimeCultureTimes100() |  |
| **string** | GetLegislatureName() | Method for JFDLC. |
| **int** | GetLongestWarDuration() |  |
| **string** | GetMajorBullyAnnexDetails(**PlayerID** iMajor) |  |
| **int** | GetMajorBullyValue(**PlayerID** iMajor, _opt_ **bool** bForUnit = false) |  |
| **ReligionType** | GetMajorityReligion() | Which religion is the majority in the most number of this player's cities? |
| **int** | GetMarriageCost(**PlayerID** iMajor) | Returns the gold cost for the specified civilization to perform a diplomatic marriage with this city state. |
| **int** | GetMaxFranchises() | Returns the maximum number of franchises which the corporation founded by the player can have. |
| **int** | GetMaxStockpile() |
| **int** | GetMilitaryAirMight() | Returns the might of the player's air force. |
| **[AggressivePostureType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/AggressivePostureType)** | GetMilitaryAggressivePosture(**PlayerID** iOtherPlayer) | How aggressive is the specified AI player posturing its military units in relation to the player? |
| **int** | GetMilitaryLandMight() | Returns the might of the player's army. |
| **table** | GetMilitaryLog() |  |
| **int** | GetMilitaryMightForCS() |  |
| **int** | GetMilitarySeaMight() | Returns the might of the player's navy. |
| **int** | GetMilitaryStrengthComparedToUs(**PlayerID** iPlayer) |  |
| **int** | GetMinorCivCurrentGoldBonus(**PlayerID** iMajor) | What is the gold per turn the city state is granting to the specified civilization? |
| **int** | GetMinorCivCurrentScienceBonus(**PlayerID** iMajor) | What is the science per turn the city state is granting to the specified civilization? |
| **int** | GetMinorCivGoldBonus(**City** pOrigin, **City** pDestination, **DomainType** iDomain, **bool** bOrigin) | Returns the additional gold yields due to city state influence from this player's trade route between the two specified cities. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetMonopolyGreatPersonRateChange(**SpecialistType** iSpecialist) |  |
| **int** | GetMonopolyGreatPersonRateModifier(**SpecialistType** iSpecialist) | Does the player get a rate modifier for a specific great person due to having monopolies? Related to the database table Resource_MonopolyGreatPersonModifiers. |
| **int** | GetMonopolyPercent(**ResourceType** iResource) | Returns the number of copies of the resource type owned by the player, divided by the total number of copies on the map. |
| **int** | GetMyShareOfVassalTaxes() | Returns the gold per turn from vassal taxes, divided by the number of players in the player's team. |
| **int** | GetNavalCombatExperienceTimes100() |  |
| **bool** | GetNoUnhappinessExpansion() | Checks if the player has no happiness penalties due to having more cities. |
| **int** | GetNumActivePlayerContracts() | Method for JFDLC. |
| **int** | GetNumberofGlobalFranchises() | How many franchises does the corporation founded by this player have? |
| **int** | GetNumberofOffices() | How many offices does the corporation founded by this player have? |
| **int** | GetNumCitiesWithStateReligion(**ReligionType** iReligion) | Method for JFDLC. How many of the player's cities currently follow the state religion? If a religion is specified in the argument, instead returns the number of cities currently following the specified religion. |
| **int** | GetNumCitiesWithoutStateReligion(**ReligionType** iReligion) | Method for JFDLC. Returns the number of the player's cities not following the state religion. If a religion is specified in the argument, instead returns the number of the player's cities not following the specified religion. |
| **int** | GetNumCSAllies() |  |
| **int** | GetNumDenouncements() | How many players has the current player denounced? |
| **int** | GetNumDenouncementsOfPlayer() | How many of the other players have denounced the current player? |
| **int** | GetNumFollowerPrimaryReligion() |  |
| **string** | GetNumFranchisesTooltip() | Returns a tooltip describing the number of franchises the player's corporation has. |
| **int** | GetNumGlobalFollowerPrimaryReligion() |  |
| **int** | GetNumHistoricEvents() |  |
| **int** | GetNumInternalTradeRoutes() | How many domestic trade routes does this player currently have? |
| **int** | GetNumInternationalTradeRoutes() | How many international trade routes does this player currently have? |
| **int** | GetNumMilitaryAirUnits() |
| **int** | GetNumMilitaryLandUnits() |
| **int** | GetNumMilitarySeaUnits() |
| **int** | GetNumNationalWonders() | How many national wonders does this player currently have? |
| **int** | GetNumPoliciesPurchasedInBranch(**PolicyBranchType** iPolicyBranch) | How many policies of a policy branch type does this player have? |
| **int** | GetNumPolicyDifference(**PlayerID** iOtherPlayer) |  |
| **int** | GetNumPuppetCities() | How many puppeted cities does this player own? |
| **int** | GetNumResourceFromBuildings(**ResourceType** iIndex) |  |
| **int** | GetNumResourceUnimproved(**ResourceType** iIndex) |  |
| **int** | GetNumTimesAccomplishmentCompleted(**AccomplishmentType** iAccomplishment) |  |
| **int** | GetNumTurnsBorderPromise(**PlayerID** iOtherPlayer) | Returns the number of turns left before the other player's promise to stop buying tiles near this player's borders expires. |
| **int** | GetNumTurnsExpansionPromise(**PlayerID** iOtherPlayer) | Returns the number of turns left before the other player's promise to stop expanding near this player expires. |
| **int** | GetNumTurnsMilitaryPromise(**PlayerID** iOtherPlayer) | Returns the number of turns left before the other player's promise to move troops from this player's borders expires. |
| **int** | GetNumUnitsOfType(**UnitType** iUnitType, _opt_ **bool** bIncludeBeingTrained = false) | Calculates the number of units of a certain type for the player. Set bIncludeBeingTrained to include units being trained in cities. |
| **int** | GetNumUnitPromotions(**PromotionType** iPromotion) | How many of the player's units have the specified promotion? |
| **int** | GetNumUnitsToSupply() |  |
| **int** | GetNumWonders() | How many world wonders does this player currently have? |
| **Plot** | GetOriginalCapitalPlot() | Gets the plot of the player's original capital. |
| **int** | GetOriginalReligionCreatedByPlayer() |  |
| **int** | GetOverflowResearchTimes100() |  |
| **int** | GetOwnedReligion() |  |
| **bool** | GetPeaceBlockedTurns(**TeamID** iTeam) |  |
| **PlayerID** | GetPermanentAlly() | Who is the permanent ally of this city state (due to a sphere of influence), if any? |
| **table** | GetPersona() |  |
| **int** | GetPiety() | Method for JFDLC. |
| **int** | GetPietyRate() | Method for JFDLC. |
| **int** | GetPlayerToLiberate(**City** pCity) |  |
| **string** | GetPledgeProtectionInvalidReason(**PlayerID** iMajor) | Returns a tooltip describing the reasons the specified civilization cannot pledge to protect this city state. |
| **int** | GetPlotValueCity(**int** iCityID, **int** iPlotX, **int** iPlotY, **bool** bAdd) |  |
| **int** | GetPolicyConversionModifier(**PolicyType** iPolicyType) | The religious conversion modifier due to the specified Policy. |
| **int** | GetPolicyGreatDiplomatRateModifier() | What is the bonus to Great Diplomat rates due to policies? |
| **int** | GetPoliticLeader() | Method for JFDLC. |
| **string** | GetPoliticLeaderKey() | Method for JFDLC. |
| **int** | GetPoliticPercent(**int** iFaction) | Method for JFDLC. |
| **table** | GetPotentialInternationalTradeRouteDestinationsFrom(**Unit** pUnit, **City** pCity) | Returns a table with all potential international trade route destinations the player can make from the specified city, with the specified unit being the trade unit. |
| **int** | GetProsperityScore() | Method for JFDLC. |
| **int** | GetPuppetYieldPenalty(**YieldType** iYield) |  |
| **int** | GetQuestData3(**PlayerID** iPlayer, **MinorCivQuestType** iType) |  |
| **int** | GetQuestRewardModifier(**PlayerID** iPlayer) |  |
| **string** | GetQuestSpyMissionString(**PlayerID** iPlayer, **MinorCivQuestType** iType) |  |
| **void** | GetRandomIntrigue(**City** pCity, **int** iSpy) | Triggers the game to check if a spy should uncover any intrigue, then passes it to the player. |
| **string** | GetReasonActionDisabled(**int** iUnitID, **string** sActionType) |  |
| **table** | GetRecentCityEventChoices() | Returns a Lua table with information about the player's active city event choices. Columns are 'EventChoice', 'Duration, 'ParentEvent'. Includes events with only one choice. |
| **table** | GetRecentPlayerEventChoices() | Returns a Lua table with information about the player's active player event choices. Columns are 'EventChoice', 'Duration, 'ParentEvent'. Includes events with only one choice. |
| **int** | GetReformationFollowerReduction() |  |
| **int** | GetReformCooldown() | Method for JFDLC. |
| **int** | GetReformCooldownRate() | Method for JFDLC. |
| **int** | GetResearchProgressTimes100(**TechType** iTech) |  |
| **int** | GetResourceFromCSAlliances(**ResourceType** iResource) |  |
| **int** | GetResourceModFromReligion(**ResourceType** iIndex) |  |
| **int** | GetResourceQuantityModifierFromTraits(**ResourceType** iResource) |  |
| **int** | GetResourcesFromCorporation(**ResourceType** iResource) |  |
| **int** | GetResourcesFromFranchises(**ResourceType** iResource) |  |
| **int** | GetResourcesFromGP(**ResourceType** iResource) |  |
| **int** | GetResourcesMisc(**ResourceType** iResource) | Returns the number of copies of the specified resource the player is getting from other sources. Other sources include everything except for resources from improved tiles, buildings (except due to number of corporation franchises), and imports. |
| **bool** | GetResourceMonopolyPlayer(**ResourceType** iResource) | Checks if the player has a global monopoly of the specified resource type. Deprecated, use HasGlobalMonopoly. |
| **int** | GetResponsibleForImprovementCount(**ImprovementType** iImprovement) |  |
| **int** | GetResponsibleForRouteCount(**RouteType** iRoute) |  |
| **int** | GetRestingPointChange(**PlayerID** iPlayer) |  |
| **string** | GetRewardString(**PlayerID** iMajor, **[MinorCivQuestType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MinorCivQuestType)** iMinorCivQuestType) iMinorCivQuestType) | Returns a string for the reward to the specified player when completing the specified quest type for the city state. |
| **string** | GetScaledEventChoiceValue(**EventChoiceType** iEventChoice, **bool** bYieldsOnly) | Generates a tooltip describing the yields from this event choice, after scaling with era. Can be toggled to display only the yields without any additional text. |
| **int** | GetScalingNationalPopulationRequired(**BuildingType** iBuilding) |  |
| **int** | GetSciencePerTurnFromAnnexedMinors() |  |
| **int** | GetSciencePerTurnFromMinorCivs() | Returns the total amount of science per turn obtained from city states. |
| **int** | GetSciencePerTurnFromPassiveSpyBonusesTimes100() |  |
| **int** | GetScienceRateFromMinorAllies() |
| **int** | GetScienceyGreatPersonRateModifier() | What is the bonus to Great Scientist, Engineer, and Merchant rates (due to active league proposal)? |
| **int** | GetScoreFromMilitarySize() | Returns this player's score from its military size. The more cities the player has, the larger the required military size to achieve the same score. |
| **int** | GetScoreFromMinorAllies() | Returns this player's score from city state alliances (not friendships). |
| **int** | GetScoreFromVassals() |
| **int** | GetSovereignty() | Method for JFDLC. |
| **int** | GetSpecialistValueCity(**int** iCityID, **int** iSpecialist, **bool** bAdd) |  |
| **int** | GetSpecificBuildingType(**string** sBuildingClass) | Given a building class, get the player's specific building of that class. |
| **int** | GetSpecificUnitType(**string** sUnitClass, _opt_ **bool** bCivOverrideOnly = false) | Given a unit class, get the player's specific unit of that class. |
| **int** | GetSpyIdentificationChance(**int** iBaseChance) |  |
| **int** | GetSpyKillChance(**int** iBaseChance) |  |
| **string** | GetSpyMissionTooltip(**City** pCity, **int** iSpyIndex) |  |
| **int** | GetSpyPoints(**bool** bTotal) |  |
| **int** | GetStateReligion() | Method for JFDLC. What is this player's current state religion? |
| **int** | GetStrategicResourceMod() |  |
| **string** | GetTargetCityString(**PlayerID** iMajor, **[MinorCivQuestType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MinorCivQuestType)** iMinorCivQuestType) iMinorCivQuestType) | Returns the string for the city name of the specified quest's target. |
| **int** | GetTechNeedModifier() |  |
| **int** | GetTechsToFreePolicy() | How many more technologies does the player need to research before getting a free policy due to a civilization trait which grants free policies per number of technology. |
| **string** | GetTotalCulturePerTurnTooltip() |  |
| **int** | GetTotalFaithPerTurnTimes100() |  |
| **int** | GetTotalJONSCulturePerTurnTimes100() |  |
| **int** | GetTotalValueToMe(**Deal** pDeal) | What is the value of the specified deal to this AI controlled player? |
| **int** | GetTotalValueToMeNormal(**Deal** pDeal) | What is the value of the specified deal to this AI controlled player? If trade between this player and the current active player is sanctioned, returns -99999. |
| **int** | GetTourismPenalty() | Returns the penalty to tourism due to the number of non-puppet cities owned. |
| **int** | GetTourismPerTurnIncludingInstantTimes100(**PlayerID** iPlayer) |  |
| **int** | GetTradeBuildingModifier() |  |
| **int** | GetTradeConnectionDiplomatModifierTimes100(**City** pOriginCity, **City** pDestCity, **DomainType** iDomain) |  |
| **int** | GetTradeConnectionDistance(**City** pOrigin, **City** pDestination, **DomainType** iDomain) | Returns the distance of the trade route owned by this player between the two specified cities. |
| **int** | GetTradeConnectionDistanceValueModifierTimes100(**City** pOrigin, **City** pDestination, **DomainType** iDomain) | Returns the modifier to the trade yields of the trade route owned by this player between the two specified cities, due to the distance. |
| **int** | GetTradeConnectionOpenBordersModifierTimes100(**City** pOrigin, **City** pDestination, **bool** bOrigin) | Returns the modifier to the trade yields of a trade route between the two specified cities due to open borders. If bOrigin is true, returns the modifier for the owner of the origin city, and if false, returns it for the owner of the destination city. |
| **int** | GetTradeGold(**UnitType** iUnit) |  |
| **string** | GetTradeRouteBenefitHelper() | Returns a string describing the benefits to the player's trade routes due to having the player's corporation. |
| **int** | GetTradeRouteTurns(**City** pOrigin, **City** pDestination, **DomainType** iDomain) | Returns the number of turns left of the trade route owned by this player between the two specified cities. |
| **int** | GetTradeRouteYieldModifier(**City** pOriginCity, **City** pDestCity) |  |
| **int** | GetTradeWLTKDTurns(**UnitType** iUnit) |  |
| **int** | GetTraitConquestOfTheWorldCityAttackMod(**Plot** pPlot) | Returns the attack mod due to the 'Conquest of the World' trait. Deprecated. |
| **int** | GetTreatiseCulture(**UnitType** iUnit) |  |
| **int** | GetTreatyWillingToOffer(**PlayerID** iOtherPlayer) | How much is the current player (controlled by AI) willing to give up in a peace treaty? |
| **int** | GetTurnsSinceConversion() | Method for JFDLC. |
| **int** | GetUnhappinessCombatStrengthPenalty() |  |
| **int** | GetUnhappinessFromBoredom() |  |
| **int** | GetUnhappinessFromBuildings() |  |
| **int** | GetUnhappinessFromCitizenNeeds() | Returns the sum of unhappiness due to needs from all of the player's cities. |
| **int** | GetUnhappinessFromCityBuildings(**City** pAnnexedCity, **City** pPuppetedCity) |  |
| **int** | GetUnhappinessFromDistress() |  |
| **int** | GetUnhappinessFromFamine() |  |
| **int** | GetUnhappinessFromIlliteracy() |  |
| **int** | GetUnhappinessFromIsolation() |  |
| **int** | GetUnhappinessFromJFDSpecial() | Method for JFDLC. Returns the sum of unhappiness due to various reasons in JFDLC from all of the player's cities. |
| **int** | GetUnhappinessFromPillagedTiles() |  |
| **int** | GetUnhappinessFromPoverty() |  |
| **int** | GetUnhappinessFromPuppetCitySpecialists() |  |
| **int** | GetUnhappinessFromReligiousUnrest() |  |
| **int** | GetUnhappinessFromWarWeariness() | What is the total unhappiness due to war weariness? |
| **int** | GetUnhappinessGrowthPenalty() |  |
| **int** | GetUnhappinessSettlerCostPenalty() |  |
| **int** | GetUnitCostIncreaseFromWarWeariness() |  |
| **int** | GetUnitSpawnCounter(**PlayerID** iMajor) |  |
| **table** | GetUnitSupplyBreakdown() |  |
| **int** | GetUnitSupplyFromExpendedGreatPeople() | How much unit supply has been obtained by expending Great People? |
| **int** | GetVassalDemandScore(**PlayerID** iMaster) | Returns the opinion weight of this player towards the specified player due to demands made by the master. |
| **int** | GetVassalGoldMaintenance(_opt_ **TeamID** iTeam = -1, _opt_ **bool** bIncludePopulationMaintenance = true, _opt_ **bool** bIncludeUnitMaintenance = true) |  |
| **string** | GetVassalIndependenceTooltipAsMaster(**PlayerID** iVassal) | Returns a tooltip describing whether the specified player can declare independence from this player. |
| **string** | GetVassalIndependenceTooltipAsVassal() | Returns a tooltip describing whether the player can declare independence from its master. |
| **int** | GetVassalProtectScore(**PlayerID** iMaster) | Returns the opinion weight of this player towards the specified player due to protection by the master. |
| **int** | GetVassalScore(**PlayerID** iMaster) | Returns the opinion weight of this player towards the specified player due to being a vassal (before other modifiers). Depends on whether it is voluntary or not. |
| **int** | GetVassalTaxContribution(**PlayerID** iVassal) | How much gold per turn is the specified player paying as vassal tax, divided by the number of players in the player's team? |
| **int** | GetVassalTaxScore(**PlayerID** iMaster) | Returns the opinion weight of this player towards the specified player due to taxes set by the master. |
| **int** | GetVassalTreatedScore(**PlayerID** iMaster) | Returns the opinion weight of this player towards the specified player due to its treatment as a vassal. Combination of demands made, taxes, protection by master, trade routes, and religion. |
| **[VassalTreatmentType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/VassalTreatmentType/)** | GetVassalTreatmentLevel(**PlayerID** iMaster) | Returns how this player thinks the specified player has treated it as its master. |
| **string** | GetVassalTreatmentToolTip(**PlayerID** iMaster) | Returns a tooltip describing how the player thinks the specified player has treated it as its master. |
| **int** | GetWarDamageValue(**PlayerID** iPlayer) |  |
| **int** | GetWarDuration(**PlayerID** iPlayer) |  |
| **int** | GetWarScore(**PlayerID** iPlayer) | What is the player's war score on the specified player?
| **int** | GetWarWeariness(**PlayerID** iPlayer) | Returns the player's current war weariness, which is a value between 0 to 75. |
| **int** | GetWarWearinessPercent(**PlayerID** iPlayer) |  |
| **string** | GetWLTKDResourceTT(**ResourceType** iResource) | Builds and returns a tooltip describing all resources currently demanded by cities, in which granting them causes the city to start a 'We Love The King Day' celebration. |
| **table** | GetWorkerPlanOverview() |  |
| **int** | GetWorkerPlanRevision() |  |
| **int** | GetWorkPlotDistance() | Returns the plot working range player's cities. |
| **int** | GetWoundedUnitDamageMod() | Returns the player's modifier to the combat penalty due to being wounded. |
| **int** | GetXQuestBuildingRemaining(**PlayerID** iMajor, **[MinorCivQuestType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MinorCivQuestType)** iMinorCivQuestType) iMinorCivQuestType, **BuildingType** iBuilding) | Returns number of buildings remaining that the civilization needs to build for the city state quest. |
| **int** | GetYieldPerTurnFromEspionageEvents(**YieldType** iYield, **bool** bIncoming) |  |
| **int** | GetYieldPerTurnFromMinors(**YieldType** iYield) | Returns the amount of the specified yields per turn the player gets due to city state friendships and alliances. |
| **int** | GetYieldPerTurnFromReligion(**YieldType** iYield) | What is the amount of the specified yield per turn due to religion? |
| **int** | GetYieldPerTurnFromVassalsTimes100(**YieldType** iYield) |  |
| **int** | GetYieldRateFromCitiesTimes100(**YieldType** iYield, _opt_ **bool** bIgnoreTrade = false) |  |
| **bool** | GrantPolicy(**PolicyType** iPolicy, _opt_ **bool** bFree = false) | Grants the specified policy to the player. Can be toggled to be free, so that the policy cost of the player does not increase. Returns true if successful. |
## H
| Return | Method (arguments) | Description |
| --- | --- | --- |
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
| **bool** | HasCurrency() | Method for JFDLC. |
| **bool** | HasEmbassyWith(**PlayerID** iOtherPlayer) | Does this player has an embassy at the other player's capital? |
| **bool** | HasEnhancedReligion() | Is the player's majority religion enhanced? |
| **bool** | HasGlobalMonopoly(**ResourceType** iResource) | Checks if the player has a global monopoly of the specified resource type. |
| **bool** | HasGovernment() | Method for JFDLC. |
| **bool** | HasHolyCity(**ReligionType** iReligionType) |
| **bool** | HasIdeology(**PolicyBranchType** iPolicyBranchType) | Functionally the same as HasPolicyBranch. |
| **bool** | HasNaturalWonder(**FeatureType** iFeatureType) |
| **bool** | HasPantheon() |
| **bool** | HasPolicyBranch(**PolicyBranchType** iPolicyBranchType) |
| **bool** | HasProject(**ProjectType** iProjectType) |
| **bool** | HasReachedEra(**EraType** iEraType) |
| **bool** | HasReligion(**ReligionType** iReligionType) | Is the specified religion the player's majority religion? |
| **bool** | HasSecularized() | Method for JFDLC. |
| **bool** | HasSpecialist(**SpecialistType** iSpecialistType) |
| **bool** | HasSpecialistSlot(**SpecialistType** iSpecialistType) |
| **bool** | HasStateReligion() | Method for JFDLC. |
| **bool** | HasStrategicMonopoly(**ResourceType** iResource) | Checks if the player has a strategic monopoly of the specified resource type. Note that only strategic resources are valid for strategic monopolies. |
| **bool** | HasTech(**TechType** iTechType) |
| **bool** | HasTenet(**PolicyType** iPolicyType) | Functionally the same as HasPolicy. |
| **bool** | HasTrait(**TraitType** iTraitType) |
| **bool** | HasUnit(**UnitType** iUnitType) |
| **bool** | HasUnitClass(**UnitClassType** iUnitClassType) |
| **bool** | HasWonder(**BuildingType** iBuildingType) | Functionally the same as HasBuilding. |
## I
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | InitContractUnits(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract) | Method for JFDLC. |
| **Unit** | InitNamedUnit(**UnitType** iUnitType, **string** sName, **int** iPlotX, **int** iPlotY, _opt_ **UnitAIType** iUnitAI = NO_UNITAI, _opt_ **DirectionType** iDirection = NO_DIRECTION) | Similar to InitUnit, except a name can be specified. If the name and unit type exactly matches an entry in Unit_UniqueNames, and a unit with the name hasn't been created yet, the game will consider that as a great person name which has already been used. The game will also set the appropriate great work, if applicable. |
| **bool** | IsAccomplishmentCompleted(**AccomplishmentType** iAccomplishment) |  |
| **bool** | IsActHostileTowardsHuman(**PlayerID** iPlayer) |
| **bool** | IsAITeammateOfHuman() |  |
| **bool** | IsAllyAtWar(**TeamID** iTeam) |  |
| **bool** | IsAnnexedCityStatesGiveYields() |
| **bool** | IsAtPeace() | Excludes Barbarians. |
| **bool** | IsAtPeaceAllMajors() |
| **bool** | IsAtPeaceAllMinors() | Excludes Barbarians. |
| **bool** | IsAtPeaceWith(**PlayerID** iPlayer) |
| **bool** | IsAtWar() | Excludes Barbarians. |
| **bool** | IsAtWarAnyMajor() |
| **bool** | IsAtWarAnyMinor() | Excludes Barbarians. |
| **bool** | IsAtWarWith(**PlayerID** iPlayer) |
| **bool** | IsBullyAnnex() | Does this player have the trait to annex city states when demanding heavy tribute from them? |
| **bool** | IsCanBullyFriendlyCS() |  |
| **bool** | IsCapitalIndustrialConnectedToCity(**City** pCity) |  |
| **bool** | IsCarnaval() | Does this player a trait which triggers 'We Love The King Day' at all cities at the start of a golden age? Note the spelling 'Carnaval' instead of 'Carnival'. |
| **bool** | IsCityNameValid(**string** sName, _opt_ **int** bTestDestroyed = 0) | Name is valid if no other city on the map has the exact same name. Pass 1 for bTestDestroyed to include destroyed cities as well; this argument is read as a number, so passing true raises an error. |
| **bool** | IsCivilization(**CivilizationType** iCivilizationType) |
| **bool** | IsConnectedTo(**PlayerID** iPlayer) | Is the player's capital connected to the specified player's capital via road, rail, or sea? |
| **bool** | IsConnectedToPlayer(**PlayerID** iPlayer) | Is the player connected to the specified player via trade routes? |
| **bool** | IsConnectionBonus() | Does this player have a bonus to yields in the capital per trade route partner? |
| **int** | IsCurrentDealOfferChanged() |  |
| **bool** | IsDenounceMessageTooSoon(**PlayerID** iPlayer) | Is it too soon for this player to be denounced by the other player? |
| **bool** | IsDiplomaticMarriage() | Is this player able to perform diplomatic marriages with city states? |
| **bool** | IsDisableAutomaticFaithPurchase() |  |
| **bool** | IsEventChoiceActive(**EventChoiceType** iEventChoice, _opt_ **bool** bInstantEvents = false) | Is the specified player event choice active? Instant events are events with only one choice. |
| **bool** | IsEventChoiceValid(**EventChoiceType** iEventChoice, **EventType** iEvent) | Checks if both the specified event choice, and the specified parent event are valid. The specified event must be a parent of the event choice, otherwise will always return false. |
| **bool** | IsGlobalQuest(**MinorCivQuestType** iQuest) |  |
| **bool** | IsGPWLTKD() | When great persons are born or when great works are created, does this player have a trait which then triggers a 'We Love The King Day'? |
| **bool** | IsHasDefensivePact(**PlayerID** iOtherPlayer) | Checks if the player has a defensive pact with any player except the player specified in the argument. |
| **bool** | IsHasDefensivePactWithPlayer(**PlayerID** iOtherPlayer) | Does this player have a defensive pact with the specified player? |
| **bool** | IsImportsCountTowardsMonopolies() |  |
| **bool** | IsInEra(**EraType** iEraType) |
| **bool** | IsInstantYieldNotificationDisabled(**int** iInstantYield) |  |
| **bool** | IsMajorCiv() | Is this player a major civilization? |
| **bool** | IsMarried(**PlayerID** iMajor) | Is this city state diplomatically married to the specified civilization? |
| **bool** | IsNoAlly() | Is this city state currently under an open doors resolution? |
| **bool** | IsPagan() | Method for JFDLC. |
| **bool** | IsPersonalQuest(**MinorCivQuestType** iQuest) |  |
| **bool** | IsPlayerDoFWithAnyEnemy(**PlayerID** iWithPlayer) |  |
| **bool** | IsPlayerDoFWithAnyFriend(**PlayerID** iWithPlayer) |  |
| **bool** | IsPlotConnectedToPlot(**Plot** pFromPlot, **Plot** pToPlot, _opt_ **bool** bAllowHarbors = false, _opt_ **bool** bAssumeOpenBorders = false) | Checks if the two plots are connected by road, rail, or sea (if harbors are allowed), by default does not allow harbors and must have open borders to connect. |
| **bool** | IsPotentiallyAlive() |  |
| **bool** | IsProphetValid() | Checks if the Great Prophet a valid choice for the Maya's free great person. |
| **bool** | IsQuestInfluenceDisabled(**PlayerID** iPlayer) |  |
| **bool** | IsRefuseBrokeredPeaceTrade() |  |
| **bool** | IsRefuseBrokeredWarTrade() |  |
| **bool** | IsRefuseDefensivePactTrade() |  |
| **bool** | IsRefuseEmbassyTrade() |  |
| **bool** | IsRefuseOpenBordersTrade() |  |
| **bool** | IsRefuseResearchAgreementTrade() |  |
| **bool** | IsResourceCityTradeable(**ResourceType** iResource, _opt_ **bool** bCheckTeam = true) |  |
| **bool** | IsResourceImproveable(**ResourceType** iResource) |  |
| **bool** | IsResourceNotForSale(**ResourceType** iResource) |  |
| **bool** | IsResourceRevealed(**ResourceType** iResource, _opt_ **bool** bCheckTeam = true) |  |
| **bool** | IsShowImports() | Does the game include some form of imports when considering monopolies for the player? |
| **bool** | IsTradeItemValuedImpossible(**int** iItem, **PlayerID** iOtherPlayer, **bool** bFromMe, **int** iDuration, _opt_ **int** iData1 = -1, _opt_ **int** iData2 = -1, _opt_ **int** iData3 = -1, _opt_ **bool** bFlag1 = false) |  |
| **bool** | IsTradeSanctioned(**PlayerID** iOtherPlayer) |  |
| **bool** | IsTraitAnyBelief() | Does the player's civilization have a trait that allows it to pick beliefs, even if they are already in another religion? |
| **bool** | IsVassalageAcceptable(**PlayerID** iOtherPlayer) | Does the current player want to become the other player's voluntary vassal? If the current player is human, this will always return false. |
| **bool** | IsWantsPeaceWithPlayer(**PlayerID** iPlayer) |  |
| **bool** | IsWorkerPlanSetting(**int** iSetting) |  |
## M
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | MoveRequestTooSoon(**PlayerID** iOtherPlayer) | Is it too soon for the current player to ask the other player to move its troops from the current player's borders? |
## O
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | OwnsReligion() |  |
## P
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | PlayerHasAnyContract() | Method for JFDLC. |
| **bool** | PlayerHasContract(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract) | Method for JFDLC. |
## Q
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | QuestSpyActionsRemaining(**PlayerID** iMajor, **[MinorCivQuestType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MinorCivQuestType)** iMinorCivQuestType) | Returns the number of spy actions on the target remaining for the civilization for the city state quest. |
## R
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | ResetOriginalCapitalXY() |  |
| **bool** | RevokePolicy(**PolicyType** iPolicy) | The player will no longer have the specified policy. Returns true if successful. |
## S
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | SendAllPlannedRouteStates(**RoutePlanType** iRoutePlan) |  |
| **void** | SendClearWorkerPlans() |  |
| **void** | SendRefreshWorkerPlans() |  |
| **void** | SendWorkerPlan(**int** iX, **int** iY, _opt_ **ImprovementType** iImprovement = NO_IMPROVEMENT, _opt_ **int** iPriority = 0, **bool** bLock) |  |
| **void** | SendWorkerPlanSetting(**int** iSetting, **bool** bValue) |  |
| **void** | SetBullyUnit(**UnitClassType** iUnitClass) | Sets the unit class granted to civilizations when the civilization bullies the city state for units. |
| **void** | SetCapitalCity(**City** pCity) | Sets the specified city to be the player's capital. |
| **void** | SetCurrency(**int** iValue) | Method for JFDLC. |
| **void** | SetCurrencyName(**string** sValue) | Method for JFDLC. |
| **void** | SetDisableAutomaticFaithPurchase(**bool** bValue) |  |
| **void** | SetEventChoiceCooldown(**EventType** iEvent, **int** iValue) | Sets the minimum number of turns before the player can activate the specified event choice. |
| **void** | SetEventCooldown(**EventType** iEvent, **int** iValue) | Sets the minimum number of turns before the specified event can activate for the player. |
| **void** | SetGovernment(**int** iValue) | Method for JFDLC. |
| **void** | SetGovernmentCooldown(**int** iValue) | Method for JFDLC. |
| **void** | SetGovernmentCooldownRate(**int** iValue) | Method for JFDLC. |
| **void** | SetGrandStrategy(**int** iGrandStrategy) |  |
| **void** | SetHasSecularized(**bool** bValue) | Method for JFDLC. |
| **void** | SetJONSCultureTimes100(**int** iNewValue) |  |
| **void** | SetLeaderType(**LeaderType** iLeader) | Changes the leader of this civilization. Note that traits are tied to the leader. |
| **void** | SetLegislatureName(**string** sValue) | Method for JFDLC. |
| **void** | SetMinorCivActiveQuestForPlayer(**PlayerID** iPlayer, **MinorCivQuestType** iType, **int** iTurn, _opt_ **PlayerID** iCallingPlayer = NO_PLAYER) |  |
| **void** | SetOriginalCapitalXY(**City** pCity) | Sets the location of the specified city to be the location of the player's original capital. |
| **void** | SetOverflowResearch(**int** iOverflow) | Sets the overflow research, which is the leftover science after completing a technology. |
| **void** | SetPersonality(**[MinorCivPersonalityType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/MinorCivPersonalityType)** iPersonality) | Set the city state player's personality. |
| **void** | SetPiety(**int** iValue) | Method for JFDLC. |
| **void** | SetPietyRate(**int** iValue) | Method for JFDLC. |
| **void** | SetPoliticLeader(**int** iValue) | Method for JFDLC. |
| **void** | SetPoliticLeaderKey(**string** sValue) | Method for JFDLC. |
| **void** | SetPoliticPercent(**int** iFaction, **int** iValue) | Method for JFDLC. |
| **void** | SetProsperityScore(**int** iValue) | Method for JFDLC. |
| **void** | SetReformCooldown(**int** iValue) | Method for JFDLC. |
| **void** | SetReformCooldownRate(**int** iValue) | Method for JFDLC. |
| **void** | SetSovereignty(**int** iValue) | Method for JFDLC. |
| **void** | SetTurnsSinceConversion(**int** iValue) | Method for JFDLC. |
| **void** | SetUnitSpawnCounter(**PlayerID** iMajor, **int** iValue) |  |
| **void** | SetWarWeariness(**PlayerID** iPlayer, **int** iValue) | Sets the war weariness for the player. Should be a number between 0 and 75. |
| **void** | SetYieldPerTurnFromMinors(**YieldType** iYield, **int** iValue) | Sets the amount of the specified yields per turn the player gets due to city state friendships and alliances. |
| **void** | SpawnResourceInVicinity(**City** pCity, **ResourceType** iResource, **int** iQuantity, _opt_ **bool** bSarcophagus = false) |  |
| **void** | StartContract(**[ContractType](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/ContractType)** iContract) | Method for JFDLC. |
| **bool** | SwapPolicy(**PolicyType** iOldPolicy, **PolicyType** iNewPolicy) | Swaps a player's specified policy for another. Carries over the free policy status. Returns true if successful. |
## U
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | UnitIsActiveContractUnit(**UnitType** iUnitType) | Method for JFDLC. |
## V
| Return | Method (arguments) | Description |
| --- | --- | --- |
