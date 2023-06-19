## Unique Team Identifier
|variable|type|format|description|
|---|---|---|---|
team|str|-|Teams short name e.g. BER or FCB|
team_id|num|-|Unique team id across seasons. This id points to ONE entry in Teams.csv
team_name|str|-|The teams full name|
season|num|YYYY|The season of this team. This basically means that the team participated in the BBL this season|
ec_team_id|str|-|Easycredits unique team id across all seasons|
season_team_id|num|-|Unique id for this team in this season, consisting of `{TeamId}{Season}` e.g. 11997 is team 1 season 1997. This uniquely identifies the team in a specific season across all datasets|
|ec_season_team_id|str|-|Easycredit id for this team in this season|
|ec_season_team_id_2|str|-|Easycredit second id for this team in this season. They seem to have used two ids for the same reference in 1997|

## Team Season Data
|variable|type|format|description|
|---|---|---|---|
is_championship_winner|bool|-|Was this team championship winner this season?|
is_cup_winner|bool|-|Was this team cup winner this season?|


