## Unique team identifier
|variable|type|format|description|
|---|---|---|---|
team|str|-|team short name e.g. BER or FCB|
full_name|str|-|The teams full name|
season|num|YYYY|the season of this team. This basically means that the team participated in the BBL this given season|
ec_team_id|str|-|Easycredits unique team id for all seasons|
season_team_id|str|-|Unique Id for this team in the given season, consisting of `{team}_{season}`. This uniquely identifies the team in a given season across all datasets|
|ec_season_team_id|str|-|Easycredit Id for this team in this season
|ec_season_team_id_2|str|-|Easycredit seconds Id for this team in this season. They seem to have used two ids for the same reference in 1997 
