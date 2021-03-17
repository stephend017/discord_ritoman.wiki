# Table of Contents

* [discord\_ritoman.lol.stats.match\_stat](#discord_ritoman.lol.stats.match_stat)
  * [LoLMatchStat](#discord_ritoman.lol.stats.match_stat.LoLMatchStat)
    * [process](#discord_ritoman.lol.stats.match_stat.LoLMatchStat.process)
    * [description](#discord_ritoman.lol.stats.match_stat.LoLMatchStat.description)
  * [can\_process](#discord_ritoman.lol.stats.match_stat.can_process)
  * [update\_unprocessed](#discord_ritoman.lol.stats.match_stat.update_unprocessed)
  * [lol\_match\_stat](#discord_ritoman.lol.stats.match_stat.lol_match_stat)

<a name="discord_ritoman.lol.stats.match_stat"></a>
# discord\_ritoman.lol.stats.match\_stat

<a name="discord_ritoman.lol.stats.match_stat.LoLMatchStat"></a>
## LoLMatchStat

```python
class LoLMatchStat()
```

<a name="discord_ritoman.lol.stats.match_stat.LoLMatchStat.process"></a>
#### process

```python
 | process(data: Dict[str, Any], timeline: Dict[str, Any], account_id: str) -> Any
```

function to compute a new stat

**Arguments**:

- `processed_stats` _Dict[str, Any]_ - all stats that have been processed already
- `data` _Dict[str, Any]_ - The match metadata
- `timeline` _Dict[str, Any]_ - The match timeline data
- `account_id` _str_ - The riot puuid of the account that is being processed for
  

**Returns**:

- `Any` - Value of this statistic

<a name="discord_ritoman.lol.stats.match_stat.LoLMatchStat.description"></a>
#### description

```python
 | description()
```

Returns a description of this statistic. This should include
what is calculated, what is required and how it can be used.

<a name="discord_ritoman.lol.stats.match_stat.can_process"></a>
#### can\_process

```python
can_process(wrapper_cls) -> bool
```

Returns true if the stat can be processed false otherwise

<a name="discord_ritoman.lol.stats.match_stat.update_unprocessed"></a>
#### update\_unprocessed

```python
update_unprocessed()
```

updates all unprocessed stats

<a name="discord_ritoman.lol.stats.match_stat.lol_match_stat"></a>
#### lol\_match\_stat

```python
lol_match_stat(name: str, requires: List[str] = [])
```

decorator for registering an lol match statistic

