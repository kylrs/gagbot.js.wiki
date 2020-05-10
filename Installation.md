# Installing GaGBot
## Prerequisites
 - Install `git`
 - Install `node`, version 14.0.0 or later
 - Install `npm`
 
## Installation
  1. [Create a Discord Application and get a Bot Token](https://discord.com/developers/docs/intro#bots-and-apps)
  2. Invite the bot to your server.
  
  **In Git Bash:**
  
  3. Clone the repo
  
```
  cd /path/to/bot/repo
  git clone https://github.com/kylrs/gagbot.js.git
```
    
  4. Install the bot
  
```
  cd /gagbot.js
  npm install
```
    
  5. Create an environment variable named 'DISCORD_TOKEN', and set it to your bot's token.
  
  6. Run the bot. If all goes well, you'll see the modules being loaded, followed by a message that your bot has logged in to Discord.
  
```
  npm start
```

  7. You can test your bot using the `gb!ping` command in your server chat, which is included in the `core` module.
  
  8. [Configure GaGBot](https://github.com/kylrs/gagbot.js/wiki/Configuration)!