# G2ME-client Usage

# Table of Contents

* [G2ME-client Usage](#g2me-client-usage)
	* [The 'a' flag](#the-a-flag)
	* [The 'C' flag](#the-C-flag)
	* [The 'h' flag](#the-h-flag)
	* [The 'M' flag](#the-M-flag)
	* [The 'O' flag](#the-O-flag)
	* [The 'p' flag](#the-p-flag)
	* [The 'R' flag](#the-R-flag)


## G2ME-client Usage

### The 'a' flag

This flag takes an argument of an IP address, specifying the address of the
machine running `G2ME-server` that we would like to reach. This flag
**must** be specified.

### The 'C' flag

This flag takes no arguments and asks the server to return a CSV of all the
head-to-heads of all the players in the system on the server.

### The 'h' flag

This flag takes an argument of a player name whose Glicko2 outcome history will
be returned by the server, provided they exist in the G2ME data on the server.

### The 'M' flag

This flag takes no arguments and asks the server to return a table of all the
head-to-heads of all the players in the system on the server.

### The 'O' flag

This flag takes no arguments and asks the server to return an ordered list of
players in their system, ranked from highest Glicko2 rating to lowest.

### The 'p' flag

This flag takes an argument of a port number, specifying the port through which
the server should be accessed. This flag **must** be specified.

### The 'R' flag

This flag takes an argument of a player name whose records (i.e., their
head-to-heads) will be returned by the server, provided they exist in the G2ME
data on the server.
