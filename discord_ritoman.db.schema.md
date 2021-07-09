# Table of Contents

* [discord\_ritoman.db.schema](#discord_ritoman.db.schema)
  * [LoLUser](#discord_ritoman.db.schema.LoLUser)
  * [LoLTextGroup](#discord_ritoman.db.schema.LoLTextGroup)
  * [LoLText](#discord_ritoman.db.schema.LoLText)
  * [LoLActiveGames](#discord_ritoman.db.schema.LoLActiveGames)
  * [LoLBets](#discord_ritoman.db.schema.LoLBets)

<a name="discord_ritoman.db.schema"></a>
# discord\_ritoman.db.schema

<a name="discord_ritoman.db.schema.LoLUser"></a>
## LoLUser

```python
class LoLUser(Base)
```

Definition of discord user who uses this bot
and plays LoL

<a name="discord_ritoman.db.schema.LoLTextGroup"></a>
## LoLTextGroup

```python
class LoLTextGroup(Base)
```

Definition of different types of LoL text being saved
in this database. This is designed to scale

<a name="discord_ritoman.db.schema.LoLText"></a>
## LoLText

```python
class LoLText(Base)
```

Definition of all text used in this bot

<a name="discord_ritoman.db.schema.LoLActiveGames"></a>
## LoLActiveGames

```python
class LoLActiveGames(Base)
```

Definition for active games being player by server members

<a name="discord_ritoman.db.schema.LoLBets"></a>
## LoLBets

```python
class LoLBets(Base)
```

Definition of bets

