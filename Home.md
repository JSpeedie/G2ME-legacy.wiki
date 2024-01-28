# G2ME Wiki

Welcome to the homepage of the G2ME wiki!

There are 5 main sections underwhich all the wiki content is divided:

* [[Walkthroughs and Examples|Walkthroughs]]
* [[Usage|Usage]]
    * [[G2ME Usage|G2ME Usage]]
    * [[G2ME Server Usage|G2ME Server Usage]]
    * [[G2ME Client Usage|G2ME Client Usage]]
* [[Converting Tournaments into Suitable Input|Converting]]
* [[File Formats|File Formats]]

# Table of Contents

* [The Glicko2 System Explained](#the-glicko2-system-explained)
* [The Player File Format](#the-player-file-format)
	* [Player File: Starter Data](#player-file-starter-data)
	* [Player File: Entries](#player-file-entries)
* [Data Files and Their Formats](#data-files-and-their-formats)
	* [Opponent File Format](#opponent-file-format)
	* [Opponent ID File Format](#opponent-id-file-format)
	* [Tournament File Format](#tournament-file-format)
	* [Tournament ID File Format](#tournament-id-file-format)
	* [Season File Format](#season-file-format)


## The Player File Format

Player files take the general format of:

`[starter data][entry 1][entry 2][entry 3]...`

Below, the 2 main components of the file are explained in more depth.

### Player File: Starter Data

The starter data section breaks down into the following pieces:

`[starter data] = [len_name][name][num_valid_out][num_valid_attended_events]`

Where:

1. `[len_name]` is `sizeof(char)`, and represents the number of characters
   in this player's name.
2. `[name]` `len_name` bytes, representing the player's name.
3. `[num_valid_out]` is `sizeof(unsigned long)`, and represents the number of
   valid (non-RD-adjustment) outcomes (sets or games, depending on previous
   usage of the system) they have experienced.
4. `[num_valid_attended_events]` is `sizeof(unsigned long)`, and represents the number of
   valid (non-RD-adjustment) events they have attended.

### Player File: Entries

After the starter data, the file takes the repeated form of:

`[entry x] = [p2_id][p1_rating_after][p1_RD_after][p1_vol_after][p1_game_count][p2_game_count][day][month][year][event_id][season_id]`

Where:

1. `[p2_id]` is `sizeof(unsigned short)` bytes representing the player 2 id
2. `[p1_rating_after]` is `sizeof(double)` bytes representing player-1's rating
    after playing the set/game.
3. `[p1_RD_after]` is `sizeof(double)` bytes representing the player-1's RD
    after playing the set/game.
3. `[p1_vol_after]` is `sizeof(double)` bytes representing the player-1's
   volatility after playing the set/game.
4. `[p1_game_count]` is `sizeof(unsigned char)` bytes representing the
   player-1's game count
5. `[p2_game_count]` is `sizeof(unsigned char)` bytes representing the
   player-2's game count
6. `[day]` is `sizeof(unsigned char)` bytes representing the day. Note that the
   first bit of this element is used to mark the entry as a competitive entry
   or an RD adjustment entry. It must be processed accordingly.
7. `[month]` is `sizeof(unsigned char)` bytes representing the month.
8. `[year]` is `sizeof(unsigned short)` bytes representing the year.
9. `[event_id]` is `sizeof(unsigned short)` bytes representing the event id
10. `[season_id]` is `sizeof(unsigned short)` bytes representing the season
	this outcome belongs to.

## Data Files and Their Formats

### Opponent File Format

`[num_opps]([opp_name 1 opp_id][opp_name 1])([opp_name 2 opp_id][opp_name 2])...([opp_name n opp_id][opp_name n])`

Where:

1. `[num_opps]` = `n` is `sizeof(unsigned short)`, the number of (opponent id,
   opponent name) pairs in this file. The size of the array, if you will.
2. `([opp_name x opp_id][opp_name x])` is `sizeof(unsigned short) +
   MAX_NAME_LEN + 1` bytes that form a pair of data on a player, compromised of
   an unsigned short representing that opponents global id, followed by
   `MAX_NAME_LEN + 1` characters containing the opponent's name.

**Note:** opponent id and name pairs are ordered alphabetically by opponent
name, allowing for fast conversion (binary search) from opponent name to
opponent id.

### Opponent ID File Format

`[num_opps][opp_name 1][opp_name 2]...[opp_name n]`

Where:

1. `[num_opps]` = `n` is `sizeof(unsigned short)`, the number of
   opponent names in this file. The size of the array, if you will.
2. `[opp_name x]` is `MAX_NAME_LEN + 1` bytes that
   are `MAX_NAME_LEN + 1` characters containing the opponent's name.

**Note:** opponent names are indexed by their global id for fast (linear)
conversion from opponent id to opponent name.

### Tournament File Format

`[num_tournaments]([tournament_name 1 t_id][tournament_name 1])([tournament_name 2 t_id][tournament_name 2])...([tournament_name n t_id][tournament_name n])`

Where:

1. `[num_tournaments]` = `n` is `sizeof(unsigned short)`, the number of (tournament id,
   tournament name) pairs in this file. The size of the array, if you will.
2. `([tournament_name 1 t_id][tournament_name 1])` is `sizeof(unsigned short) +
   MAX_NAME_LEN + 1` bytes that form a pair of data on a player, compromised of
   an unsigned short representing that tournaments global id, followed by
   `MAX_NAME_LEN + 1` characters containing the tournament's name.

**Note:** tournament id and name pairs are ordered alphabetically by tournament
name, allowing for fast conversion (binary search) from tournament name to
tournament id.

### Tournament ID File Format

`[num_tournaments][tournament_name 1][tournament_name 2]...[tournament_name n]`

Where:

1. `[num_tournaments]` = `n` is `sizeof(unsigned short)`, the number of
   tournament names in this file. The size of the array, if you will.
2. `[tournament_name x]` is `MAX_NAME_LEN + 1` bytes that
   are `MAX_NAME_LEN + 1` characters containing the tournament's name.

**Note:** tournament names are indexed by their global id for fast (linear)
conversion from tournament id to tournament name.

### Season File Format

`[latest_season_id]`

Where:

1. `[latest_season_id]` is the latest season id used by the system.
