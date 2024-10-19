# Walkthroughs and Examples

## Table of Contents

* [Loading the System with Data (via a bracket)](#loading-the-system-with-data-via-a-bracket)
* [Loading the System with Data (via a season)](#loading-the-system-with-data-via-a-season)
* [Getting Information from the Loaded System](#getting-information-from-the-loaded-system)
    * [1. Get the names of the events a given player has attended](#1-get-the-names-of-the-events-a-given-player-has-attended)
    * [2. Get the number of outcomes a player has been involved in](#2-get-the-number-of-outcomes-a-player-has-been-involved-in)
    * [3. Output a csv-style "spreadsheet" of player matchup data](#3-output-a-csv-style-spreadsheet-of-player-matchup-data)
    * [4. Store and calculate data using games rather than sets as the outcome unit](#4-store-and-calculate-data-using-games-rather-than-sets-as-the-outcome-unit)
    * [5. Output a given players full Glicko2 history](#5-output-a-given-players-full-glicko2-history)
    * [6. Create a ranking of players who have attended at least *x* events](#6-create-a-ranking-of-players-who-have-attended-at-least-x-events)
    * [7. Create a ranking of a specified list of players](#7-create-a-ranking-of-a-specified-list-of-players)
    * [8. Get a given player's head-to-heads/records against other players](#8-get-a-given-players-head-to-headsrecords-against-other-players)
    * [9. Print matchup data for all the players in the system](#9-print-matchup-data-for-all-the-players-in-the-system)
* [Using G2ME over the Network](#using-g2me-over-the-network)
    * [Connecting to the server from a client running on the same computer](#connecting-to-the-server-from-a-client-running-on-the-same-computer)
    * [Connecting to the server from a computer on the same local network](#connecting-to-the-server-from-a-computer-on-the-same-local-network)
    * [Connecting to the server from a computer not on the local network](#connecting-to-the-server-from-a-computer-not-on-the-local-network)
* [Using the GUI](#using-the-gui)


## Loading the System with Data (via a bracket)

In order to make meaningful use of `G2ME`, we first need to give it input from
which it can calculate Glicko2 data, head-to-heads, rankings, and so on. This
is accomplished by feeding `G2ME` a "bracket" (really just a series of outcomes
between players), or a series of brackets (called a season). For instance, we
could give G2ME a single elimination tournament of 4 players which could be
represented in a bracket file that looks like this:

```
TheBestPlayer ABadPlayer 3 0 28 3 2018
AGoodPlayer AnOkayPlayer 3 1 28 3 2018
TheBestPlayer AGoodPlayer 3 2 28 3 2018
```

(This file is provided in this repo as `examples/example1`)

Note the structure: `[p1name] [p2name] [p1score] [p2score] [day] [month] [year]`.  
We can then get `G2ME` to crunch the data by running the following command:

```
$ G2ME -b examples/example1
```

This creates 4 new files in `.players/` which store their respective Glicko2
data:

```
$ ls -1 .players/
ABadPlayer
AGoodPlayer
AnOkayPlayer
TheBestPlayer
```

The `G2ME` command also created some other data in `.data/`, but it won't be as
helpful to our understanding. We should note that as a user of `G2ME` we should
never have to manually edit the data in either directory.

At this point we have successfully stored both some calculated Glicko2 data, but also 
some non-Glicko2 data! The system is no longer empty, and we can perform other
operations.


## Loading the System with Data (via a season)

By default, `G2ME` erases all stored player data once a new bracket or season
are used as input for calculating data. This can be avoided by preceding a `-b`
flag with a `-k` flag, but running `G2ME -kb ...` repeatedly can quickly become
tedious. The solution is to use the `-B` flag in order to feed `G2ME` a season
file rather than a bracket file. A season file is a file where each line
is a file path to a bracket file. So for example,

Say after the bracket *example1*, there were 2 more brackets
*example2*, and *example3*. While you could run...

```
$ G2ME -b examples/example1
$ G2ME -kb examples/example2
$ G2ME -kb examples/example3
```

... the recommended way to do it is to create a season file and use that as
input instead. For example, a file named *ExampleSeason.sea* could have the
contents:

```
examples/example1
examples/example2
examples/example3
```

We could then run the season file as input:

```
$ G2ME -B ExampleSeason.sea
running "examples/example1" ...DONE
running "examples/example2" ...DONE
running "examples/example3" ...DONE
```

This becomes very useful when you want Glicko2 data of players over numerous
events, which is, let's face it, sort of a prerequisite for using Glicko2
meaningfully as any rating system will struggle under a lack of data.


## Getting Information from the Loaded System

Here are some common operations we may want to perform once the `G2ME` system
is populated with data.

### 1. Get the names of the events a given player has attended

```
$ G2ME -B TSE1ToTSE6
running "TSE1" ...DONE
running "TSE2" ...DONE
running "TSE3" ...DONE
running "TSE4" ...DONE
running "TSE5" ...DONE
running "TSE6" ...DONE
$ G2ME -A [player_name_here]
TSE1
TSE2
TSE3
TSE4
TSE5
TSE6
```

### 2. Get the number of outcomes a player has been involved in

```
$ G2ME -B TSE1ToTSE6
running "TSE1" ...DONE
running "TSE2" ...DONE
running "TSE3" ...DONE
running "TSE4" ...DONE
running "TSE5" ...DONE
running "TSE6" ...DONE
$ G2ME -c [player_name_here]
45
```

It looks like the player played 45 sets (or games, if `-g` was used).

### 3. Output a csv-style "spreadsheet" of player matchup data

```
$ G2ME -b examples/example1
$ G2ME -C
,ABadPlayer,AGoodPlayer,AnOkayPlayer,TheBestPlayer,
ABadPlayer,-,-,-,0-0-1,
AGoodPlayer,-,-,1-0-0,0-0-1,
AnOkayPlayer,-,0-0-1,-,-,
TheBestPlayer,1-0-0,1-0-0,-,-,
```

You can save the output of this command to a file, and open it in Excel (or
your favourite alternative) to make a clean spreadsheet of matchup data.

### 4. Store and calculate data using games rather than sets as the outcome unit

```
$ G2ME -g -b examples/example1
running "examples/example1" using games ...DONE
```

Preface any G2ME input command (`-b`, or `-B`) with `-g` to calculate the
Glicko2 numbers using game counts rather than set counts. This is **not**
recommended as most of the time, it has been found to produce less accurate
results and it is susceptible to players sandbagging.

### 5. Output a given players full Glicko2 history

```
$ G2ME -b examples/example1
$ G2ME -h TheBestPlayer
TheBestPlayer  ABadPlayer   1662.3  290.3  0.060000  3-0  28/3/2018  example1
TheBestPlayer  AGoodPlayer  1791.9  247.5  0.060000  3-2  28/3/2018  example1
```

Pretty self-explanatory. The rating numbers represent their rating after the
given outcome. In this example, TheBestPlayer's rating was 1662.3 *after*
they won over ABadPlayer.

### 6. Create a ranking of players who have attended at least *x* events

```
$ G2ME -B ExampleSeason.sea
running "examples/example1" ...DONE
running "examples/example2" ...DONE
running "examples/example3" ...DONE
$ G2ME -m [x_here] -O
```

Same output as `G2ME -O`, but it only includes players who have attended
at least (`>=`) *x* events.

### 7. Create a ranking of a specified list of players

```
$ vim [filter_file_here]
$ cat [filter_file_here]
TheBestPlayer
$ G2ME -b examples/example1
$ G2ME -f [filter_file_here] -O
TheBestPlayer  1791.9  247.5  0.05999983
```

Same output as `G2ME -O`, but it only includes players whose name matches
one of the lines in `[filter_file_here]`.

### 8. Get a given player's head-to-heads/records against other players

```
$ G2ME -R AGoodPlayer
AGoodPlayer vs AnOkayPlayer = 1-0-0
AGoodPlayer vs TheBestPlayer = 0-0-1
```

Once again, pretty self-explanatory. Just outputs a players
record against every player they've played so far.

### 9. Print matchup data for all the players in the system

```
$ G2ME -M
                ABadPlayer   AGoodPlayer   AnOkayPlayer   TheBestPlayer
   ABadPlayer   -            -             -              0-0-1
  AGoodPlayer   -            -             1-0-0          0-0-1
 AnOkayPlayer   -            0-0-1         -              -
TheBestPlayer   1-0-0        1-0-0         -              -
```


## Using G2ME over the Network

### Connecting to the server from a client running on the same computer

If you want to connect to `G2ME-server` from the same computer the server
is running on, then you simply need to use `127.0.0.1` as the address. For
example, first we start the server:

```
$ ./G2ME-server -p 4567
```

```
$ ./G2ME-client -a 127.0.0.1 -p 4567 -h TheBestPlayer
```

This sort of communication between two processes on the same computer is
typically only used for testing.

### Connecting to the server from a computer on the same local network

If you want to connect to `G2ME-server` from a computer that is on the same
local network as the server , then we need to use the server's IP address in
our client requests. For example, first let's find the server's IP:

```
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eno2: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 00:d8:61:59:63:2a brd ff:ff:ff:ff:ff:ff
    altname enp0s31f6
3: wlo1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether a4:c3:f0:78:d3:4f brd ff:ff:ff:ff:ff:ff
    altname wlp0s20f3
    inet 10.88.111.10/24 brd 10.88.111.255 scope global dynamic noprefixroute wlo1
       valid_lft 44791sec preferred_lft 44791sec
    inet6 fe80::a10f:c8b4:28a5:eb86/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

Here we see the `inet` value for `wlo1` is specified, is non-`127.0.0.1`.
Further, I happen to know that for this machine, this is the network device
through which it accesses the network. Therefore the local IP address of the
server is `10.88.111.10`. We can now start the server...

```
$ ./G2ME-server -p 4567
```

... and from our other computer, request some data:

```
$ ./G2ME-client -a 10.88.111.10 -p 4567 -h TheBestPlayer
TheBestPlayer  ABadPlayer   1662.3  290.3  0.060000  3-0  28/3/2018  example1
TheBestPlayer  AGoodPlayer  1791.9  247.5  0.060000  3-2  28/3/2018  example1
```

### Connecting to the server from a computer not on the local network

[needs to be tested]


## Using the GUI

To launch the Java GUI you can run:

```
$ java -jar java_gui/out/artifacts/graphicalG2ME.jar
```

### Settings tab

Once the GUI appears, it should show the "Settings" tab. Make sure everything is
configured correctly, bearing in mind both that if any of the filepaths are
red, they need to be changed and that there is a button which will attempt to
auto-configure these values. Click the "Save" button if you or the
auto-configuration changed anything, and you should be ready to use the G2ME
through the GUI.

### Power Rankings tab

You can generate a power ranking (i.e. an ordered list of players from highest
to lowest Glicko2 rating) in the "Power Rankings" tab. You can specify a
minimum number of events a player must have attended before they can appear on
the list (just like the `-m` flag) through the spinner, as well as hand
selecting which players can appear in the list by specifying a filter file
(just like the `-f` flag) via the "Browse for Filter File..." button. Provided
there is data in the G2ME system, you can then produce the ratings list by
clicking the "Generate Power Rankings" button.

### Player Info tab

On the "Player Info" tab, you can produce information about individual players.
Selecting one player, the types of information that can be produced include: a
list of all the outcomes in their Glicko2 history, a list of their
head-to-heads against other players, a list of the events they have attended,
and the number of events they have attended. On top of this, this tab can also
produce information about many players at once, such a table or CSV of the
head-to-heads of many (by default, all) players in the system. Selecting 1 of
the 6 radio buttons on this tab will determine what information will be output.

For any of the first 4 options, you must also select a player name from the
list in the bottom right. If there are no players to choose from there, then
the GUI has not been configured correctly in the "Settings" tab, or there is no
data in the G2ME system. You can also search the player list with the text
field above the list (Note: the search will return only names that begin with
the exact substring that you enter).

Selecting one of the last 2 options will disable the player name list, as it
does not target any one player in specific. To generate the information for
these 2 options simply click the "Refresh" button. You can specify a minimum
number of events a player must have attended before they can appear in the
table or CSV the list (just like the `-m` flag) through the spinner, as well as
hand selecting which players can appear in the table or CSV by specifying a
filter file (just like the `-f` flag) via the "Browse for Filter File..."
button.

### Run Brackets tab

Here you can produce data for the G2ME system by running seasons or brackets.
You can type out a bracket or season and then in the main text box and then use
the "Save As..." button to save the file somewhere before running it. You can
also use the "Open..." button to open up a season or bracket file for editing.

You can then run a bracket or season by clicking the "Run Bracket..." or "Run
Season..." buttons and selecting a bracket or season file, respectively. G2ME's
output will appear in the log at the bottom of the tab letting you know of any
errors.
