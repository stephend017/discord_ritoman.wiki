# Table of Contents

* [discord\_ritoman.utils](#discord_ritoman.utils)
  * [unix\_time\_millis](#discord_ritoman.utils.unix_time_millis)
  * [create\_logger](#discord_ritoman.utils.create_logger)
  * [dynamic\_import\_class](#discord_ritoman.utils.dynamic_import_class)
  * [get\_db\_uri](#discord_ritoman.utils.get_db_uri)
  * [with\_logging](#discord_ritoman.utils.with_logging)

<a name="discord_ritoman.utils"></a>
# discord\_ritoman.utils

<a name="discord_ritoman.utils.unix_time_millis"></a>
## unix\_time\_millis

```python
unix_time_millis(dt: datetime.datetime) -> float
```

Returns the number of ms since the EPOCH

**Arguments**:

- `dt` _float_ - The timestamp to convert in
  seconds. This can be derived from
  `datetime.datetime.now()`
  

**Returns**:

- `float` - The time in ms since the epoch

<a name="discord_ritoman.utils.create_logger"></a>
## create\_logger

```python
create_logger(path: str) -> logging.Logger
```

Creates a logger for a given file path

Note: `path` should be `__file__` in most cases

**Arguments**:

- `path` _str_ - the path of the file (should be `__file__`)
  

**Returns**:

- `logging.Logger` - The logger created for the given file

<a name="discord_ritoman.utils.dynamic_import_class"></a>
## dynamic\_import\_class

```python
dynamic_import_class(module_name: str, class_name: str) -> Any
```

Dynamically imports a class from a given module

**Arguments**:

- `module_name` _str_ - the module to dynamically load
- `class_name` _str_ - the class to dynamically load
  

**Returns**:

- `Any` - the class from the module specified

<a name="discord_ritoman.utils.get_db_uri"></a>
## get\_db\_uri

```python
get_db_uri(db_type: str, user: str, password: str, host: str, port: int, db_name: str) -> str
```

builds a database uri from the given parameters

**Arguments**:

- `db_type` _str_ - the type of database being accessed
- `user` _str_ - the name of the user who has access to
  the database on the host machine
- `password` _str_ - the password for the user
- `host` _str_ - the IP address of the host machine
- `port` _int_ - the port to access the DB on
- `db_name` _str_ - the name of the database to access
  

**Returns**:

- `str` - the full db uri

<a name="discord_ritoman.utils.with_logging"></a>
## with\_logging

```python
with_logging(func: Any, logger: logging.Logger, log_message: str = "Function failed", default: Any = None, **kwargs: Any, ,) -> Any
```

Runs a specified function within a try catch block and
logs an errors.

