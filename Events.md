## 'guildMemberAdd' (New Join)

Sends a message in a specified channel, with substitution of values in the join message (ONLY in description if using embed)

## 'interactionCreate' (Running a slash command)

If it's a valid command, go through the fuck-ugly switch statement to get it because 'performance' (there *are* better ways to do this which will be implemented soon(tm)

## 'guildMemberRemove' (Someone Leaves)

Sends a request to the API for the user who left, then sends a message in the specified channel with substitution (ONLY in description if using embed)

## 'ready' (When the bot loads)

Log it's loaded and get the error channel