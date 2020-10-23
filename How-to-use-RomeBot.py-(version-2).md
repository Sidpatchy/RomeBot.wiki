RomeBot is a fairly simple-to-use program. The hardest part, perhaps, is installing the required dependencies and setting the bot token.

## Step 0
If it isn't already, we need to install the most recent version of python 3.8

First we'll check if it is installed, open the command prompt and type python --version (or python3 --version if on Linux or MacOS), if it lists a version that isn't 3.8.x I encourage you to update it; I test RomeBot using the most recent version of Python, so if you have an issue, the first thing I will ask you to do is update Python.

Head over to https://www.python.org/downloads/ and download the most recent 3.8 package. Next install it as you normally would but, **remember to tick the box that says add python to PATH before installing!** once the installation has finished you should also click, `disable PATH length limit`

Due to the number of Linux distributions I will only be including instructions for Arch-based distros and Debian-based distros:
**Arch** Download [this package](https://www.archlinux.org/packages/extra/x86_64/python/) using `sudo pacman -S python`
**Debian** Follow [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-20-04-server) and select your Debian-based distro.

I don't know shit about MacOS so you're all on your own.

## Step 1
We first need to install RomeBot's dependencies, these are discord.py, asyncio, datetime, and PyYAML. Installing these is easy

First, open the command prompt (Windows) or terminal (Linux and MacOS) then run the following commands (replace pip with pip3 if running on Linux or MacOS):

`pip install discord.py`

`pip install asyncio`

`pip install datetime`

`pip install PyYAML`

(if you get an error along the lines of `pip isn't a command` try replacing pip with pip3)

## Step 2
Now we need to get a bot token, we can do this by going to https://discord.com/developers/applications/ and creating a bot.

## Step 3
Finally, open config.yml and fill out the field called `token`

That's it for configuration, all we have to do now is run the bot using either `python RomeBot.py` or on Linux and MacOS `python3 RomeBot.py`
