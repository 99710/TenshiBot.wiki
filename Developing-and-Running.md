This page details how to run your own instance of Tenshi and modifiy Tenshi's code

Note: If you just want to add Tenshi to your server then use the <a href="https://discordapp.com/oauth2/authorize?client_id=252442396879486976&scope=bot&permissions=67161152">invite link.</a>

## Requirements
(Tenshi will likely run fine on worse hardware than whats listed here)
* Python 3.8+
* Windows/Linux (Probably also works on MacOS, not tested)
* 256MB RAM (non GUI Debian) / 1.5GB RAM (stock ubuntu with GUI) (RAM scales with server count)
* 500MB free disk space

## Before running
Create the following files:

**Required**
* TenshiBot/Tokens/tenshi_production.txt - Main token
* TenshiBot/Tokens/tenshi_debug.txt - Debug account token, Can be the same token as the main one

**Optional (create but leave empty if not using)**
* TenshiBot/Tokens/iku.txt - Token for iku.py
* TenshiBot/Tokens/github.txt - Github token used for update checking features
* TenshiBot/Tokens/twitter_access.txt - Twitter token
* TenshiBot/Tokens/twitter_access_secret.txt - Twitter token
* TenshiBot/Tokens/twitter_consumer.txt - Twitter token
* TenshiBot/Tokens/twitter_consumer_secret.txt - Twitter token
* TenshiBot/Tokens/cleverbot.txt - Cleverbot Token
* TenshiBot/Tokens/dbl_api.txt - Discord bot list/Top.gg API token

Change `ownerid` in `Tenshi.py` to your discord account ID, Tenshi uses this to DM you on startup/events and allows you to run owner commands

## [Linux] Running Tenshi for the first time
Run these commands in a terminal from the TenshiBot folder

`cd Update`

`sudo chmod +x update_requirements_linux.sh`

`./update_requirements_linux.sh` (or run `python3 -m pip install -r requirements.txt` if you don't like running random sh files)

`cd ..`

`python3.8 Tenshi.py`

## [Windows] Running Tenshi for the first time

Run `update_requirements_win.bat` in the update folder

Run `Tenshi.py`

(Tenshi is configured to run in debug mode by default on a windows system, you can disable this by changing `win_dir_check` in `Tenshi.py`)

## Management commands (as of 2.5.8)

All of these commands require you to be the owner to run.

| Command                | Description                                                         |
|------------------------|---------------------------------------------------------------------|
| update                 | command to update Tenshi from this github, doesn't work             |
| restart                | executes "reboot.sh", silently fails if a non owner runs this       |
| vpsreboot              | executes "sudo reboot", reboots whole server                        |
| vpsreboot_u            | updates all pip modules then reboots server, hasn't been updated    |
| update_pycord          | executes "pycord_update.sh" in the update folder                    |
| setstatus_stream       | sets tenshi's current game with a streaming status                  |
| setstatus              | sets tenshi's current game with a normal status                     |
| setname                | sets tenshi's account name, doesn't work on a verfied bot           |
| setnick                | sets tenshi's current server nickname                               |
| setavatar              | sets tenshi's avatar to a local png file                            |
| shuffleavatar          | chooses a new avatar from /avatars/normal/                          |
| cirnomode              | sets tenshi's avatar to a cirno image, used on cirno day            |
| tenkomode              | reshuffles tenshi's avatar and resets tenshi's status               |
| yeetserver             | makes tenshi leave a specific server                                |
| delmsg                 | makes tenshi delete a specific message, needs manage message perms  |
| console                | runs a command on the host system, can cause tenshi to freeze       |
| posttweet              | admin twitter command                                               |
| messageuser            | sends a message to a user, users can reply using messagedev         |


## Debug commands (as of 2.5.8)

Commands listed here were added for testing a specific feature during development and don't serve any function to an end user.

| Command                | Description                                                         |
|------------------------|---------------------------------------------------------------------|
| ldtest                 | language detection module test                                      |
| dmtest                 | sends you a DM                                                      |
| playsound              | plays maxi3dx+ entry theme using playsound                          |
| dumpserverid           | sends the id of the current server                                  |
| nestedreacttest        | command to test nested reacts for multi level  interaction          |
| typingtest             | command to test tenshi showing she's typing, doesn't work           |
| nsfwtest               | command to check if a channel is set as nsfw or not                 |
| permstest              | tests if tenshi has certian permissions, currently set to admin     |
| ping2                  | responds with "pong", it's named ping2 to not clash with other bots |
| errortest              | intentionally broken command, should dm you with an errror          |
| accdatetest2           | used to test account date comparison code used in twitter command   |
| bantest                | bans and then unbans you from the current server                    |
| kickme                 | kicks you from the current server                                   |
| tenko_ai               | old cleverbot command                                               |
| tenko_ai2              | old cleverbot command                                               |
| sendtweet2             | twitter command using a different cooldown system, doesn't work     |
| dumptwitterinfo        | sends twitter account info                                          |
| censortest             | tests profanity filter module used in the twitter command           |
| censortestascii        | tests profanity filter module + non ascii strip function            |
| extendedcensortest     | tests profanity filter extended mode, doesn't work                  |
| asciitest              | tests non ascii strip code                                          |
| sendtweet_j            | japanese twitter command                                            |
| testimage              | landscape test image, shows a tenshi fumo next to a toughbook       |
| testimage2             | portrait test image, shows a kaga neso on a konami arcade board     |
| testimage3             | broken                                                              |
| testimage4             | broken                                                              |
| genquery               | sends the query that tenshi uses for character images               |
| genquery2              | prints to console the query that tenshi uses for character images   |
| rsay                   | sends a message to a specific channel                               |


## Adding commands

Tenshi uses standard discord.py rewrite syntax for commands


    @bot.command()
    async def ping(ctx):
        await ctx.send('pong')


![ping](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/ping.PNG)


## Development recommendations

* Commands that allow users to specifiy things for Tenshi to say should not allow mentioning everyone or roles in case a server has given Tenshi admin permissions





