This page details how Tenshi uses your data and how it's stored

## What data is collected?

**Command that was used** - Printed to the python console which is logged by crontab, gets sent to me in a DM if a command encounters an error

**User ID** - Collected for `messagedev` and `sendtweet` commands. Allows me to reply to your message or blacklist your id from using `messagedev` or `sendtweet` if their being abused

**User name** - Used to mark tweets sent using `sendtweet` and also sent with the `messagedev` command

**Server ID** - Collected for the `sendtweet` command, used to blacklist a server from the twitter command if the majority of the members there are abusing the command

**Server name** - Printed to the python console whenever Tenshi is added/kicked from a server

## How is this data stored?

The data is stored on a server hosted by OVH running Debian Linux.

Steps have been taken to prevent unauthorised access:

* Changing the SSH port from the default (21)
* Using a strong user password to prevent brute force login attacks
* Using VeraCrypt to protect stored data against potential OVH data breaches

## When is this data deleted?

Data stored on the server is deleted by a crontab job every reboot or every 7 days, You can check Tenshi's uptime by using the `about` command

## How do i opt out?

If you wish to not have your User or Server name/ID collected then don't use the `messagedev` or `sendtweet` commands

## What DM's look like

![error](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/dm_error.PNG)

![messagdev](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/dm_message.PNG)

![sendtweet](https://github.com/KawashiroDev/TenshiBot/raw/master/pics/wiki/dm_tweet.PNG)

## Third party privacy policies 

<a href="https://twitter.com/en/privacy">Twitter</a> - `sendtweet` 

<a href="https://gelbooru.com/tos.php">Gelbooru</a> - `safebooru`, `gelbooru` and image commands




