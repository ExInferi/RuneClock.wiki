### Help
`help [command]`  

Send all commands in DM. Give a command as argument for more specific help send in current channel.

### Ping 
`ping | latency | delay `  

Pings the bot to check latency.

### Status
`status | info`  

Returns the bot's current status.

### Uptime
`uptime`  

Uptime statistics from last month.

### Servercount
`servercount | servers | guilds | guildcount`  

Returns the amount of servers that the bot is currently in.

### Invite
`invite`  

Get an invite link to invite RuneClock to your servers.

### Support
`support | server`   

Provides an invite link to the RuneClock support server.

### Donate
`patreon | donate`   

Provides a link to the RuneClock Patreon page where you can donate to help support ongoing development on RuneClock.

### Git
`git | github`   

Returns the link to the GitHub repository of this bot.

### Online 
`online [member] [type]`  

Notify next time a user comes online.  
Arguments:_ member (mention, id, name), (optional: int type [1-4])_  
Type 1: (default) notify when status changes to online  
Type 2: notify when status changes to anything but offline  
Type 3: notify when status changes to idle or online (i.e. type 2 excluding dnd)  
Type 4: notify when member goes offline  
Type 1-3 also trigger when the member sends a message

### Setnick
`setnick | changenick | nick [userName]`  

Changes the user's nickname.  
Arguments: _nickname_  
If no nickname is given, your nickname will be removed.  
Constraints: _nickname must be a valid RSN_

### Randomcolour
`randomcolour | randomcolor `  

Generates a random hex colour.

### Flipcoin
`flipcoin | flip | coin | coinflip`  
  
Flips a coin, which will land on _heads_ or _tails_.

### Roll
`roll | dice [sides] [num]`  
  
Rolls a dice. Default amount of sides is 6, default number of dice is 1.   

### Rps
`rps [rock | paper | scissors]`  
  
Play rock, paper, scissors against RuneClock.

### Poll
`poll | strawpoll [hours] [options]`  
  
Create a poll in which users can vote by reacting. 
Poll duration can vary from 1 hour to 1 week (168 hours).
Options must be separated by commas.

### Weather
`weather | forecast [location]`  
  
Get the weather condition, temperature and wind speed for set location.

### Serverinfo
`serverinfo`  
  
Lists the owner, region and amount of channels, members and roles in the current server.

### Whois
`whois [discordUsername]`  
  
Returns the status, server join date, join position, discord join date, roles and permissions on set user.  

### Quote   
`quote [message_ID`

Quotes a message from a given message ID. Requires permission to delete messages and embed links in private channels.

### Lipsum
`lipsum | lorem | ipsum | loremipsum [words] [paragraphs]`  
  
Generate random Lorem Ipsum text. Default amount of paragraphs is 1.

### Shorten
`shorten [url]`
  
Shorten a URL using [is.gd](https://is.gd).

### Id
`id [input]`  

Get the ID of a discord object.  
It is best to provide a mention to ensure the right object is found.  
Supports: _channels, roles, members, emojis, messages, guild_.  

### Poll
`poll | strawpoll [hours] [options]`  
  
Create a poll in which users can vote by reacting.  
Poll duration can vary from 1 hour to 1 week (168 hours).  
Options must be separated by commas.  

### Close
`close [pollMsg_id]`  
  
Close set poll and show the results. 

## Timer <!-- Really wish this category was called Timey-wimeys-->

### Timer
`timer | reminder | remind | remindme [time] [unit] [msg]`  

Lets the user set a timer.  
Arguments: _time, unit (optional, default m), message (optional)._  
Constraints: _time can range from 1 s to 24 h. Unit can be s, m, h._  
Please note that timers will be lost if the bot is restarted or goes down unexpectedly.  
Don't forget to surround your inputs with "quotation marks" if they contain spaces.

### Timezone
`tz | timezone [timezone]`  

Check the time in a given timezone.

### Settimezone
`settimezone [tz_or_loc]`  

Set your personal timezone.  
This timezone will be shown (among others) when you use the `worldtime` command.

### Worldtime
`worldtime [time]`  

Convert a given time in UTC to several timezones across the world.

## Mathematics

### Units
`units`  

List of units supported by convert command.

### Scientific
`scientific | sci [number]`  

Convert a number literal to scientific notation and vice versa.

### Math
`math [formulas]`  

Calculates the result of a given mathematical problem.  
**Supported operations:**  
Basic: _+, -, *, /_   
Modulus: _%_ or _mod_  
Powers: ^  
Square roots: _sqrt()_  
Logarithms: _log(,[base]) (default base=e)_  
Absolute value: _abs()_  
Rounding: _round(), floor(), ceil()_  
Trigonometry: _sin(), cos(), tan() (in radians)_  
Parentheses: ()
Constants: _pi, e, phi, tau, etc..._  
Complex/imaginary numbers: _i_  
Infinity: _inf_  
Sum: _sum(start, end, f(x)) (start and end inclusive)_  
Product: _product(start, end, f(x)) (start and end inclusive)_  

### Graph
`graph | plot [start] [end] [formulas]`  

Plots a given mathematical function  
Arguments: _start, end, f(x)_  
**Supported operations:**  
_Basic, Modulus, Powers, Square roots, Logarithms, Absolute value, Rounding, Trigonometry, Parentheses, Constants_  
Example: `graph -10 10 x`

### Convert
`convert [value] [unit] [new_unit]`  

Converts given unit to new unit.  
Default value = 1