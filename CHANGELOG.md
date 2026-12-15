# Changelog

## 0.1.0

First version.

- The store: `Config`, an ordered list of settings with an index, origins
  (source and line), `set`, `get`, `find`, `remove`, `merge`, `origin`,
  `sections`, `keys`, and optional ASCII case-insensitive names.
- INI: a documented dialect with options (separators, comment characters,
  inline comments, quoting, backslash continuation, indented multi-line
  values, valueless keys, duplicate-key policies, keys before the first
  section, git-style subsections, name case), presets for Python's
  `configparser` and `git config`, typed errors with lines, and the
  format-preserving `IniFile`: `ini_parse`, `ini_get`, `ini_set`,
  `ini_remove`, `ini_remove_section`, `ini_write`. `ini_write_config` writes
  a `Config`.
- `.env` files: `dotenv_load`, following python-dotenv's rules, with shell
  expansion of `$NAME`, `${NAME}`, `${NAME:-default}` and `${NAME-default}`
  and a policy for undefined variables.
- Java `.properties` files: `properties_load` (ISO 8859-1 or UTF-8) and
  `properties_write`.
- The environment: `environ`, `env_parse`, `env_map` (`APP_SERVER__PORT` to
  `server.port`), `env_name`; `--set` overrides with `overrides`.
- Typed access to strings, integers with ranges, numbers, booleans,
  durations, sizes, lists and enumerations, each required, optional and with
  a fallback; the `parse_` functions behind them.
- Schemas: `field` and the `field_` functions, `validate` (missing, type,
  range, unknown with a suggestion, deprecated aliases), `render_problems`,
  `sample_ini`, `markdown_table`, `dump` with secrets masked,
  `schema_defaults` and `merge_schema`.
- Layering: `load_layered` (defaults, INI file, `.env` file, environment,
  overrides).
- Examples: `confdemo`, `inifmt`.
