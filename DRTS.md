# DRTS (Discord Ritoman Text System)
The discord ritoman text system (DRTS) is a scalable text system designed to provide rich text responses from this bot to increase its user experience. By keeping all text managed in a database and allowing for a tiered grouping approach, the bot can dynamically generate rich text to send to the user which is free from grammatical errors and is not mundane. This document will outline how this system works, scales and how it should interact with both users and developers.

# Database Implementation 
Below are the database schemas used to define this text system. it is relatively brief because this system thrives on quantity of content to mimic complexity. There are 2 main schemas used `LoLTextGroup` and `LoLText`. `LoLTextGroup` is metadata about text that allows the developer to classify it by its usage. The usage includes where its used in the bot, and the grammatical elements it may proceed or follow. Along with the usage is a description field for the developer to document its usage and an identifier field (name) which can be used to insert this groups members into rich text.

```pgsql
CREATE TABLE LoLTextGroup (
  name VARCHAR(32) PRIMARY KEY, # a unique character string that can be used to insert this grouping into rich text
  usage TEXT                    # a long description of this class to help other developers
)
```

The other schema is `LoLText` which contains the actual text itself. Each `LoLText` must have a single reference to a `LoLTextGroup`. All text phrases defined here will be accessed via their grouping so this reference is critical. 

```pgsql
CREATE TABLE LoLText (
  uuid VARCHAR(32) PRIMARY KEY, # just a simple way of making sure each piece of text is unique
  group VARCHAR(32),            # reference to this text's grouping
  content TEXT                  # actual text content 
)
```

> Another interesting part about this system is that text content may contain predefined variables (see below) which can be filled in at runtime.

# Adding a New `LoLTextGroup`
One of the core features of this system is scalability which is why adding a new text grouping is very easy for developers. What's interesting here is that a new group can be added at runtime (via cli commands), but it won't be accessed until a new compile time change is made to the system (ie. the new grouping is used in the bot). When adding a new grouping 2 factors should be considered: bot usage and grammatical usage. It is very possible that a new grouping may be added because an existing grouping needs to be expanded (ie adding a new grammatical usage to an existing bot usage). However there should not be any duplicate groupings existing in the database.

# Adding New `LoLText`
This feature of the system is designed so both users and developers can add text to the bot at runtime via the CLI command. It should be noted that because users are allowed to add text, it is also subject to moderation by developers, this is because UX is still the primary goal of this bot.