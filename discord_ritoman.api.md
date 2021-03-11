# Table of Contents

* [discord\_ritoman.api](#discord_ritoman.api)
  * [run\_end\_of\_day](#discord_ritoman.api.run_end_of_day)
  * [run\_end\_of\_game](#discord_ritoman.api.run_end_of_game)
  * [poll\_lol\_api](#discord_ritoman.api.poll_lol_api)

<a name="discord_ritoman.api"></a>
# discord\_ritoman.api

<a name="discord_ritoman.api.run_end_of_day"></a>
#### run\_end\_of\_day

```python
run_end_of_day()
```

Runs all the rules that have been defined to run at the end of the day

See `discord_ritoman.lol.rules` for more info

<a name="discord_ritoman.api.run_end_of_game"></a>
#### run\_end\_of\_game

```python
run_end_of_game(user: LoLUser, match_data: Dict[str, Any], match_timeline: Dict[str, Any], account_id: str)
```

Runs all the rules that have been defined to run at the end of each game

**Arguments**:

- `user` _LoLUser_ - the user who's game ended
- `match_data` _Dict[str, Any]_ - the match data from the users game
  that ended
- `match_timeline` _Dict[str, Any]_ - the match timeline from the
  users game that ended
- `account_id` _str_ - the RIOT account id of the user

<a name="discord_ritoman.api.poll_lol_api"></a>
#### poll\_lol\_api

```python
poll_lol_api()
```

Function that polls the LoL API checking for games
that have ended for each user

