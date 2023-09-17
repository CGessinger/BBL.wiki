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
|ec_home_id|str|-|Easycredit Id for home team over all seasons
|ec_home_season_id|str|-|Easycredit Id for home team in this season
|guest|str|-|The short handle for the guest team E.g. FCB or BER
|ec_guest_id|str|-|Easycredit Id for guest team over all seasons
|ec_guest_season_id|str|-|Easycredit Id for guest team in this season

## Play Data
|variable|type|format|description|
|---|---|---|---|
|play|str|BLOCK, COACH_FOUL, END, FOUL, FREE_THROW, JUMP_BALL_BEGINNING_OF_GAME, JUMP_BALL_DURING_GAME, REBOUND, RECEIVED_FOUL, START, STEAL, SUBSTITUTION, TEAM_REBOUND, TEAM_TURN_OVER, THREE_POINT_THROW, TIME_OUT, TURN_OVER, TWO_POINT_THROW|Play identifier
|attributes|str|-|Comma seperated further information for play variable
|success|bool|-|True if play was successful, False otherwise
|period|num|-|Period in game
|game_time|str|-|Game time in period. Counts down from 10:00 to 0:00
|real_time|str|-|Real time of play
|ec_x|num|-|Easycredit x coords of play
|ec_y|num|-|Easycredit y coords of play

## Team Information
|variable|type|format|description|
|---|---|---|---|
|team|str|-|The teams short name E.g. FCB or BER this player played for
|team_id|str|-|The teams id referring to Teams.csv
|season_team_id|str|-|The teams season id referring to SeasonTeams.csv 
|ec_team_id|str|-|Easycredits Id for this team over all seasons
|ec_season_team_id|str|-|Easycredits Id for this team in this season

## Player Information
|variable|type|format|description|
|---|---|---|---|
|player|str|-|Player id (ToDo)
|ec_season_player_id|str|-|Easycredit Id for this player this season
|assist|str|-|Assisting player id (ToDo)
|ec_season_assist_id|str|-|Easycredit Id for assisting player this season