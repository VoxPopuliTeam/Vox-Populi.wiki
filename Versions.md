> **Archive:** this page covers July 2014 and is kept for history. It does not describe the current version. Current releases and their notes are on the [Releases page](https://github.com/LoneGazebo/Community-Patch-DLL/releases).

# Table of Contents
* [18/7/2014 (Operation Dullness 3)](#1872014-operation-dullness-3)
* [17/7/2014 (Operation Dullness 2)](#1772014-operation-dullness-2)
* [16/7/2014 (Operation Dullness)](#1672014-operation-dullness)
* [13/7/2014 (Classical Jeans 2)](#1372014-classical-jeans-2)
* [12/7/2014 (Classical Jeans)](#7122014-classical-jeans)
* [8/7/2014 (Lua Luau)](#782014-lua-luau)
* [7/7/2014 (Unnamed)](#772014)

## 18/7/2014 (Operation Dullness 3)
### Core 56.1/Balance 6.2
### Changelog
> Quick release inbound, mainly bugfixes. A few small tweaks to happiness, particularly happiness buildings. Also fixes crashes related to disabling happiness system in CBP and fixes religious yields bug with aurora/desert folklore in CP (as well as CBP).

### Downloads
Core Patch v56.1: [Dropbox](https://www.dropbox.com/s/gv70exbqqgdk04w/core-56.1.rar)

Balance Patch v6.2: [Balance](https://www.dropbox.com/s/vk1btszccufruw5/balance-6.2.rar)


## 17/7/2014 (Operation Dullness 2)
### _Core 56_/Balance 6.1
### Changelog

> Added a few bonus happiness back to buildings, fixed a lua error with city banner, and fixed text for names. Have fun!

### Downloads
Core Patch v56: [Dropbox](https://www.dropbox.com/s/f5lnq1rljnzxgy3/core-56.rar)

Balance Patch v6.1: [Dropbox](https://www.dropbox.com/s/b2z60190x6teuyn/balance-6.1.rar)

## 16/7/2014 (Operation Dullness)
### Core 56/Balance 6
### Changelog
> This update is largely centered around balance, light tweaks, AI behavior, and game speed optimization. I think you'll notice a significant reduction in turn times from the previous version, and the AI seems to have regained some of its proclivity for war. We shall see.

> **Changes:**
> * getGlobalAverage() function is now a Game-called event (instead of a player-called event). This means it is called once per turn, instead of once per player, greatly reducing turn times.
> * Fix regarding plot yields with improvements/resources and beliefs. Players using just the CP should now have the standard game function, whereas players using the CBP will have the new function. I also optimized this function for much better performance.
> * AI proclivity for war tweaked by reducing AI's necessary 'reserve' size in order to allow it to engage in earlier wars.
> * Happiness system now has an independent function for each yield - culture and science are separated, and food is no longer considered for poverty calculations (as itis part of the famine function). New functions are fully integrated into the LUA and game, and their functions are greatly optimized for performance. Note: I need a better, succinct set of names for uncultured/uncultured-ness than 'dull' and 'dullness.' Creative types, assemble!
> * Tweaks and changes to happiness system to accommodate new yield changes, and cities no longer increase the base unhappiness value of each city
> * The number of cities owned by a player is now factored into a player's tech % boost instead of per city and per era. The more cities you have the higher this value is inflated. Current value is (# of techs * # of cities,, all divided by 15). This value can be adjusted in the SQL. This means the # of cities is now only considered once (rather than twice, as it was before).
> * All yield happiness tests are currently sitting at 100 (1:1 tech % and yield increase %). Values may need to be adjusted later and/or may be adjusted upon release.
> * Small error corrections in the DLL, and some tweaks to the Deal AI to make values more in-line with expectations.

### Downloads
Core Patch v56: [Dropbox](https://www.dropbox.com/s/f5lnq1rljnzxgy3/core-56.rar)

Balance Patch v6.1: **PLEASE ADD**

## 13/7/2014 (Classical Jeans 2)
### Core 55.2/Balance 5.1
### Changelog
> Adds specialist policy function (see ideology policies like Capitalism for more), fixes some city specialization oddities, and ups tech rate % for global yields

### Downloads

Core Patch v55.2: [Dropbox](https://www.dropbox.com/s/oq1kawbxmtvlhcz/core-55.2.rar), [Google Drive](https://docs.google.com/uc?export=download&id=0B8kDViLrHiUnWXNCMmJxXzk3LWc)

Balance Patch v5.1: [Balance](https://www.dropbox.com/s/oe7lsnaeyh37ats/balance-5.1.rar), [Google Drive](https://docs.google.com/uc?export=download&id=0B8kDViLrHiUnalp4OE5iZWpuZ3M)

### Notes

None


## 12/7/2014 (Classical Jeans)
### Core 55.1/Balance 5
### Changelog

> * Added [era-contextual messages](http://forums.civfanatics.com/showpost.php?p=13326866&postcount=8) for cultural influence over a civ (or a civ's cultural influence over you). No more blue jeans and pop music in 80AD. (I'm excessively excited about this)
> * Added modifiers to all elements of the cultural influence reward system, including adding gold to trade routes and modifying the bonuses of each tier of reward (siege % reduction, spy est. rate, science from trade, etc.).
> * Happiness system now based on a system of global yield averages of all major civ cities. Only mod-controlled variable is the % increase rate for yields based on the number of techs you have researched.
> * Additional work done on naval escort model, including greater attempts by the AI to find escorts, and better understanding by the AI to maintain escorts.
> * Embarked units now receive a % of their base combat strength as additional embarked defense. This value can be tweaked in the CP, and is largely designed to help the AI with naval invasions and/or pathfinding failures.
> * AI values its original three cities much more, and will be much less likely to trade them away for peace.
> * AI will not make peace if it is in an offensive or almost-victorious war stance. This should cut down on the number of erratic peace deals made by the AI.
> * AI will avoid specialists if its empire is unhappy, and will respond more quickly to sources of unhappiness in cities by changing city specialziations.
> * Specialists once again create unhappiness. Full specialists are 1:1 unhappiness, whereas unemployed specialists are at a 2:1 ratio.
> * Barbarians now spawn regularly from conquered cities (CSD)
> * AI values regarding capitulation and peace treaty offers less generous - the AI will not offer cities or other important assets (such as vassalization) so quickly.
> * AI's procilivity to desire maps and/or offer vassalization generally reduced (Civ IV DF thing).
> * Test Trait modifications for Indonesia, Brazil, Byzantium and Attila - see mod for details
> * Dropped unhappy war % penalty from 2% to 1% per unhappiness point
> * LUA and tooltips/text for happiness system adjusted for new system.
> * Tooltips for trade routes show new sources of gold due to influence.

### Downloads

Core Patch v55.1: [Dropbox](https://www.dropbox.com/s/vidm3q1k7bg1czc/core-55.1.rar), [Google Drive](https://docs.google.com/uc?export=download&id=0B8kDViLrHiUnVmtxWjhFYTVmTXM)

Balance Patch v5: [Balance](https://www.dropbox.com/s/ukhylfwb6f3aqsz/balance-5.rar), [Google Drive](https://docs.google.com/uc?export=download&id=0B8kDViLrHiUnbzFYOTYwNURVdGM)

### Notes

None


## 8/7/2014 (Lua Luau) 
### Core 55/Balance 4
### Changelog

> **Lua Changes:**
> * Modified happiness text for all pages for brevity and clarity.
> * Added full happiness tooltips to...
> *  - City View (hover over city name at top),
> *  - City List (hover over each city name),
> *  - Economic Overview (hover over each city name)
> * Added condensed tooltip to City Banner on map (hover over city name - includes total unhappiness, as well as general 'status' for the three yield-based unhappiness sources). If you are not experiencing unhappiness from Poverty, you'll see 'Prosperous' on the City Banner. 'Secure' will appear if not experiencing vulnerability problems, and 'Cultured' if not experiencing illiteracy problems.
> * If running a surplus of yield v. threshold (i.e. your yield is higher than your threshold), the tooltip now tells you by how much, so you can see how close (or far) you are from unhappiness for each yield-source of unhappiness.

> **Note:** lua in the LUA/Active folder designed to be used with CSD. If not using CSD, move the two lua files from the 'inactive' folder into the 'active' folder.

> **Happiness Changes:**
> * Fixed errors and excessive unhappiness related to calculations for pillaged and famine tests.
> * Redesigned threshold/yield mechanics to express in decimal, to allow for more granular tooltips
> * Yields no longer divide by population, so scaling is less severe at high populations
> * Thresholds now scale by a fraction of population combined with a base amount, so that small cities produce unhappiness faster, whereas big cities do not.
> * Thresholds also include a % of yield in their calculations, to scale better in the late game
> * Values modified to reflect changes - values are fairly balanced, though some tweaks will still be needed.

> **Gameplay Changes:**
> * Changes to Aurora and Desert pantheons return! Requires improved resource to gain faith from these tile types.
> * Barbarians now gain promotions based on where they spawn (most of the time).

### Downloads
Core Patch v55: [Google Drive](https://doc-00-20-docs.googleusercontent.com/docs/securesc/n0tu4l4fg2dicj61eu9tp2a44h4uqjrd/ju9lv2iebo3ub2tl8vkuhkekji1cc1qa/1405216800000/13774604465181771744/13774604465181771744/0B8kDViLrHiUnUXV6OFRaQUwtaHc?e=download&h=16653014193614665626&nonce=24or3aehm56rk&user=13774604465181771744&hash=3agi5nn46fvord3gp3g8tgn3gffkld80), [Dropbox](https://www.dropbox.com/s/ahqx5c6l8tv9mpg/core-55.rar)

Balance Patch v4: [Dropbox](https://www.dropbox.com/s/txfhq2gu7srutvq/balance-4.rar)

### Notes

* Production trade routes are broken and give massive bonuses

## 7/7/2014 
### Core 54.1/Balance 3.1
### Changelog
> * Added proper test to encourage garrisons for AI when experiencing unhappiness from vulnerability
> * Fixed calculation errors for yield tests
> * Tweaked calculation for pillage, famine, minority and connection tests
> * Modified values for happiness scaling to better scale for late-game (with new changes under consideration)
> * Fixed tooltips and errors in test policies and buildings
> * Fixed CSD compatibility for CSD's national wonders (see CSD's Options.sql file for more on this).
> * CSD: added new artwork for embassy (SV icon, improvement icon, etc.) from Lord Tirian. Complements 3d model by Ekmek and Lord Tirian.
> * Tweaked Embassy - no longer able to be planted on resources in CS land (fixes incompatibility issue with More Luxuries Mod)
> * Small AI tweaks in CP and CBP to encourage aggression and balance army composition
> * Tweaked starting happiness and AI values for difficulty levels in CBP
> * Modified flavors for happiness tests to reduce AI building spam.
> * Modified Civ IV Diplomacy Mod - pushed back tech trade to Replaceable Parts, pushed Map trading to Steam Power (more historical, and limits AI/player abuse of map trading with regards to CSD's CS quests).

### Downloads

Core Patch v54.1: [Dropbox](https://www.dropbox.com/s/t6u2o9iw83h12gz/core-54.1.rar)

Balance Patch v3.1: [Dropbox](https://www.dropbox.com/s/sqcs5ji70tum5o1/balance-3.1.rar)

### Notes

None

# Older Versions
Older versions are not available at this time.