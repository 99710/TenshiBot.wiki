This page details how to modifiy Tenshi's code and run your own instance of Tenshi

Note: This is intended for users who want to modifiy Tenshi's code, if you just want to add Tenshi to your server then use the <a href="https://discordapp.com/oauth2/authorize?client_id=252442396879486976&scope=bot&permissions=67161152">invite link.</a>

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
* TenshiBot/Tokens/twitter_access.txt - Twitter token
* TenshiBot/Tokens/twitter_access_secret.txt - Twitter token
* TenshiBot/Tokens/twitter_consumer.txt - Twitter token
* TenshiBot/Tokens/twitter_consumer_secret.txt - Twitter token
* TenshiBot/Tokens/cleverbot.txt - Cleverbot Token
* TenshiBot/Tokens/dbl_api.txt - Discord bot list/Top.gg API token

## [Linux] Running Tenshi for the first time
Run these commands in a terminal from the TenshiBot folder

`cd Update`

`sudo chmod +x update_requirements_linux.sh`

`./update_requirements_linux.sh`

`cd ..`

`python3.7 Tenshi.py`

