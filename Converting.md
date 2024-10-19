# Converting Brackets to Suitable Input for G2ME

# Table of Contents

* [Converting Challonge Brackets](#converting-challonge-brackets)
    * [Step 1: Configuring API Access](#step-1-configuring-api-access)
    * [Step 2: Acquiring Bracket Data and Adjusting it for G2ME](#step-2-acquiring-bracket-data-and-adjusting-it-for-g2me)
* [Converting Smash.gg Events](#converting-smashgg-events)


## Converting Challonge Brackets

One of the most useful parts of this project is that it works quite nicely with
Challonge, the free bracket site. To convert challonge brackets to input for
`G2ME`, we will use `convchallonge.py`, but before we use it, some manual
configuration must be done.

These days, challonge is not so lenient with people pinging its servers for
this-and-that.  To get the data we need for this program, we must submit a
proper API request to challonge. *This requires having a challonge account*, and
in some cases, it requires using the account that created the tournament.

### Step 0: Entering the Bracket Conversion Directory

First we'll enter the bracket conversion directory that contains all the
bracket conversion tools:

```bash
cd bracket_conversion/
```

### Step 1: Configuring API Access

You only have to do this once. Open up `convchallonge.py` in your favourite
text editor, and change lines 7 and 8 from:

```
user = "[your_challonge_username]"
key = "[your_api_key]"
```

To contain your actual username and actual api key. Please be careful, your api
key allows one to do **anything** your account could do when logged in,
including deleting brackets. *Do not share this file after making these
changes.* After filling in the info, lines 7 and 8 should look something like:

```
user = "UTSCSmash"
key = "Yfdjo82L8jfJYu8E3wb7fUr3WheFIrq5bQBiwla8"
```

### Step 2: Acquiring Bracket Data and Adjusting it for G2ME

With that done, all you have to do now is run the script with the url to the
bracket you want to convert, and the file path where the output will be
written. For example:

```
$ python convchallonge.py [challonge_url_here] [output_file_here]
$ cat [output_file_here]
"TheBestPlayer" "ABadPlayer" 3 0 28 3 2018
"AGoodPlayer" "AnOkayPlayer" 3 1 28 3 2018
"TheBestPlayer" "AGoodPlayer" 3 2 28 3 2018
```

Note that it surrounds every player tag with quotations marks. It
is recommended that you don't use player tags for storing player
data and rather use a player's first name and last name since
they are less prone to change. Here's what a recommended change
could look like when completed:

```
$ vim [output_file_here]
$ cat [output_file_here]
JohnSmith ZachStone 3 0 28 3 2018
AaronAardvark VictoriaSmith 3 1 28 3 2018
JohnSmith AaronAardvark 3 2 28 3 2018
```

**Note:** Challonge seemingly doesn't always get the date right. If this is
of importance to you, make sure to double check the date when
editing the file.

Once this is all done, you're ready to continue with `G2ME`!
If you'd like to add the data from this bracket *to the existing
player data in the system*, make sure to use the `-k` flag!


## Converting Smash.gg Events

This repo contains a file `dlsmashgg.js` which is a Node-based interactive
command line app that allows the user to convert all the events (brackets,
pools, etc.) at a tournament to `G2ME` compliant bracket file(s). The user
will have to install `node` and `npm`, and ensure they have all the app
dependencies by running `npm install` in the directory of this file.

### Step 0: Entering the Bracket Conversion Directory

First we'll enter the bracket conversion directory that contains all the
bracket conversion tools:

```bash
cd bracket_conversion/
```

### Step 1. Installing the Dependencies

```bash
# Install node.js and npm using your distribution's package manager. For Arch,
# it would look like this:
sudo pacman -S nodejs npm
```

With `node` and `npm` installed, we can install the specific `npm` dependencies
of the script by running the following in the bracket conversion directory:

```bash
npm install
```

### Step 2. Running the Interactive Bracket Converter

With all the dependencies installed, we can now run the interactive script:

```
$ node dlsmashgg.js
Please enter tournament identifier (Ex. "toronto-stock-exchange-20"):
```

The user must now provide the identifying portion of the tournament url. An
example is provided, which is associated with the smashgg url
`https://smash.gg/tournament/toronto-stock-exchange-20`

```
$ node dlsmashgg.js
Please enter tournament identifier (Ex. "toronto-stock-exchange-20"): some-tournament-5
```

Upon typing in the identifier and hitting enter, the user will be shown a list
of all the groups (brackets, pools, etc.) at the event, with their title. In
addition, the option `all` is provided, in case the user wants the data from
every group.

```
$ node dlsmashgg.js
Please enter tournament identifier (Ex. "toronto-stock-exchange-20"): some-tournament-5
    all
    1118894    Melee Singles: Pools
    1121654    Melee Singles: Pools
    1121655    Melee Singles: Pools
    1121656    Melee Singles: Pools
Please enter a group id or "all" (Ex. "1118894", "exit" to exit):
```

For this example, let's just get the data for the last pool in the list, 1121656.

```
$ node dlsmashgg.js
Please enter tournament identifier (Ex. "toronto-stock-exchange-20"): some-tournament-5
    all
    1118894    Melee Singles: Pools
    1121654    Melee Singles: Pools
    1121655    Melee Singles: Pools
    1121656    Melee Singles: Pools
Please enter a group id or "all" (Ex. "1118894", "exit" to exit): 1121656


"name1" "name2" 2 0 2 11 2019
"name3" "name4" 2 1 2 11 2019
"name5" "name6" 2 0 2 11 2019
"name7" "name2" 2 0 2 11 2019
"name1" "name6" 2 0 2 11 2019
"name3" "name5" 2 0 2 11 2019
"name7" "name4" 2 0 2 11 2019
"name2" "name6" 0 2 2 11 2019
"name1" "name3" 2 0 2 11 2019
"name7" "name6" 2 0 2 11 2019
"name4" "name5" 0 2 2 11 2019
"name2" "name3" 0 2 2 11 2019
"name7" "name5" 2 1 2 11 2019
"name6" "name3" 0 2 2 11 2019
"name4" "name1" 1 2 2 11 2019
"name7" "name3" 2 0 2 11 2019
"name5" "name1" 0 2 2 11 2019
"name4" "name2" 2 0 2 11 2019
"name7" "name1" 2 1 2 11 2019
"name5" "name2" 2 0 2 11 2019
"name6" "name4" 2 1 2 11 2019

Write output to file (Ex. "bracket.txt", "skip" to continue):
```

**Note:** every player tag or name is surrounded with quotations marks. Quotes
and spaces must be removed for `G2ME`. It is also recommended that you don't
use player tags for storing player data and rather use a player's first name
and last name since they are less prone to change.  This app attempts to
convert player ids to their names, as set on their smash.gg profile, but not
all users will have theirs set (or set correctly), so use with caution. If this
app could not get a participant's first name and last name, it will instead
output their tag.

The user is now prompted to provide a file path, where this data will be written.
If the user decides that they do not want to write the data anywhere, they can
simply type `skip`.

The user will then be prompted once again to enter a group id, or to exit,
allowing the user to keep using the tool to get the data from a select group
of brackets, if they so desire.

Once this is all done, you're ready to continue with `G2ME`!
If you'd like to add the data from this bracket to the existing
player data in the system, make sure to use the `-k` flag!
