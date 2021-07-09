# Table of Contents

* [discord\_ritoman.db.accessors](#discord_ritoman.db.accessors)
  * [get\_all\_lol\_users](#discord_ritoman.db.accessors.get_all_lol_users)
  * [get\_lol\_text\_by\_group](#discord_ritoman.db.accessors.get_lol_text_by_group)
  * [update\_lol\_user\_last\_updated](#discord_ritoman.db.accessors.update_lol_user_last_updated)
  * [update\_lol\_user\_winrate](#discord_ritoman.db.accessors.update_lol_user_winrate)
  * [set\_lol\_user\_winrate](#discord_ritoman.db.accessors.set_lol_user_winrate)
  * [add\_lol\_user\_points](#discord_ritoman.db.accessors.add_lol_user_points)
  * [add\_lol\_game](#discord_ritoman.db.accessors.add_lol_game)
  * [remove\_lol\_game](#discord_ritoman.db.accessors.remove_lol_game)
  * [get\_all\_active\_games](#discord_ritoman.db.accessors.get_all_active_games)
  * [get\_all\_active\_bets](#discord_ritoman.db.accessors.get_all_active_bets)
  * [get\_betters\_on](#discord_ritoman.db.accessors.get_betters_on)
  * [create\_bet](#discord_ritoman.db.accessors.create_bet)
  * [remove\_bet](#discord_ritoman.db.accessors.remove_bet)
  * [get\_lol\_users\_with\_winrate\_enabled](#discord_ritoman.db.accessors.get_lol_users_with_winrate_enabled)
  * [create\_new\_lol\_user](#discord_ritoman.db.accessors.create_new_lol_user)
  * [get\_lol\_user\_by\_discord\_id](#discord_ritoman.db.accessors.get_lol_user_by_discord_id)
  * [reset\_all\_lol\_user\_winrate](#discord_ritoman.db.accessors.reset_all_lol_user_winrate)
  * [add\_lol\_text\_group](#discord_ritoman.db.accessors.add_lol_text_group)
  * [add\_lol\_text](#discord_ritoman.db.accessors.add_lol_text)

<a name="discord_ritoman.db.accessors"></a>
# discord\_ritoman.db.accessors

This class is where all database accessor functions will be defined

<a name="discord_ritoman.db.accessors.get_all_lol_users"></a>
## get\_all\_lol\_users

```python
get_all_lol_users() -> List[LoLUser]
```

Returns a list of all LoLUsers

**Returns**:

- `List[LoLUser]` - all lol users

<a name="discord_ritoman.db.accessors.get_lol_text_by_group"></a>
## get\_lol\_text\_by\_group

```python
get_lol_text_by_group(group_name: str) -> List[LoLText]
```

Returns all text from a specific group

**Arguments**:

- `group_name` _str_ - the name of the text group to query
  

**Returns**:

- `List[LoLText]` - All the text that belongs to the given group

<a name="discord_ritoman.db.accessors.update_lol_user_last_updated"></a>
## update\_lol\_user\_last\_updated

```python
update_lol_user_last_updated(user: LoLUser, timestamp: int)
```

Updates a users last updated time

**Arguments**:

- `user` _LoLuser_ - the user to update
- `timestamp` _int_ - the time in unix ms that the user
  was updated at

<a name="discord_ritoman.db.accessors.update_lol_user_winrate"></a>
## update\_lol\_user\_winrate

```python
update_lol_user_winrate(user: LoLUser, game_result: GameResult)
```

Updates a given users winrate

Note: currently only wins and losses are handled

**Arguments**:

- `user` _LoLUser_ - the user to update
- `game_result` _GameResult_ - the result of the game

<a name="discord_ritoman.db.accessors.set_lol_user_winrate"></a>
## set\_lol\_user\_winrate

```python
set_lol_user_winrate(user: LoLUser, value: bool)
```

Sets winrate tracking for a given user

**Arguments**:

- `user` _LoLUser_ - the user to enable winrate tracking for
- `value` _bool_ - True if winrate should be enabled, false otherwise

<a name="discord_ritoman.db.accessors.add_lol_user_points"></a>
## add\_lol\_user\_points

```python
add_lol_user_points(user: LoLUser, points: int)
```

Adds points to a given user

<a name="discord_ritoman.db.accessors.add_lol_game"></a>
## add\_lol\_game

```python
add_lol_game(user: LoLUser, game_id: int, start_time: int, game_mode: str)
```

Adds an active lol game to the db

<a name="discord_ritoman.db.accessors.remove_lol_game"></a>
## remove\_lol\_game

```python
remove_lol_game(game_id: int, player_id: int)
```

Removes an active lol game from the db

<a name="discord_ritoman.db.accessors.get_all_active_games"></a>
## get\_all\_active\_games

```python
get_all_active_games()
```

Gets all the active games for all
active discord ritoman users

<a name="discord_ritoman.db.accessors.get_all_active_bets"></a>
## get\_all\_active\_bets

```python
get_all_active_bets()
```

Gets all the active bets for all
active discord ritoman users

<a name="discord_ritoman.db.accessors.get_betters_on"></a>
## get\_betters\_on

```python
get_betters_on(user: LoLUser)
```

Gets all active bets on a given user

<a name="discord_ritoman.db.accessors.create_bet"></a>
## create\_bet

```python
create_bet(player: int, better: int, bet: int, prediction: bool, created: int)
```

creates a new bet on a player

<a name="discord_ritoman.db.accessors.remove_bet"></a>
## remove\_bet

```python
remove_bet(bet: LoLBets)
```

removes an active bet (marked as completed)

<a name="discord_ritoman.db.accessors.get_lol_users_with_winrate_enabled"></a>
## get\_lol\_users\_with\_winrate\_enabled

```python
get_lol_users_with_winrate_enabled() -> List[LoLUser]
```

Returns all users who currently have winrate enabled

**Returns**:

- `List[LoLUser]` - any lol user who's winrate flag is
  set to true

<a name="discord_ritoman.db.accessors.create_new_lol_user"></a>
## create\_new\_lol\_user

```python
create_new_lol_user(discord_id: int, riot_puuid: str)
```

Creates a new lol user with the given discord id and riot puuid

**Arguments**:

- `discord_id` _int_ - the id of the discord user
- `riot_puuid` _str_ - the id of the riot account

<a name="discord_ritoman.db.accessors.get_lol_user_by_discord_id"></a>
## get\_lol\_user\_by\_discord\_id

```python
get_lol_user_by_discord_id(discord_id: int) -> Optional[LoLUser]
```

Returns the LoL user with the given discord id

**Arguments**:

- `discord_id` _int_ - the discord id of the user to query
  
  Returns
- `LoLUser` - the lol user object with the given discord_id

<a name="discord_ritoman.db.accessors.reset_all_lol_user_winrate"></a>
## reset\_all\_lol\_user\_winrate

```python
reset_all_lol_user_winrate()
```

Resets the winrate of all LoLUsers to 0 - 0

<a name="discord_ritoman.db.accessors.add_lol_text_group"></a>
## add\_lol\_text\_group

```python
add_lol_text_group(group_name: str, group_description: str, user_id: int)
```

Adds a new text group with a description to the db

**Arguments**:

- `group_name` _str_ - the name of the group being added (must be unique)
- `group_description` _str_ - a description of what this group is used for
- `user_id` _int_ - the discord id of the user adding the group

<a name="discord_ritoman.db.accessors.add_lol_text"></a>
## add\_lol\_text

```python
add_lol_text(group_name: str, content: str, user_id: int)
```

Adds a new text to the db

**Arguments**:

- `group_name` _str_ - the name of the group being added (must be unique)
- `content` _str_ - the text to be displayed
- `user_id` _int_ - the discord id of the user adding the group

