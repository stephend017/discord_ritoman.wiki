# 🎯 Overview
The command API for `discord_ritoman` is very robust and designed to make adding a new command easy. The API currently includes support for defining and registering a command, defining a help message for the command, and defining the default and optioned behavior. This document will go over how to build a command using this system that includes all of those features. 

- **[File Structure](#-File-Structure)**
- **[Basic Command Format](#-Basic-Command-Format)**
- **[Adding a Help Message](#-Adding-a-Help-Message)**
- **[Handling Arguments](#-Handling-Arguments)**
- **[Adding Command Options](#-Adding-Command-Options)**
- **[Testing](#-Testing)**

# 📁 File Structure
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

# 🔨 Basic Command Format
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
> Example implementation of a basic command

This example will register and implement a command called `mycommand` which can be invoked by typing `@ritoman mycommand` into the discord server text channel. The command will then send a message to the discord server with the content "mycommand response". 

# 📘 Adding a Help Message
Every command should have a help message. These should follow a generic format which includes what the command does, how it is used and any error codes /  responses it can generate. 


Every help command should follow this format
```
"""
<command description>

Usage:
    <command usage> [<options>] [<arguments>] -> specific usage definition 
"""
```
Example implementation of help command using previous example
```python
# in discord_ritoman.bot.mycommand.py
from discord_ritoman.bot.bot_command import bot_command

@bot_command("mycommand")
class MyCommand:
    @staticmethod
    async def default(ctx, *args, **kwargs):
        # send message to discord server to show this worked
        await ctx.send("mycommand response")

    @staticmethod
    def help() -> str:
        """
        This is the help function. It is where you should define
        the help text for this command. it is printed when a user
        runs the commands `@ritoman help` or `@ritoman help mycommand`

        Notes:
        - this function is also marked static like the default 
          function (same reason)

        - this function can NOT marked `async` that is because there
          is nothing here to await and thus if marked await the help
          message will not be processed properly
        """
        return """
        Basic command implemented for teaching / documentation purposes

        Usage: 
            @ritoman mycommand -> invokes this command (only supported way)
        """
```
> Example of defining a help message for a command

This example builds on the previous one by showing how you can define a help message for this command. Unlike the first example this is not necessary however, it is highly recommended for user experience and may be required in the future. 


# 📫 Handling Arguments
All arguments passed to each command in this API are passed down to the class implementation via the `*args` variable. Currently they are passed to the function in the order that they were typed by the user so it is up to the function implementation itself to handle parsing and validating the arguments themselves. 

Example implementation of using arguments with the previous example
```python
# in discord_ritoman.bot.mycommand.py
from discord_ritoman.bot.bot_command import bot_command

@bot_command("mycommand")
class MyCommand:
    @staticmethod
    async def default(ctx, *args, **kwargs):
        """
        all command arguments are passed via the *args variable
        
        Note: currently the **kwargs variable is empty but required
        because the API reserves it as a way to pass metadata to the
        command.
        """
        # send message to discord server to show this worked
        await ctx.send(f"mycommand response: {args[0]}")

    @staticmethod
    def help() -> str:
        return """
        Basic command implemented for teaching / documentation purposes

        Usage: 
            @ritoman mycommand <message> -> invokes this command (only supported way)
        """
```

This example shows how passing arguments to commands works. Accessing extra arguments works by just accessing `args[n]` where `n` is the argument being accessed. Arguments are also delimited by spaces in the message itself but spaces can be included in an argument by surrounding it with quotes (same as bash).

# ⚙️ Adding Command Options
There are complex commands that may require different options to be implemented, Example being a command that implements many different operations on the same piece or class of data. The API has a built-in way to handle this by defining option functions which have the format `option_<option_name>`. These functions are then implemented the same as default, with the only difference being that they are only called when the invoking command has the following format `@ritoman mycommand --<option_name> [<args>]`. 

```python
# in discord_ritoman.bot.mycommand.py
from discord_ritoman.bot.bot_command import bot_command

@bot_command("mycommand")
class MyCommand:
    @staticmethod
    async def default(ctx, *args, **kwargs):
        # send message to discord server to show this worked
        await ctx.send(f"mycommand response: {args[0]}")

    @staticmethod
    async def option_one(ctx, *args, **kwargs):
        """
        This function is defined the same as default, 
        like stated above the only difference is how its invoked. 
        """
        await ctx.send("option one called")

    @staticmethod
    def help() -> str:
        return """
        Basic command implemented for teaching / documentation purposes

        Usage: 
            @ritoman mycommand <message> -> invokes this command
            @ritoman mycommand --one -> invokes option one of this command
        """
```
> Note: when invoking a command with options the option parameter must be specified as the first argument

This example demonstrates how options can be added to an existing command. Currently this feature is only supported with singular options (2 or more options per invoke is invalid). 

# 🧪 Testing
Testing is a big part of this application and all commands should be robustly unit tested. Unit Tests for each command are considered robust if it contains 100% line coverage (all paths / functions are tested), if there are arguments then it must be tested with and without them, and finally it should be tested for when any mocked units (ex: db functions) fail. To accomplish this effectively I will outline a generic format for testing that can be applied to any command.

The first generic structure required is a decorator format which can be customized to fit the testing needs of each command. This decorator is designed in such a way so that it will decorate all testing functions. This then means that the job of testing functions is to simply validate output produced by running the command with given inputs and settings.

```python
# in test_bot_mycommand.py
from tests.helpers import discord_ctx_mock
from discord_ritoman.bot.mycommand import MyCommand

def mycommand_test_helper(
    option="--one",
    # <any other arguments / settings needed for this test>
):
    def decorator(func):
        @pytest.mark.asyncio
        # use mock.patch.object to mock any objects used by the command here
        async def wrapper():
            # this is a mock discord context currently its only 
            # function is to validate response messages
            ctx = discord_ctx_mock()

            # setup any mocks / settings needed to execute the test

            # example way to test the input "@ritoman mycommand --add "seven"
            # This code probably looks weird because commands are defined
            # as classes but it works because the decorator `bot_command` returns
            # a function not a class. The class only makes defining a command 
            # easier and more organized. 
            await MyCommand(ctx, option)

            # validate function
            func(ctx) # you can also pass other arguments for validation 

        return wrapper
    return decorator
``` 

Example testing function using the decorator defined above
```python
@mycommand_test_helper(option='--one')
def test_mycommand_option_one(ctx):
    """
    this is where you should describe what this testcase does 
    """
    ctx.send.assert_called_once_with("option one")
```