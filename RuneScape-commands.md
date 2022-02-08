# General
**These commands are applicable to both RS3 and OSRS.**

## Alog
`alog [RSN]`  
  
Get the last 20 activities on a player's adventurer's log

## Level
`level | lvl [lvl]`  
  
Calculate XP required for given level.

## Expierience 
`experience | xp | exp [lvl_start_or_xp] [lvl_end]`  
  
Calculate level from XP to level or XP difference between two levels.

## Xph
`xph | actions [lvl_start] [lvl_end] [xp_rate]`  

Calculate hours/actions required to reach a level / XP at a certain XP rate.  
XP rate is defined per hour or per action.

## Dry
`dry [droprate] [attempts]`  

Calculates the probability of going dry.  
Arguments: _droprate, attempts_  
Droprate formatting options (1/1000 used for example):  
- 1/1000   
- 1000  
- 0.001  

_Formula used: (1-p)^k * 100_

## Time
`time | gametime`   

Get current RuneScape game time.

# RS3
**These commands are applicable to RS3.**

## Setrsn
`setrsn | rsn [rsn]`  

Sets your Runescape 3 RSN.  
This eliminates the need to fill in a RSN at any other command,
whenever you want to use this command on yourself.

## Stats
`stats | rs3stats [rsn]`  

Get RS3 hiscores info by RSN.

## Gainz
`gainz | gains | rs3gainz | rs3gains [rsn]`  

Get RS3 gains by RSN.

## Compare
`compare [rsn_1] [rsn_2]`  

Compare two players on RuneScape HiScores.  
If either of the RSN contain spaces, make sure you surround them by quotation marks.  
E.g.: `compare "Player 1" "Player 2"`   
If you have set your RSN via `setrsn`, you can give only 1 RSN to compare a player to yourself.

## Pvm
`pvm`    

Shows paths / rotations for Araxxor, Vorago, and Barrows: Rise Of The Six.

## Price
`price | rsprice | rs3price [days] [item_name]`  

Get the RS3 GE price for an item.  
Argument "days" is optional, default is 30.

## Rswiki
`rsw | rswiki | wiki | rs3wiki [query]`  

Get top 5 results for a search on RS Wiki.

## News
`news | rsnews | rs3news`   

Get 5 latest RuneScape news posts.

## Reddit
`reddit | rsreddit | rs3reddit `  

Get top 5 hot posts from /r/runescape.

## Youtube
**Currently broken**
> `youtube | yt | rs3youtube | rsyoutube | rs3yt | rsyt `  

> Get latest videos from RuneScape 3 youtube channel.


# OSRS
**These commands are applicable to OSRS.**

## Set07rsn
`set07rsn | 07rsn [rsn]`  

Sets your OSRS RSN.  
This eliminates the need to fill in a OSRS RSN at any other command,
whenever you want to use this command on yourself.

## 07stats
`07stats | osrsstats [rsn]`  

Get OSRS hiscores info by RSN.

## 07gainz
`07gainz | 07gains | osrsgainz | osrsgains [rsn]`  

Get OSRS gains by RSN.

## 07compare
`07compare [rsn_1] [rsn_2]`  

Compare two players on OSRS HiScores.  
If either of the RSN contain spaces, make sure you surround them by quotation marks.  
E.g.: `07compare "Player 1" "Player 2" `  
If you have set your RSN via `set07rsn`, you can give only 1 RSN to compare a player to yourself.

## 07price
`07price | osrsprice [days] [item_name]`  

Get the OSRS GE price for an item.  
Argument "days" is optional, default is 30.

## 07wiki
`07rsw | 07wiki | osrswiki [query]`  

Get top 5 results for a search on OSRS Wiki.

## 07news
`07news | osrsnews`  

Get 5 latest OSRS news posts.

## 07reddit
`07reddit | osrsreddit`  

Get top 5 hot posts from r/2007scape.

## 07youtube
**Currently broken**
> `07youtube | 07yt | osrsyoutube | osrsyt`  

> Get latest videos from OSRS youtube channel.