RomeBot is a fairly simple-to-use program. The hardest part, perhaps, is installing the required dependencies and setting the bot token.

## Step 0
If it isn't already, we need to install python 3.7

First we'll check if it is installed, open the command prompt and type python --version, if it lists a version that isn't 3.7.x we need to update it.

Head over to https://www.python.org/downloads/ and download the most recent 3.7 package. Next install it as you normally would but, **remember to tick the box that says add python to PATH before installing!** once the installation has finished you should also click, `disable PATH length limit`

## Step 1
We first need to install RomeBot's dependencies, these are discord.py, asyncio, and datetime. Installing these is easy

First, open the command prompt (cmd) then run the following commands:

`pip install discord.py`

`pip install asyncio`

`pip install datetime`

(if you get an error along the lines of `pip isn't a command` try replacing pip with pip3)

## Step 2
Now we need to get a bot token, we can do this by going to https://discordapp.com/developers/applications/ and creating a bot.

## Step 3
Now, we just need to place our bot token at the end of RomeBot. 

We can do this by opening it in a text editor of our choosing and then scrolling down to the bottom, then, removing the '#' from the beginning of that line. Next, replace the part that says INSERT_TOKEN with our token (be sure not to delete the apostrophes).
