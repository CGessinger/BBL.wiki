# Included Variables

## Unique game identifier
|variable|type|format|description|
|---|---|---|---|
game|str|-|Consists of home team + guest team + game date. E.g. BONULM2023-06-11|
ec_game_id|str|-|The easycredit Game ID can be used to get more information about the game at https://www.easycredit-bbl.de/spiele/{Id}

## Date
|variable|type|format|description|
|---|---|---|---|
date|str|YYYY-MM-DD|The date this game was scheduled|
datetime|str|YYYY-MM-DDT|The date and time this game was scheduled|
match-day|num|D|The match day this game was scheduled|
season|num|YYYY|The season this game was played in|

## Category Data
|variable|type|format|description|
|---|---|---|---|
|competition|str|BBL or BBL_CUP|The competition this game was played in
|stage|str|FINALS, GROUP_STAGE, MAIN_ROUND, QUALIFICATION, ROUND_OF_16, ROUND_OF_8, SEMI_FINALS or THIRD_PLACE_GAME|The stage of the given competition

## General Game Data
|variable|type|format|description|
|---|---|---|---|
|home|str|-|The short handle for the home team E.g. FCB or BER
|home_streak|char|W or L|The latest streak of the home team. Either Win or Loose
|home_streak_count|num|-|The streak count of the home team
|home_last_ten|str|-|The last ten game results of the home team. Going from left(most recent) to right (least recent)
|ec_home_id|str|-|Easycredit Id for home team over all seasons
|ec_home_season_id|str|-|Easycredit Id for home team in this season
|guest|str|-|The short handle for the guest team E.g. FCB or BER
|guest_streak|char|W or L|The latest streak of the guest team. Either Win or Loose
|guest_streak_count|num|-|The streak count of the guest team
|guest_last_ten|str|-|The last ten game results of the guest team. Going from left(most recent) to right (least recent)
|ec_guest_id|str|-|Easycredit Id for guest team over all seasons
|ec_guest_season_id|str|-|Easycredit Id for guest team in this season

## Referee Information
|variable|type|format|description|
|---|---|---|---|
|ref1|str|-|The first referees name
|ref1_participations|str|-|The first referees participation count
|ref1_joined|num|YYYY|The year this referee joined the BBL
|ec_ref1_id|str|-|Easycredits Id for this referee
|ref2|str|-|The second referees name
|ref2_participations|str|-|The second referees participation count
|ref2_joined|num|YYYY|The year this referee joined the BBL
|ec_ref2_id|str|-|Easycredits Id for this referee
|ref3|str|-|The third referees name
|ref3_participations|str|-|The third referees participation count
|ref3_joined|num|YYYY|The year this referee joined the BBL
|ec_ref3_id|str|-|Easycredits Id for this referee
|com|str|-|The commissioners name
|com_participations|str|-|The commissioners participation count
|com_joined|num|YYYY|The year this commissioner joined the BBL
|ec_com_id|str|-|Easycredits Id for this commissioner

This Information is missing for most observations and might be deleted in upcoming versions.

## Venue Information
|variable|type|format|description|
|---|---|---|---|
|venue|str|-|The venue this game waas played in
|capacity|num|-|The capacity of the venue
|ec_venue_id|str|-|The VenueId by Easycredit

## Player Information
|variable|type|format|description|
|---|---|---|---|
|player|str|-|The players name 
|position|str|CENTER, POINT_GUARD, POWER_FORWARD, SHOOTING_GUARD or SMALL_FORWARD|The position this player played in the game
|nr|num|-|The number this player played as
|starting_five|bool|-|If the player was in the starting five
|ec_id|str|-|Some kind of Easycredit Id for this player
|ec_player_id|str|-|Easycredit Id for this player

## Player Statistics
|variable|type|format|description|
|---|---|---|---|
|sec|num|-|Seconds played|
|min|num|-|Minutes played|
|pts|num|-|Points made|
|two_pm|num|-|Two pointers made|
|two_pa|num|-|Two pointers attempted|
|two_pp|num|decimal|Two pointers made in percent|
|three_pm|num|-|Three pointers made|
|three_pa|num|-|Three pointers attempted|
|three_pp|num|decimal|Three pointers made in percent|
|fgm|num|-|Field Goals made|
|fga|num|-|Field Goals attempted|
|fgp|num|decimal|Field Goals made in percent|
|ftm|num|-|Free Throws made|
|fta|num|-|Free Throws attempted|
|ftp|num|decimal|Free Throws made in percent|
|drb|num|-|Defensive Rebounds|
|orb|num|-|Offensive Rebounds|
|trb|num|-|Total Rebounds|
|ast|num|-|Assists|
|stl|num|-|Steals|
|tov|num|-|Turnovers|
|blk|num|-|Blocks|
|pf|num|-|Personal Fouls committed|
|fr|num|-|Fouls received|
|ef|num|-|Efficiency|
|plusminus|num|-|Plus/Minus score|

## Team Information
|variable|type|format|description|
|---|---|---|---|
|team|str|-|The teams short name E.g. FCB or BER this player played for
|ec_team_id|str|-|Easycredits Id for this team over all seasons
|ec_team_season_id|str|-|Easycredits Id for this team in this season
|opp|str|-|The opponents short name E.g. FCB or BER this player played against
