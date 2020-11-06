Note: This feature is experimental and may be disabled/changed at any time, Tenshi is not a replacement for a personal twitter account

## Using Twitter functionality
![twitter](https://github.com/99710/TenshiBot/blob/master/pics/wiki/twitter.PNG)

Twitter functionality allows users to send phrases and other things

`@TenshiBot sendtweet <tweet>` Afterwards confirm you want to the post the tweet and look on [Tenshi's Twitter page](https://twitter.com/HinanawiBot)

What you tweet is up to you but please be mindful of Twitter's rules https://help.twitter.com/en/rules-and-policies/twitter-rules

## Account/Server requirements
* Discord account needs to be more than a month old
* Your server needs at least 4 members
* Tenshi needs to be in the server for at least 2 days
* Your account needs to be in the server for at least 2 days

## Links in tweets
At this time no links are supported 

## Mentioning (@)
Mentioning accounts is unsupported to prevent abuse 

## Profanity
Profane words will be replaced with **** to comply with Twitter's policies 

https://help.twitter.com/en/rules-and-policies/abusive-behavior

**Intentionally trying to bypass the profanity/link filter may result in your Discord user ID being globally blacklisted from the bot**

## Why is the twitter command so restrictive?
Mentioning isn't allowed to prevent someone bypassing being blocked, twitter allows you to block accounts from interacting with you so if you blocked someone because they were spamming you what's stopping that someone from using Tenshi to keep spamming you?

Profane words are censored to stop twitters bots from auto suspending Tenshi because someone used too many profane words or whatever. https://help.twitter.com/en/safety-and-security/offensive-tweets-and-content Twitter says they allow stuff like that but better safe than sorry

Non ascii text is removed to stop someone using a lookalike character to try and bypass the profanity filter eg ＴеnႽһᎥ instead of Tenshi

Discord account requirements are to stop someone making a new account to evade being blacklisted

tl;dr: I don't want Tenshi's account suspended

Twitter is a free website so if you desprately want to post something that Tenshi won't allow, make an account https://twitter.com/i/flow/signup

I may also change restrictions as i see fit

***

## Troubleshooting/Errors
### Non ASCII error
![Error 1](https://github.com/99710/TenshiBot/blob/master/pics/wiki/tweet_error_1.PNG)

You are trying to tweet using non ASCII characters which aren't supported at this time

[More information](http://www.asciitable.com/)


### Username error
![Error 2](https://github.com/99710/TenshiBot/blob/master/pics/wiki/tweet_error_2.PNG)

Discord username contains profanity

### URL error
![Error 6](https://github.com/99710/TenshiBot/blob/master/pics/wiki/tweet_error_6.PNG)

Tweet to be sent contains a URL or text that was detected as a URL 

### Timeout error
![Error 3](https://github.com/99710/TenshiBot/blob/master/pics/wiki/tweet_error_3.PNG)

You didn't react to the confirmation prompt

