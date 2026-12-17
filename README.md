# iplotLogging

General logging support for IDV components (MINT, iplotlib, ...).

`iplotLogging` is a small wrapper around Python's standard `logging` module. It gives every
component the same setup:

- one log file per process, rotated daily, in a shared directory;
- console output on `stdout`;
- each file line tagged with timestamp, host, user, process, logger and function name;
- helpers that delete old log and dump files.

## Requirements

- Python >= 3.9 (CI runs on Python 3.11, on Linux and Windows)
- No runtime dependencies outside the standard library. Test dependencies are in
  [pyproject.toml](pyproject.toml).

## Installation

From PyPI:

```bash
pip install iplotLogging
```

From source, with test dependencies:

```bash
git clone https://github.com/iplot-viz/iplotlogging.git
cd iplotlogging
pip install -e ".[test]"
```

## Quick start

```python
import iplotLogging.setupLogger as ls

logger = ls.get_logger(__name__)          # level from IPLOT_LOG_LEVEL, default INFO
logger.info("Application started")
logger.debug("Not shown at INFO level")

debug_logger = ls.get_logger("my.module", level="DEBUG")
debug_logger.debug("Shown")
```

Each message goes to the console and to the log file.

## Configuration

Configuration uses environment variables:

| Variable             | Default                              | Meaning                                                           |
|----------------------|--------------------------------------|-------------------------------------------------------------------|
| `IPLOT_LOG_PATH`     | `~/.local/1Dtool`                    | Base directory. Log files are written to `<IPLOT_LOG_PATH>/logs/`. |
| `IPLOT_LOG_FILENAME` | `mint_<hostname>_<pid>.log`          | Log file name.                                                    |
| `IPLOT_LOG_LEVEL`    | `INFO`                               | Default level when `get_logger` is called without `level`.        |
| `IPLOT_LOG_LIMIT`    | `10`                                 | Age in days after which `delete_older_*` removes files.           |
| `IPLOT_DUMP_PATH`    | `~/.local/1Dtool`                    | Base directory for dumps, cleaned by `delete_older_dumps` (`<IPLOT_DUMP_PATH>/dumps/`). |

> **Important:** the log file is created when `iplotLogging.setupLogger` is **first
> imported**, and `IPLOT_LOG_LIMIT` is also read at that moment. Set `IPLOT_LOG_PATH`,
> `IPLOT_LOG_FILENAME` and `IPLOT_LOG_LIMIT` before the import (for example in the shell
> or at the very top of your entry point). Changing them afterwards has no effect.

Example:

```bash
export IPLOT_LOG_PATH=/scratch/$USER/mint
export IPLOT_LOG_LEVEL=DEBUG
export IPLOT_LOG_LIMIT=30
python my_app.py          # logs go to /scratch/$USER/mint/logs/mint_<host>_<pid>.log
```

### Log levels

Accepted values (for `level=` and `IPLOT_LOG_LEVEL`): `DEBUG`, `INFO`, `WARNING`, `ERROR`,
`CRITICAL`. They are case-sensitive; any other value silently falls back to `INFO`.

The level resolution order is: `level` argument, then `IPLOT_LOG_LEVEL`, then `INFO`.

## Log file format

Each line in the file looks like:

```
[2026-12-17T10:42:03.512][myhost:jdoe][MainProcess:12345][my.module-load_data][INFO]Application started
```

i.e. `[timestamp.ms][host:user][process:pid][logger-function][LEVEL]message`.

The console output contains only the message text.

The file handler is a `TimedRotatingFileHandler`: the file is rotated every day and the
10 most recent rotated files are kept.

## Cleaning old files

```python
import iplotLogging.setupLogger as ls

logger = ls.get_logger(__name__)
ls.delete_older_logs(logger)    # cleans <IPLOT_LOG_PATH>/logs
ls.delete_older_dumps(logger)   # cleans <IPLOT_DUMP_PATH>/dumps
```

Rules:

- files modified more than `IPLOT_LOG_LIMIT` days ago (default 10) are deleted;
- the 5 most recent files in the directory are always kept, whatever their age;
- each deletion is logged at INFO level and failures at WARNING level; no exception is raised;
- it is safe for several instances to run the cleanup at once (files deleted by
  another process are skipped).

`delete_older_files(logger, path, days)` does the same for any directory.

## API reference

All functions live in `iplotLogging.setupLogger`.

| Name                                   | Description                                                                 |
|----------------------------------------|-----------------------------------------------------------------------------|
| `get_logger(name, level=None)`         | Returns `logging.getLogger(name)` with level set and the file and stdout handlers attached. |
| `format_level(lvl)`                    | Converts a level name (`"DEBUG"`, ...) to the `logging` constant; unknown → `logging.INFO`. |
| `get_file_handler()`                   | Builds a new rotating file handler using the configuration above.          |
| `FileHandlerIplot.fhandler`            | The shared file handler, created at import and used by every logger.       |
| `delete_older_logs(logger)`            | Cleans the logs directory (see above).                                     |
| `delete_older_dumps(logger)`           | Cleans the dumps directory (see above).                                    |
| `delete_older_files(logger, path, days)` | Generic cleanup of `path`.                                               |
| `HostnameFilter`, `UserFilter`         | Filters that add `hostname` and `username` to log records.                 |

The package version is available as `iplotLogging.__version__`.

### Notes

- `get_logger` can safely be called several times with the same name: it returns the same
  logger, updates its level, and attaches the handlers only once.
- Child loggers created with `logging.getLogger("my.module.sub")` propagate to the parent
  logger and use its handlers, so there is no need to call `get_logger` for each of them.

## Running the tests

```bash
pip install -e ".[test]"
pytest --cov=iplotLogging
```

## Contributing

1. Fork the repository.
2. Create your feature branch: `git checkout -b my-new-feature`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin my-new-feature`
5. Open a pull request against `develop`.

## License

MIT
