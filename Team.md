## C
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | CanBecomeVassal(**TeamID** iTeam) | Can this team become the specified team's vassal? |
| **bool** | CanEndVassal(**TeamID** iTeam) | Can this team stop being the specified team's vassal? |
| **void** | ChangeCityWorkingChange(**int** iChange) | Change team-level changes to the city working range. Usually this is from technology. |
| **void** | ChangeCityAutomatonWorkersChange(**int** iChange) | Change the change in the number of automaton workers in cities at the team level. |
## D
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **void** | DoBecomeVassal(**TeamID** iTeam, _opt_ **bool** bVoluntary = false) | This team becomes the specified team's vassal, given that it is valid. |
| **void** | DoEndVassal(**TeamID** iTeam, **bool** bPeaceful, **bool** bSuppressNotification) | This team stops being the specified team's vassal, no matter if this is valid or not. |
## G
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **int** | GetCityAutomatonWorkersChange() | What are the changes to the number of automaton workers? Includes the team level only. |
| **int** | GetCityWorkingChange() | What is the team-level change to city working range? Usually this is from technology. |
| **TeamID** | GetMaster() | What team is the master of this team? Returns -1 if there is no master. |
| **int** | GetNumTurnsIsVassal() | How many turns have this team been a vassal? |
| **int** | GetNumTurnsSinceVassalEnded(**TeamID** iTeam) | How many turns has it been since this team ended being the specified team's vassal? |
## H
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | HasSpyAtTeam(**TeamID** iTeam) |
## I
| Return | Method (arguments) | Description |
| --- | --- | --- |
| **bool** | IsCityAutomatonWorkersChange() | Does this team have any changes to the number of automaton workers on the team level? |
| **bool** | IsCityWorkingChange() | Does this team have any changes to the city working range on the team level? Usually this is from technology. |
| **bool** | IsTooSoonForVassal(**TeamID** iTeam) | Is it too soon for this team to become the specified team's vassal? |
| **bool** | IsVassal(**TeamID** iTeam) | Is this team a vassal of the specified team? |
| **bool** | IsVassalLockedIntoWar(**TeamID** iTeam) | Is this team locked into a war with the other team because their Master is at war with them? |
| **bool** | IsVassalOfSomeone() |
| **bool** | IsVassalageTradingAllowed() |
| **bool** | IsVoluntaryVassal(**TeamID** iTeam) | Is this team a voluntary vassal of the other team? |
| **bool** | IsWarBlockedByPeaceTreaty(**TeamID** iTeam) | Are we prevented from going to war with the other team due to a peace treaty? |