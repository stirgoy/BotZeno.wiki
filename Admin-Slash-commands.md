## List of admin commands  
This commands start with 'a_', have no channel restrictions and all are ephemeral  
Only members with Administrator can see/use this commands except if you handle with server configuration.  
(a_sendmsg show messages for all members)  
If the parameter have * at end means is mandatory.  
  

* ### /a_answer  
> Shows all channels where bot is allowed to answer to all members.  

* ### /a_nikname `name`* `nik`*  
> name = mention of the member you want change nikname  
nik* = new nikname.  
Bot* will try change a member nikname, this depends on bot permissions.  
  
* ### /a_react `message_link`* `emote`*  
> message_link* = web link of the message where you want bot reaction.  
emote* = the emote with bot will react  
Bot will add a emote reaction to a specific message.  
For get the web link you can right click on the message and select copy message link.  
Only are able discord native emotes.  

* ### /a_sendmsg `title*` `msg`* `channel` `picture` `mention`  
> title* = the title of message.  
msg* = message to send.  
channel = text channel from server.  
picture = HTML link to any picture.  
mention = true/false bot will add FFXIV role mentions on footer also will use server picture  
Bot will send an embed message to a specific channel.  
When you uses giving no channel bot will show the message only to you, so you can do your tests.  
Before talk bot will wait 4 seconds for show: bot is typing...  
The `msg` parameter admit:  
>1. Discord nateve emotes  
>1. Bot emotes [How get](https://github.com/stirgoy/Begu/wiki/App-commands#appcmd-emote)  
>1. [Timestamps](https://github.com/stirgoy/BotZeno/wiki/Slash-commands#timestamp-time)  
>1. Mentions  
>1. New lines ca be added with `\n`  
[Little guide](a_sendmsg-guide#a_sendmsg-guide)  
  
* ### /a_userinfo `user`  
> user = mention of a user.  
Shows server user information:  
![](https://i.postimg.cc/vZCDS5fN/TABy-Ggf-Rz4.png)
  
* ### /a_set_log`channel`  
> channel = Server text channel.  
Sets zenos log channel.  
    
* ### /a_set_ffnews `channel` 
> channel = Server text channel.  
Sets channel for lodestone news.  
  
* ### /a_show_stored  
> shows stored data of bot.  
  
* ### /a_log `logname`  
> Shows log names or full log stored on bot.  
If you uses with no `logname` bot will show all logs stored.
If you uses `logname` bot will open that log and show to you.
  
[Return](Home)