All configuration files are in `user/`.

# .env
|Setting|Required?|Info|
|-------|---------|----|
|TOKEN|**yes**|Discord Token|
|ARCHIVES_KEY|if using web archives|Secret API key for DiscordTickets-Portal|
|DB_HOST|if using MySQL|`server[:port]` for mySQL server|
|DB_NAME|if using MySQL| Database name|
|DB_USER|if using MySQL| Database user|
|DB_PASS|no| Database password|


# config.js

**Important:** You **must** set values (Discord IDs) to any empty options (other than where a feature is disabled).

|Setting|Default|Info|
|-------|-------|----|
||||
||||
||||

## prefix
| | |
|-|-|
|default|`-`|
|info|command prefix|

## name
| | |
|-|-|
|default|`DiscordTickets`|
|info|name of bot, used in log files and errors messages|

## activities
| | |
|-|-|
|default|`['-new', 'with tickets', 'for new tickets']`|
|info|array of activities, ` \| -help` will be appended (with correct prefix)|

## activity_type
| | |
|-|-|
|default|`['PLAYING', 'PLAYING', 'WATCHING']`|
|info|Corrosponds with activites above|

## colour
| | |
|-|-|
|default|`#009999`|
|info|Colour for embeds|

## err_colour
| | |
|-|-|
|default|`#E74C3C`|
|info|Colour for error embeds|

## cooldown
| | |
|-|-|
|default|`3`|
|info|Number of seconds for command cooldown|

## guild
| | |
|-|-|
|default||
|info|**REQUIRED:** ID of your guild|

## staff_role
| | |
|-|-|
|default||
|info|**REQUIRED**: ID of your support team role|

## tickets
### tickets.category
| | |
|-|-|
|default|``|
|info||

### tickets.send_img
| | |
|-|-|
|default|``|
|info||

### tickets.ping
| | |
|-|-|
|default|``|
|info||

### tickets.text
| | |
|-|-|
|default|``|
|info||

### tickets.pin
| | |
|-|-|
|default|``|
|info||

### tickets.max
| | |
|-|-|
|default|``|
|info||


## transcripts
### transcripts.text
| | |
|-|-|
|default|``|
|info||

#### transcripts.text.enabled
| | |
|-|-|
|default|``|
|info||

#### transcripts.text.keep_for
| | |
|-|-|
|default|``|
|info||

### transcripts.web
| | |
|-|-|
|default|``|
|info||

#### transcripts.web.enabled
| | |
|-|-|
|default|``|
|info||

#### transcripts.web.server
| | |
|-|-|
|default|``|
|info||


## panel
### panel.title
| | |
|-|-|
|default|``|
|info||

### panel.description
| | |
|-|-|
|default|``|
|info||

### panel.reaction
| | |
|-|-|
|default|``|
|info||


## storage
### storage.type
| | |
|-|-|
|default|``|
|info||


## logs
### logs.files
| | |
|-|-|
|default|``|
|info||

#### logs.files.enabled
| | |
|-|-|
|default|``|
|info||

#### logs.files.keep_for
| | |
|-|-|
|default|``|
|info||

### logs.discord
| | |
|-|-|
|default|``|
|info||

#### logs.discord.enabled
| | |
|-|-|
|default|``|
|info||

#### logs.discord.channel
| | |
|-|-|
|default|``|
|info||

## debug
| | |
|-|-|
|default|``|
|info||

## updater
| | |
|-|-|
|default|``|
|info||
