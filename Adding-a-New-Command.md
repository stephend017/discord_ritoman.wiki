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

# Adding a Help Message

# Handling Arguments

# Adding Command Options

# Testing