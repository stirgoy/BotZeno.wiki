# /a_sendmsg guide  
  
## Title  
Title accept Emotes, Bot-Emotes and Discord Markdown code  
**Don't** accept Menitons to users, channels or messages  

## Message
Message accept Mentions, Emotes, [Bot-Emotes](App-commands#appcmd-emote) and Discord Markdown code.  
You can add a new line (Enter) typing `\n`, bot will change it for a new line.

## Picture
Any web link to `*.gif`, `*.png`, `*.jpg` or `*.jpeg` picture formats.  
[There](https://postimg.cc/gallery/rwXDFbS) you can found some Zeno pictures.  
By **default** bot uses server profile GIF.  
  
## Channel  
**Leaving this parameter empty** we telling bot we going do a **test/preview** of the message,  
for this bot will show you the message on the same channel you used the slash command.  
If you puts a channel on this parameter is going send directly on that channel.  

## Mention  
Mention only can be _**true**_ or _**false**_, if is true bot will add FC mentions on the footer of message.