This page details how Tenshi uses your data and how it's stored

## What data is collected?

**Command that was used** - Printed to the python console, gets sent to me in a DM if a command encounters an error. 

**User ID** - Collected for `messagedev` and `sendtweet` commands. Allows me to reply to your message or blacklist your id from using `messagedev` or `sendtweet` if their being abused

**User name** - Used to mark tweets sent using `sendtweet` and also sent with the `messagedev` command

**Server ID** - Collected for the `sendtweet` command, used to blacklist a server from the twitter command if the majority of the members there are abusing the command

**Server name** - Printed to the python console whenever Tenshi is added/kicked from a server

## How is this data stored?

The data is stored on a VPS hosted by OVH running Debian Linux.

## When is this data deleted?

Command logs are deleted every server reboot

## How do i opt out?

If you wish to not have your User or Server name/ID collected then don't use the `messagedev` or `sendtweet` commands

## Examples

![command logs](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/console.PNG)

![error](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/dm_error.PNG)

![messagdev](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/dm_message.PNG)

![sendtweet](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/dm_tweet.PNG)

## Third party privacy policies 

<a href="https://twitter.com/en/privacy">Twitter</a> - `sendtweet` 

<a href="https://gelbooru.com/tos.php">Gelbooru</a> - `safebooru`, `gelbooru` and image commands




