## What is Safebooru/Gelbooru
Safebooru and Gelbooru are tag based image search website, read more about booru sites [here](https://tvtropes.org/pmwiki/pmwiki.php/Main/ImageBooru)

## Why Safebooru/Gelbooru instead of Danbooru?
Danbooru has a 2 tag search limitation (for free users). Safebooru/Gelbooru doesn't have this

## Searching Safebooru/Gelbooru
* When searching for a character you'll need to know their tag eg. `hinanawi_tenshi`
* if you want to search for multiple characters then put a + inbetween the character tags eg `hinanawi_tenshi+nagae_iku`
* if you want to ignore a tag then put `-<tag>` in the search query, eg `hinanawi_tenshi+-nagae_iku` will search for images of Tenshi but will ignore any images of Tenshi with Iku
* Read this for more information about searching https://safebooru.org/index.php?page=help&topic=cheatsheet

## I got a questionable image from the safebooru command

* The "safe" in safebooru means the image is rated as safe by [their standards](https://safebooru.org/index.php?page=help&topic=rating)

## I keep getting "no posts found" error

* Are you searching for the right tag? Tenshi's name is Tenshi Hinanawi however her booru tag is reversed (hinanawi_tenshi)
* Some characters may have extra text at the end of their tag to indicate what series they are from, For example Junko's tag is written as `junko_(touhou)`
* Check the tag actually exists by typing it into the search bar on https://safebooru.donmai.us/

## Discord makes some text italic when i use underscores

* This is purely clientside, if you want to make changes to your query then copy it from the embed
![italic](https://github.com/99710/TenshiBot/blob/master/pics/wiki/italic.PNG)

## I'm trying to use the gelbooru in a nsfw channel but Tenshi keeps saying the channel isn't NSFW
* [The channel isn't marked as an NSFW channel in the channel settings](https://support.discordapp.com/hc/en-us/articles/115000084051-NSFW-channels-and-content)

## Gelbooru isn't giving me any NSFW images
* Add rating:explicit as a search tag

## Limitations 
* Gelbooru command cannot be used outside of NSFW channels
* The Gelbooru slash command has some restrictions to try and comply with Discord's app directory TOS
* Loli and Shota tags cannot be searched for with the Gelbooru command, attempting to search for them will cause Tenshi to return no posts. This is intentional as the Discord TOS doesn't allow these types of images
* Safebooru command has some basic tag filtration applied to it to try and not show images that some people don't consider safe