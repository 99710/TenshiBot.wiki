This page details how to run your own instance of Tenshi and modifiy Tenshi's code

Note: If you just want to add Tenshi to your server then use the <a href="https://discordapp.com/oauth2/authorize?client_id=252442396879486976&scope=bot&permissions=67161152">invite link.</a>

## Requirements
* Python 3.7+
* Windows/Linux (Probably also works on MacOS, not tested)
* 256MB RAM (Less than 1k servers on non GUI Debian, Ram scales with server count)
* 500MB disk space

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

`./update_requirements_linux.sh` (or run `python3.7 -m pip install -r requirements.txt` if you don't like running random sh files)

`cd ..`

`python3.7 Tenshi.py`

## [Windows] Running Tenshi for the first time

Run `update_requirements_win.bat` in the update folder

Run `Tenshi.py`

(Tenshi is configured to run in debug mode by default on a windows system, you can disable this by changing `win_dir_check` in `Tenshi.py`)

## Adding commands

Tenshi uses standard discord.py rewrite syntax for commands


    @bot.command()
    async def ping(ctx):
        await ctx.send('pong')


![ping](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/ping.PNG)




