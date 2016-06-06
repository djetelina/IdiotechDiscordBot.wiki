# User Guide
## For Idiotech's Discord Bot

### Command syntax
Every command starts with `!`, then comes the main `command`. Some commands can also have subcommands. 
After that, use arguments, if the commands wants some from you.

Final command with subcommand and argument then looks like `!command subcommand MyArgument`

#### !help
Whenever you are lost and don't want to open this guide, use `!help command` or `!help command subcommand`!

### Command categories

| Category      | Description   |
| ------------- |:-------------:|
| General       | Informational links and general commands like !time |
| Games         | Center for community games and various games-related commands |
| Giveaways     | Category that handles giveaways on #giveaways channel |
| Stats         | For all statistics (not much is being tracked, don't worry |
| Versioning    | Information about bot's version and changes |

### General

#### !time

Shows local time in San Francisco, New York, London and Sydney

Subcommands:

Subcommand | Result
-----------|--------
advanced   | Shows UTC positions next to local times
ny         | Shows only New York and it's UTC position
sydney     | Shows only Sydney and it's UTC position
perth      | Shows only Perth and it's UTC position
sf         | Shows only San Francisco and it's UTC position
london     | Shows only London and it's UTC position

#### !github, !reddit, !twitter

These commands show links to this bot's github, /r/idiotechgaming and Idiotech's twitter

#### !twitch

Links to Idiotech's twitch channel. If stream is online, shows number of viewers and game played

#### !youtube

Links to latest video by Idiotech

#### !facebook

Links to Idiotech's Facebook and shows newest facebook post

#### !rules

Points everyone in the channel to #rules room

### Games

#### !game

Lists people currently playing games within the community

Please remember to always close the game after you're done with your gaming session!

Subcommand | Arguments | Result
-----------|-----------|--------
open       | gamename  | Open a community game
description|    -      | Provide a description for your opened community game
close      |    -      | Close your community game
join       | gamename  | Joins a community game
leave      |    -      | Leaves a community game you were playing

##### Example

I want to get an Overwatch group going, I'll use these commands:

`!game open Overwatch (EU)` - I specified EU, because I want it to be clear on first glance

`!game description Add me on Battle.net (iScrE4m#2299) and whisper to me on there!`

Now everyone who does `!game join Overwatch (EU)` will get a PM from the bot: `You joined test, here's information by iScrE4m: Add me on Battle.net (iScrE4m#2299) and whisper to me on there!`

#### !overwatch <region> <battletag>

Fetches overwatch stats of player with specified battletaged on specified region. Please note that battletag is case sensitive!

![!overwatch result](http://i.imgur.com/yGmuNrg.png)

#### !release

List of games and countdown until their releases.

You can also provide additional argument, the bot will check if any of the games start with the argument you provided and lists only those

![!release result](http://i.imgur.com/Ng6aESo.png)

#### !steam

Checks the availability of Steam servers

TODO: Giveaways, Stats, Versioning