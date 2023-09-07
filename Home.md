Welcome to Blanco's wiki!

# Deployment

If you're looking to deploy Blanco, head over to [Prerequisites](https://github.com/jareddantis-bots/blanco-bot/wiki/Prerequisites) to make sure you're ready to deploy Blanco, then proceed to [Configuration](https://github.com/jareddantis-bots/blanco-bot/wiki/Configuration) and [Deployment](https://github.com/jareddantis-bots/blanco-bot/wiki/Deployment).

Once the bot is up and running, invite it to your server with the following link, replacing `CLIENT_ID` with your bot's client ID:

```
https://discord.com/api/oauth2/authorize?client_id=CLIENT_ID&permissions=277036943360&scope=applications.commands%20bot
```

This gives the bot the `bot` and `applications.commands` scopes, along with the following permissions:

- Send Messages
- Send Messages in Threads
- Embed Links
- Use Slash Commands
- Connect
- Speak
- Deafen Members (optional; Blanco uses this to deafen himself)

Then hop into a voice channel and hit `/play` to get started!