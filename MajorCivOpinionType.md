The MajorCivOpinionType pseudo-type is actually a regular integer. Pseudo-types do not exist in Lua, they only serve a documentation purpose on the wiki.

In the game code this type is now called CivOpinionType; it is returned by Player:GetCivOpinion (formerly GetMajorCivOpinion).

| Value | Type |
| --- | --- |
| 0 | CIV_OPINION_UNFORGIVABLE |
| 1 | CIV_OPINION_ENEMY |
| 2 | CIV_OPINION_COMPETITOR |
| 3 | CIV_OPINION_NEUTRAL |
| 4 | CIV_OPINION_FAVORABLE |
| 5 | CIV_OPINION_FRIEND |
| 6 | CIV_OPINION_ALLY |
