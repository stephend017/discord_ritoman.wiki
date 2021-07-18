# Table of Contents

* [discord\_ritoman.lol\_api](#discord_ritoman.lol_api)
  * [RiotAPIResponseHandler](#discord_ritoman.lol_api.RiotAPIResponseHandler)
  * [riot\_api\_get](#discord_ritoman.lol_api.riot_api_get)
  * [get\_account\_id](#discord_ritoman.lol_api.get_account_id)
  * [get\_matches](#discord_ritoman.lol_api.get_matches)
  * [get\_match\_data](#discord_ritoman.lol_api.get_match_data)
  * [get\_match\_timeline](#discord_ritoman.lol_api.get_match_timeline)
  * [get\_puuid](#discord_ritoman.lol_api.get_puuid)
  * [get\_encrypted\_summoner\_id](#discord_ritoman.lol_api.get_encrypted_summoner_id)
  * [get\_active\_game](#discord_ritoman.lol_api.get_active_game)
  * [RiotAPI](#discord_ritoman.lol_api.RiotAPI)
    * [get\_encrypted\_summoner\_id](#discord_ritoman.lol_api.RiotAPI.get_encrypted_summoner_id)

<a name="discord_ritoman.lol_api"></a>
# discord\_ritoman.lol\_api

Interface for accessing riot API

<a name="discord_ritoman.lol_api.RiotAPIResponseHandler"></a>
## RiotAPIResponseHandler

```python
class RiotAPIResponseHandler()
```

class to define custom response behavior from the riot_api_get function

<a name="discord_ritoman.lol_api.riot_api_get"></a>
## riot\_api\_get

```python
riot_api_get(url: str, custom_handlers: List[RiotAPIResponseHandler] = []) -> Any
```

Generic method for making a GET request to the riot API

**Arguments**:

- `url` _str_ - the url endpoint of the request
- `custom_handlers` _List[RiotAPIResponseHandler]_ - custom handlers for non 200
  status codes
  

**Returns**:

- `Any` - the json object returned by a successful request

<a name="discord_ritoman.lol_api.get_account_id"></a>
## get\_account\_id

```python
@lru_cache
get_account_id(puuid: str) -> str
```

Returns the accountId for a given riot puuid

Note: the PUUID must be from the summoner API. The
current API token does not support the account API

**Arguments**:

- `puuid` _str_ - the riot puuid (see riot developer docs)
  

**Returns**:

- `accoundId` _str_ - the riot accountId associated with the
  given PUUID

<a name="discord_ritoman.lol_api.get_matches"></a>
## get\_matches

```python
get_matches(account_id: str, start_timestamp: int) -> List[LoLMatchMetadata]
```

Returns all the matches for a given account Id after the specified timestamp

If no matches are found (404) then this function returns an empty list

**Arguments**:

- `account_id` _str_ - the riot puuid of the account
- `start_timestamp` _int_ - the timestamp in ms since the epoch
  from when to start looking for matches
  

**Returns**:

- `List[LoLMatchMetadata]` - all the matches found from the user after the
  given timestamp

<a name="discord_ritoman.lol_api.get_match_data"></a>
## get\_match\_data

```python
@lru_cache
get_match_data(match_id: int) -> Any
```

Returns all the match data for a given match

This returns information about the match, mainly
overall statistics, team compositions and state of
the match when it ended

**Arguments**:

- `match_id` _int_ - the numeric identifier for a
  match (see riot developer docs)
  

**Returns**:

- `Any` - the full json response from the riot API

<a name="discord_ritoman.lol_api.get_match_timeline"></a>
## get\_match\_timeline

```python
@lru_cache
get_match_timeline(match_id: int) -> Any
```

Returns a timeline of the match

**Arguments**:

- `match_id` _int_ - the numeric identifier for the match
  

**Returns**:

- `Any` - the full json response from the riot API

<a name="discord_ritoman.lol_api.get_puuid"></a>
## get\_puuid

```python
get_puuid(summoner_name: str) -> str
```

Returns a riot puuid based on a summoner name

**Arguments**:

- `summoner_name` _str_ - the name of the summoner
  to get a puuid for
  

**Returns**:

- `str` - the puuid for the given summoner

<a name="discord_ritoman.lol_api.get_encrypted_summoner_id"></a>
## get\_encrypted\_summoner\_id

```python
get_encrypted_summoner_id(puuid: str) -> str
```

Returns a riot encrypted summoner id based on a summoner puuid

**Arguments**:

- `summoner_name` _str_ - the puuid of the summoner
  to get a encrypted summoner id for
  

**Returns**:

- `str` - the encrypted summoner id for the given summoner

<a name="discord_ritoman.lol_api.get_active_game"></a>
## get\_active\_game

```python
get_active_game(encrypted_summoner_id: str) -> Optional[LoLMatchStartData]
```

TODO

<a name="discord_ritoman.lol_api.RiotAPI"></a>
## RiotAPI

```python
class RiotAPI(, metaclass=Client(
        "https://na1.api.riotgames.com/lol/",
        headers={
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/86.0.4240.198 Safari/537.36",
            "Accept-Language": "en-US,en;q=0.9",
            "Accept-Charset": "application/x-www-form-urlencoded; charset=UTF-8",
            "Origin": "https://developer.riotgames.com",
            "X-Riot-Token": RIOT_TOKEN,
        },
    ))
```

<a name="discord_ritoman.lol_api.RiotAPI.get_encrypted_summoner_id"></a>
## get\_encrypted\_summoner\_id

Returns a riot encrypted summoner id based on a summoner puuid

**Arguments**:

- `summoner_name` _str_ - the puuid of the summoner
  to get a encrypted summoner id for
  

**Returns**:

- `str` - the encrypted summoner id for the given summoner

