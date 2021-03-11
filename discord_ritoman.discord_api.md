# Table of Contents

* [discord\_ritoman.discord\_api](#discord_ritoman.discord_api)
  * [send\_discord\_message](#discord_ritoman.discord_api.send_discord_message)

<a name="discord_ritoman.discord_api"></a>
# discord\_ritoman.discord\_api

<a name="discord_ritoman.discord_api.send_discord_message"></a>
#### send\_discord\_message

```python
send_discord_message(message: str, tts: bool = False)
```

Sends a message to the discord server

To @ a user it must be in the following format
<@user_id> where user_id is the discord id for
that user.

**Arguments**:

- `message` _str_ - the literal text to send.

