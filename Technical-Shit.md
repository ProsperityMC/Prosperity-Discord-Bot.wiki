## Files in main directory

- main.ts: entry point, contains events and loads config for commands and is fucking ugly
- register.ts: run to register slash commands, basically separate but it's vaguely related to this
- README.md: what does it fucking sound like
- yarn.lock: shows we use yarn not npm so you don't get confused
- config.json: config, in a json
- commands.json: commands, in a json
- .env (DO NOT COMMIT UNLESS YOU WANT TO GIVE PEOPLE YOUR BOT TOKEN): Contains secrets

## Files in `/commands`

- embed.ts: embeds embeds
- error.ts: errrrrrrrr-
- events.ts: not *actual* events, we're not co-ordinated enough for that, just server event shit
- index.ts: indexes everything (without saying it'll be '5 mins' and be 5 million)
- links.ts: the boring commands
- moderation.ts: all the fun commands
- ping.ts: pong
- playersOnline.ts: a) the only file with a capital letter in it, and b) code for `/players-online`
- seed.ts: a) what i put in your mother last night, and b) returns the seed for each server
- uptime.ts: nothing much, how 'bout you? 
- whitelist.ts: grants the ability for moderators to be lazy assholes and not go on the server