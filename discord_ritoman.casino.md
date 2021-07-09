# Table of Contents

* [discord\_ritoman.casino](#discord_ritoman.casino)
  * [Casino](#discord_ritoman.casino.Casino)
    * [gamemode\_multiplier](#discord_ritoman.casino.Casino.gamemode_multiplier)
    * [calculate\_player\_points](#discord_ritoman.casino.Casino.calculate_player_points)
    * [calculate\_better\_points](#discord_ritoman.casino.Casino.calculate_better_points)
    * [calculate\_player\_bonus](#discord_ritoman.casino.Casino.calculate_player_bonus)
    * [calculate\_better\_bonus](#discord_ritoman.casino.Casino.calculate_better_bonus)

<a name="discord_ritoman.casino"></a>
# discord\_ritoman.casino

How to get points

- takedowns
- win
- ranked (positive % modifier)
- aram & RGM (negative % modifier )
- kp modifier?
- kda modifier?


bets calculated with amount of points player won

<a name="discord_ritoman.casino.Casino"></a>
## Casino

```python
class Casino()
```

<a name="discord_ritoman.casino.Casino.gamemode_multiplier"></a>
### gamemode\_multiplier

```python
 | @staticmethod
 | gamemode_multiplier(gamemode: GameMode) -> float
```

returns the multiplier for the given gamemode

<a name="discord_ritoman.casino.Casino.calculate_player_points"></a>
### calculate\_player\_points

```python
 | @staticmethod
 | calculate_player_points(takedowns: int, did_win: bool, gamemode: GameMode) -> int
```

returns the points won by the player in the league game

<a name="discord_ritoman.casino.Casino.calculate_better_points"></a>
### calculate\_better\_points

```python
 | @staticmethod
 | calculate_better_points(bet: int, did_win: bool, prediction: bool, gamemode: GameMode) -> int
```

returns the points won by the better in the league game

<a name="discord_ritoman.casino.Casino.calculate_player_bonus"></a>
### calculate\_player\_bonus

```python
 | @staticmethod
 | calculate_player_bonus(player_points: int, better_points: int) -> float
```

returns the multiplier for the player points based on the player points
won and the better points won

<a name="discord_ritoman.casino.Casino.calculate_better_bonus"></a>
### calculate\_better\_bonus

```python
 | @staticmethod
 | calculate_better_bonus(player_points: int, better_points: int) -> float
```

returns the multiplier for the better points based on the player points
won and the better points won

