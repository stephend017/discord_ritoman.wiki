# Overview
The command API for discord_ritoman is very robust and designed to make adding a new command easy. The API currently includes support for defining and registering a command, defining a help message for the command, and defining the default and optioned behavior. This document will go over how to build a command using this system that includes all of those features. 

# File Structure
All commands should be defined in their own file which should be located in `ritoman_discord/bot/`. This gives the following command file location of `ritoman_discord/bot/<mycommand>.py`. 

```
# visualization of file structure

# discord_ritoman
# |
# +-- bot
# |   |
# |   +-- __init__.py
# |   +-- __main__.py
# |   +-- register.py
# |   +-- mycomand.py
```

> Note: the file name needs to be added to the `__all__` variable defined in `__init__.py` otherwise the command will not be registered by the bot. This is being automated away in [issue #88](https://github.com/stephend017/discord_ritoman/issues/88) 

# Basic Command Format
Every command is required to have a unique name and a default behavior function. They also require to be registered by the bot itself, this is done using a provided class decorator `bot_command` which takes a single argument `command_name` which is the unique command name to use.

```python
# in discord_ritoman.bot.mycommand.py
from discord_ritoman.bot.bot_command import bot_command

# defines this class as the implementation for `mycommand`
@bot_command("mycommand")
class MyCommand:
    """
    This is the enclosing class, it can be any unique valid python 
    class name since the command name is defined in the decorator
    """

    @staticmethod
    async def default(ctx, *args, **kwargs):
        """
        This is the default behavior function for `mycommand`
        A few things to note are:
        - the default method must be marked `@staticmethod` this is 
          because we never create an instance of this class, we only 
          use its functions

        - the default method must be marked `async` (this is so it is 
          compatible with the discord API)

        - the parameters passed to this command must be `ctx, *args,
          **kwargs` because this is the information provided by the 
          discord API
          
        """
        # send message to discord server to show this worked
        await ctx.send("mycommand response")

```

This example will register and implement a command called `mycommand` which can be invoked by typing `@ritoman mycommand` into the discord server text channel. The command will then send a message to the discord server with the content "mycommand response". 

# Adding a Help Message

# Handling Arguments

# Adding Command Options

# Testing