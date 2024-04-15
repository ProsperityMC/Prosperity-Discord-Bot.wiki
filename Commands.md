# Commands

## `/apply`

### Purpose

Sends a link to https://prosperitymc.net/apply/

### Permissions

Any

### Arguments

None

## `/ban`

### Purpose

Bans a user

### Permissions

Kick & Ban Members

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
user | User | True | The user to ban
reason | String | False | The reason for the ban (otherwise “No Reason Given”)
delete-messages | Number | False | The no. of days of messages to delete (otherwise 0)

## `/bot-info`

### Purpose

Sends a link to the GitHub Repository for the bot (see Preface for link)

### Permissions

None

### Arguments

None

## `/embed preview`

### Purpose

Send an embed back to the user privately

### Permissions

None

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
embed | String | True | Valid JSON for a Discord Embed

## `/embed post`

### Purpose

Send an embed in the desired channel

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
embed | String | True | Valid JSON for a Discord Embed
channel | Channel | True | The channel to send the embed in

## `/error-messages channel`

### Purpose

Change the channel bot error messages are sent in

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
channel | Channel | True | The channel to send error messages in

## `/error-messages toggle`

### Purpose

Toggle on/off the error messages from the bot

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

None

## `/github`

### Purpose

Sends a link to the GitHub Repository

### Permissions

None

### Arguments

None

## `/god-armor`

### Purpose

Sends a link to Melon’s post about the best way to enchant armor

### Permissions

None

### Arguments

None

## `/hibye`

### Purpose

Sends the most-used GIF in the server

### Permissions

None

### Arguments

None

## `/kick`

### Purpose

Kicks a member from the server

### Permissions

Kick/Ban Members

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
user | User | True | The Discord user to kick
reason | String | False | The reason for the kick

## `/leave set-channel`

### Purpose

Set the channel for leave messages to be sent in

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
channel | Channel | True | The channel to send leave messages in

## `/leave set-message`

### Purpose

Set the leave message

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
message | String | True | The leave message to send

## `/leave toggle`

### Purpose

Toggle on/off leave messages

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

None

## `/link`

### Purpose

Link a Discord Account and a Minecraft Account

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
mc-user | String | True | The Minecraft username to link
discord-user | User | True | The Discord user to link

## `/map`

### Purpose

Sends a link to the live map

### Permissions

None

### Arguments

None

## `/ping`

### Purpose

Calculate Client and Web Socket Ping

### Permissions

None

### Arguments

None

## `/players-online`

### Purpose

List the players online on a specific server

### Permissions

None

### Arguments

Argument | Type | Required? | Description | Choices
-- | -- | -- | -- | --
server | String | True | The server to list the players online | “Survival”, “Creative”

## `/seed`

### Purpose

Sends the seed for the server

### Permissions

None

### Arguments

Argument | Type | Required? | Description | Choices
-- | -- | -- | -- | --
server | String | True | The server to list the seed for | “Survival”, “Creative”

## `/spacebar`

### Purpose

Sends information on the use of the spacebar

### Permissions

None

### Arguments

None

## `/specs`

### Purpose

Sends the “specs” of the server

### Permissions

None

### Arguments

None

## `/tryit`

### Purpose

Sends a solution to common problems

### Permissions

None

### Arguments

None

## `/uptime`

### Purpose

Send the uptime of a specific service

### Permissions

None

### Arguments

Argument | Type | Required? | Description | Choices
-- | -- | -- | -- | --
service | String | True | The service to fetch the uptime of | “Survival”, “Creative”, “Discord Bot”, “API”

## `/welcome set-channel`

### Purpose

Set the channel for welcome messages

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
channel | Channel | True | The channel to send welcome messages in

## `/welcome set-message`

### Purpose

Set the welcome message

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
message | String | True | The welcome message to send

## `/welcome toggle`

### Purpose

Toggle on/off welcome messages

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

None

## `/whitelist add`

### Purpose

Manually add someone to the whitelist

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
mc-user | String | True | The Minecraft username to add to the whitelist
discord-user | User | False | The Discord user to link to the User

## `/whitelist remove`

### Purpose

Manually remove someone from the whitelist

### Permissions

Kick/Ban Members (*de facto* the moderation team)

### Arguments

Argument | Type | Required? | Description
-- | -- | -- | --
mc-user | String | False | The Minecraft username to remove from the whitelist
discord-user | User | False | The Discord user to remove from the whitelist

*Note: If both are not specified, an error message is returned*

## `/world-age`

### Purpose

Send the current survival world age

### Permissions

None

### Arguments

None