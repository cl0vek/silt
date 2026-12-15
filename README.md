# Silt

Application configuration for Cave. Silt reads INI files, `.env` files,
Java `.properties` files, environment variables and `--set` arguments into
one ordered store, a `Config`, in which every setting remembers where it came
from (`app.ini:12`, `$APP_SERVER__PORT`, `--set`). It lays those sources over
each other in a documented order, reads typed values back (integers with
ranges, durations, sizes, lists, ...), checks the whole configuration against
a schema and reports every problem with its origin, and writes sample files,
Markdown documentation and dumps with secrets masked. INI files can also be
edited in place: `IniFile` keeps every comment, blank line and space, and
changes only the text of the values it sets.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:silt=../silt/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`silt::ini_load`). Import a type
only to write its name: `use silt::Config` for a parameter, `use
silt::ValueType` to declare schema fields, `use silt::Quotes`,
`silt::Duplicates` or `silt::Undefined` to change a dialect option. `match`
arms on an `ErrorKind` or a `LineKind` need no import.

Silt uses only `std` and `fs`. It was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### Reading a file and its values

A setting is named by its section and key joined with a dot:
`server.port` is `port` under `[server]`. Values are bytes; the typed
getters parse them, each in three forms: `get_i64` (an error when the setting
is missing or malformed), `get_i64_opt` (`Ok(None)` when it is missing) and
`get_i64_or` (a fallback for both).

```cave
use silt::Config

fn main() -> i32 {
    let text = std::bytes_from_str("; Service settings\nname = shop\n\n[server]\nport = 8080\ntimeout = 1m30s\nmax_body = 10MiB\nhosts = a.example, b.example\n")
    let options = silt::ini_options()
    match silt::ini_load(&text, "app.ini", &options) {
        Ok(cfg) => {
            // Typed reads: required, with a fallback, or optional.
            match silt::get_i64(&cfg, "server.port", 1, 65535) {
                Ok(port) => { print(port) }                                     // 8080
                Err(e) => { return 1 }
            }
            print(silt::get_duration_ms_or(&cfg, "server.timeout", 30000))     // 90000
            print(silt::get_size_bytes_or(&cfg, "server.max_body", 0))         // 10485760
            print(silt::get_bool_or(&cfg, "server.debug", false))              // false
            match silt::get_list(&cfg, "server.hosts") {
                Ok(hosts) => { print(&hosts[1]) }                               // b.example
                Err(e) => { return 1 }
            }

            // Where a setting came from.
            var where: bytes = seq_new()
            let found = silt::origin(&cfg, "server.port", &mut where)
            print(&where)                                                       // app.ini:5

            // A value of the wrong type is an error that says where it is.
            match silt::get_bool(&cfg, "name") {
                Ok(v) => { }
                Err(e) => {
                    var msg: bytes = seq_new()
                    silt::render_error(&e, &mut msg)
                    print(&msg)   // app.ini:2: name: "shop" is not a boolean (true/false, yes/no, on/off, 1/0)
                }
            }
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            silt::render_error(&e, &mut msg)
            print(&msg)
            return 1
        }
    }
}
```

To read a file from disk, `silt::read_file(path)` returns its bytes or an
`Io` error naming the path.

### A schema, layers and problems

A `Schema` declares the settings a program reads: type, range or allowed
words, default, whether it is required or secret, and old names that still
work. `schema_defaults` makes the first layer, and `merge_schema` lays each
further source on top, renaming deprecated names as it goes. `validate`
then reports every problem at once, and `dump` shows the result with
origins.

```cave
use silt::Schema
use silt::ValueType

fn schema() -> Schema {
    var s = silt::new_schema()
    let port = silt::field(&mut s, "server.port", ValueType::Int, "Port to listen on.")
    silt::field_range(&mut s, port, 1, 65535)
    silt::field_default(&mut s, port, "8080")
    silt::field_alias(&mut s, port, "server.http_port")       // an old name
    let level = silt::field(&mut s, "log.level", ValueType::Enum, "Least severe message logged.")
    silt::field_allowed(&mut s, level, "debug, info, warn, error")
    silt::field_default(&mut s, level, "info")
    let pw = silt::field(&mut s, "db.password", ValueType::Str, "Database password.")
    silt::field_required(&mut s, pw)
    silt::field_secret(&mut s, pw)
    return s
}

fn main() -> i32 {
    let s = schema()
    // Layer 1: the schema's defaults.
    var cfg = silt::schema_defaults(&s)
    // Layer 2: a file.
    let text = std::bytes_from_str("[server]\nhttp_port = 9000\n\n[log]\nlevle = debug\n")
    let options = silt::ini_options()
    match silt::ini_load(&text, "app.ini", &options) {
        Ok(file) => { silt::merge_schema(&mut cfg, &file, &s) }
        Err(e) => { return 1 }
    }
    // Layer 3: the environment (normally `silt::environ()`), APP_ variables only.
    let block = std::bytes_from_str("APP_DB__PASSWORD=hunter2\0HOME=/home/me\0")
    let env = silt::env_parse(&block)
    let mapped = silt::env_map(&env, "APP_", "__")
    silt::merge_schema(&mut cfg, &mapped, &s)

    var out: bytes = seq_new()
    silt::dump(&cfg, &s, &mut out)
    let problems = silt::validate(&s, &cfg)
    let errors = silt::render_problems(&problems, &mut out)
    let w = fs::write_all(1, &out)
    print(errors)
    return 0
}
```

```text
server.port = 9000  # app.ini:2
log.level   = info  # defaults
log.levle   = debug  # app.ini:5
db.password = ********  # $APP_DB__PASSWORD
app.ini:2: warning: server.http_port: is a deprecated name; use server.port
app.ini:5: log.levle: unknown setting (did you mean log.level?)
1
```

`render_problems` returns the number of errors; warnings (deprecated names)
are not counted. Each problem is an `Error` value with `kind`, `source`,
`line`, `name`, `value` and `hint` fields, for programs that report problems
their own way.

### The layering recipe

`load_layered` does the layering above from paths, in this fixed order,
each layer overriding the ones before it:

    schema defaults <- INI file <- .env file <- environment <- --set overrides

The `.env` file holds environment-style names (`APP_SERVER__PORT=1`), so it
is mapped with the same prefix and separator as the environment. Files that
do not exist are left out unless `skip_missing` is turned off.

```cave
use silt::Schema
use silt::ValueType

fn main() -> i32 {
    var s = silt::new_schema()
    let port = silt::field(&mut s, "server.port", ValueType::Int, "Port to listen on.")
    silt::field_default(&mut s, port, "8080")

    var src = silt::sources()
    src.ini_path = std::bytes_from_str("/etc/myapp/config.ini")   // left out if missing
    src.dotenv_path = std::bytes_from_str(".env")                 // left out if missing
    src.env_prefix = std::bytes_from_str("MYAPP_")                // MYAPP_SERVER__PORT
    push(src.overrides, std::bytes_from_str("server.port=9999"))  // from --set

    var env = silt::new_config()
    match silt::environ() {
        Ok(e) => { env = e }
        Err(e) => { }
    }
    match silt::load_layered(&s, &src, &env) {
        Ok(cfg) => {
            print(silt::get_i64_or(&cfg, "server.port", 0))     // 9999
            var where: bytes = seq_new()
            let found = silt::origin(&cfg, "server.port", &mut where)
            print(&where)                                       // --set
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            silt::render_error(&e, &mut msg)
            print(&msg)
            return 2
        }
    }
}
```

The result is not validated: call `validate` next. `environ()` reads
`/proc/self/environ`, so it is Linux-only and gives the environment the
process started with.

### Editing an INI file in place

`ini_parse` keeps every line. `ini_set` changes only the value text of an
existing key (the key's spelling, the spacing and a trailing comment stay);
a new key goes after the last key of its section, laid out like its
neighbours; a new section goes at the end. Values are quoted when the
dialect needs it, and `ini_set` returns false, changing nothing, when a value
cannot be written in the dialect at all.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("# Mail relay\n[smtp]\nhost = mail.example.org   ; the relay\nport = 25\n\n[queue]\ndir = /var/spool/relay\n")
    var options = silt::ini_options()
    options.inline_comments = true
    match silt::ini_parse(&text, "relay.ini", &options) {
        Ok(doc) => {
            var d = doc
            let a = silt::ini_set(&mut d, "smtp", "port", "587")        // changed in place
            let b = silt::ini_set(&mut d, "smtp", "user", "ops ; night") // quoted, as " ;" starts a comment
            let c = silt::ini_set(&mut d, "limits", "max_size", "10MiB") // a new section
            let r = silt::ini_remove(&mut d, "queue", "dir")
            var out: bytes = seq_new()
            silt::ini_write(&d, &mut out)
            let w = fs::write_all(1, &out)
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

```text
# Mail relay
[smtp]
host = mail.example.org   ; the relay
port = 587
user = "ops ; night"

[queue]

[limits]
max_size = 10MiB
```

A file that is parsed and written without changes comes out byte for byte
the same, byte order mark and CRLF line endings included; lines that
`ini_set` adds use the file's line ending.

### `.env` files

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("# .env\nexport HOST=db.internal\nPORT=5432 # default port\nURL=postgres://${HOST}:${PORT}/${DB:-app}\nGREETING=\"Hello,\\n  world\"\nRAW='no $expansion here'\n")
    // The environment that $VAR references fall back to (normally `silt::environ()`).
    let env = silt::new_config()
    let options = silt::dotenv_options()
    match silt::dotenv_load(&text, ".env", &options, &env) {
        Ok(vars) => {
            var out: bytes = seq_new()
            let a = silt::get(&vars, "URL", &mut out)
            print(&out)                     // postgres://db.internal:5432/app
            out = seq_new()
            let b = silt::get(&vars, "GREETING", &mut out)
            print(&out)                     // Hello, (newline) "  world"
            out = seq_new()
            let c = silt::get(&vars, "RAW", &mut out)
            print(&out)                     // no $expansion here
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            silt::render_error(&e, &mut msg)
            print(&msg)
            return 1
        }
    }
}
```

The variables are settings outside any section. To use them as settings
with dotted names, map them as the environment is mapped:
`env_map(&vars, "APP_", "__")`.

### `.properties` files

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("# app.properties\nserver.port = 8080\ngreeting = caf\\u00e9 \\\n    au lait\nkey\\ with\\ spaces : yes\n")
    match silt::properties_load(&text, "app.properties", true) {
        Ok(c) => {
            var cfg = c
            var out: bytes = seq_new()
            let a = silt::get(&cfg, "greeting", &mut out)
            print(&out)                                         // café au lait
            print(silt::get_bool_or(&cfg, "key with spaces", false))   // true

            // Write it back, ASCII only, as Properties.store does.
            silt::set(&mut cfg, "greeting", "crème brûlée")
            var file: bytes = seq_new()
            let ok = silt::properties_write(&cfg, true, &mut file)
            let w = fs::write_all(1, &file)
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

```text
café au lait
true
server.port=8080
greeting=crème brûlée
key\ with\ spaces=yes
```

## Formats

### INI

There is no INI standard, so the dialect is a set of options in
`IniOptions`. Start from one of the three presets and change fields.

| Option | `ini_options()` | `ini_options_python()` | `ini_options_git()` | Meaning |
|---|---|---|---|---|
| `colon` | on | on | off | `key: value` as well as `key = value`; the first separator on the line splits it |
| `hash_comments`, `semicolon_comments` | on | on | on | which characters start a comment line (after optional whitespace) |
| `inline_comments` | off | off | on | a comment may follow a value |
| `inline_needs_space` | on | on | off | ... but only after a space or tab (`a = b;c` keeps `;c`) |
| `quotes` | `Whole` | `Off` | `Git` | `Whole`: a value that is one `"..."` string loses its quotes and decodes `\n \t \r \\ \"` (another escape is `BadEscape`); `Git`: quotes open and close anywhere and `\n \t \b \\ \"` are decoded, as `git config` does; `Off`: quotes are text |
| `single_quotes` | off | off | off | with `Whole`, a value that is one `'...'` string is taken literally |
| `continuation` | off | off | (git rule) | a value ending in a backslash continues on the next line, whose leading whitespace is dropped |
| `multiline` | off | on | off | lines indented deeper than their key continue its value, joined with newlines (configparser) |
| `multiline_blank_lines` | off | on | off | blank lines inside such a value are kept rather than ending it |
| `allow_no_value` | off | off | on | a key without a separator is a flag (`Entry.flag`; `get_bool` reads it as true) |
| `duplicates` | `LastWins` | `LastWins` | `LastWins` | a key given twice: `LastWins`, `FirstWins`, `Error` (`DuplicateKey`), or `Collect` into a list value |
| `global_keys` | on | off | off | keys before the first section (empty section name); otherwise `NoSection` |
| `subsections` | off | off | on | `[name "sub"]` is the section `name.sub` |
| `lower_keys`, `lower_sections` | off | keys | both | store names in ASCII lower case (a git subsection keeps its case) |

Always: leading and trailing whitespace of keys, values and section names is
dropped (except inside quotes); a section that appears twice continues where
it left off; a UTF-8 byte order mark is skipped; lines end with LF or CRLF;
NUL bytes and invalid UTF-8 pass through. Text after `]` other than a
comment, an empty `[]`, an unclosed header, a separator with no key before
it, and a line that is none of the above are errors with the line number.

### `.env`

`dotenv_load` follows python-dotenv where the formats agree:

- Blank lines and `#` comment lines are skipped; `export ` before a name is
  ignored; spaces around the name, the `=` and the value are ignored.
- A name is letters, digits, `_`, `.` and `-`; anything else is `BadKey`.
  `NAME` alone is a flag with an empty value.
- An unquoted value runs to the end of the line. A `#` after a space or
  tab starts a comment (`A=b#c` is `b#c`, `A=b #c` is `b`).
- `'single'` quotes are literal apart from `\'` and `\\`. `"double"` quotes
  decode `\\ \' \" \a \b \f \n \r \t \v`. Both may span lines; after the
  closing quote only a comment may follow.
- Unquoted and double-quoted values expand `$NAME`, `${NAME}`,
  `${NAME:-default}` (unset or empty) and `${NAME-default}` (unset), with
  nested defaults to a depth of 16; `\$` is a literal `$`. A reference sees
  the lines above it, then the environment passed in (`env_first` reverses
  that). Since only earlier lines count, there are no cycles:
  `PATH=$PATH:/opt/bin` extends the inherited `PATH`. An undefined name
  expands to nothing, stays as written, or is an error, as `undefined`
  says (`Undefined::Empty`, `Keep`, `Error`).
- A name defined twice keeps its first place and takes the last value.

### `.properties`

`properties_load` follows `java.util.Properties.load`: lines end with LF, CR
or CRLF; `#` and `!` start comment lines; an odd number of backslashes at
the end of a line continues it, and the next line's leading whitespace is
skipped; the key ends at the first unescaped `=`, `:` or whitespace; escapes
are `\t \n \r \f \uXXXX`, and a backslash before any other character stands
for that character. With `latin1` the input is ISO 8859-1, as
`load(InputStream)` reads it; otherwise UTF-8, as `load(Reader)`. Keys are
split at their last dot, so `server.port` is the same setting as `port`
under `[server]` in an INI file. `properties_write` escapes as
`Properties.store`, with `\uXXXX` for non-ASCII characters when `ascii` is
set.

### The environment

`env_parse` reads a NUL-separated `NAME=VALUE` block; `environ` reads the
process's from `/proc/self/environ`. Each variable is a setting outside any
section, with the origin `$NAME`. `env_map(env, prefix, separator)` keeps
the variables that start with `prefix`, splits the rest at `separator`,
lowers it to ASCII lower case and joins it with dots: with `APP_` and `__`,
`APP_SERVER__PORT` is `server.port` and `APP_LOG_LEVEL` is `log_level`.
`env_name(prefix, name)` goes the other way.

### Values

| Type | Accepted | Getter |
|---|---|---|
| string | anything | `get_str` |
| integer | optional sign, decimal digits or `0x` and hex digits, within `i64` and the given range | `get_i64` |
| number | a finite decimal number (`3`, `-0.5`, `1e9`); not `inf` or `nan` | `get_f64` |
| boolean | `true yes on 1` and `false no off 0`, any ASCII case; a bare flag is true | `get_bool` |
| duration | `NUMBER UNIT` parts: `ms s m h d w`, any case, fractions allowed (`250ms`, `1h30m`, `1.5h`, `2m 30s`); a bare `0`; result in milliseconds, rounded | `get_duration_ms` |
| size | a number, optional spaces and a unit: none or `b` is bytes; `k m g t p e` alone or with `i` or `iB` are powers of 1024 (`64k`, `10MiB`); with `B` alone powers of 1000 (`10MB` is 10 000 000); any case; result in bytes, rounded | `get_size_bytes` |
| list | comma-separated items, trimmed; `"double"` items keep commas (with `\"` and `\\`), `'single'` items are literal; one trailing comma is ignored | `get_list` |
| enumeration | one of a comma-separated list of words, any ASCII case; the getter returns its position | `get_enum` |

All of them ignore whitespace around the value. Every getter has `_opt` and
`_or` forms; the `parse_` functions (`parse_i64`, `parse_duration_ms`, ...)
read a value directly.

## API

All functions are in the module `silt`. `cfg` is a `&Config` (or `&mut
Config` for the functions that change it); a name is a dotted name such as
`"server.port"`. Functions that append to `out` never clear it.

### The store

| Function | Does |
|---|---|
| `new_config() -> Config` | An empty store; names are case-sensitive. |
| `set(cfg, name: &str, value: &str)`, `set_bytes(cfg, name: &[u8], value: &[u8])` | Sets a value with the origin `program`; a new name is split at its last dot. |
| `set_from(cfg, section, key, value: &[u8], source: i32, line: i32, flag: bool) -> i32` | Sets with an explicit origin; returns the entry index. |
| `add_source(cfg, name: &[u8]) -> i32` | The id of a source name, for `set_from`. |
| `get(cfg, name, out) -> bool`, `get_in(cfg, section, key, out) -> bool` | Appends the value; false when absent. |
| `has(cfg, name) -> bool`, `count(cfg) -> i32` | Presence; the number of settings. |
| `find(cfg, name: &[u8]) -> i32`, `find_in(cfg, section, key: &[u8]) -> i32` | The entry index, or -1. |
| `entry_value`, `entry_name`, `entry_origin(cfg, i: i32, out) -> bool` | Append the value, dotted name, or origin (`file:line`) of entry `i`. |
| `origin(cfg, name, out) -> bool`, `is_flag(cfg, name) -> bool` | The origin of a setting; whether it was a bare key. |
| `remove(cfg, name) -> bool`, `remove_bytes` | Removes a setting (linear time). |
| `sections(cfg) -> [bytes]`, `keys(cfg, section: &str) -> [bytes]` | Section names in order of first use; the keys of one section in order. |
| `merge(base: &mut Config, top: &Config)` | Lays `top` over `base`, keeping origins; known names keep their place. |
| `set_ignore_case(cfg, ignore: bool)` | ASCII case-insensitive names. |
| `read_file(path: &str) -> Result<bytes, Error>` | A whole file, or an `Io` error. |

`Config.entries` is a public sequence of `Entry` (`section`, `key`, `value`,
`source`, `line`, `flag`, `was`) in insertion order, and `Config.sources`
holds the source names; read them freely, but change the store only through
the functions, which keep its index in step.

### Typed access

| Function | Does |
|---|---|
| `get_str(cfg, name) -> Result<bytes, Error>` | The value; `_opt` gives `Option<bytes>`, `_or(cfg, name, fallback: &str)` a fallback. |
| `get_i64(cfg, name, low: i64, high: i64) -> Result<i64, Error>` | An integer in a range (`i64_min()`, `i64_max()` for none); `_opt` takes the range too, `_or(cfg, name, fallback)` does not. |
| `get_f64`, `get_bool`, `get_duration_ms`, `get_size_bytes`, `get_list` | The other types, each with `_opt` (`Result<Option<T>, Error>`) and `_or(cfg, name, fallback)`; `get_list_or` takes its fallback as list text. |
| `get_enum(cfg, name, allowed: &str) -> Result<i32, Error>` | The position of the value in a comma-separated word list; `_opt`, `_or(cfg, name, allowed, fallback)`. |
| `parse_i64`, `parse_f64`, `parse_bool`, `parse_duration_ms`, `parse_size_bytes(value: &[u8]) -> Option<...>` | The parsers behind the getters. |
| `parse_list(value, out: &mut [bytes]) -> bool`, `append_list_item(out: &mut bytes, item)` | Split a list; write an item so that `parse_list` gives it back. |

### Errors

| Item | Does |
|---|---|
| `Error` | `kind: ErrorKind`, `source`, `line` (0 for none; the OS error number for `Io`), `name`, `value`, `hint`. |
| `ErrorKind` | `Io`, `TooLarge`, `BadSection`, `EmptyKey`, `MissingSeparator`, `NoSection`, `DuplicateKey`, `UnterminatedQuote`, `BadEscape`, `TrailingText`, `BadKey`, `BadSubstitution`, `UndefinedVariable`, `TooDeep`, `BadOverride`, `Missing`, `NotInteger`, `NotNumber`, `NotBool`, `NotDuration`, `NotSize`, `NotList`, `NotAllowed`, `OutOfRange`, `BadUnicode`, `Unknown`, `Deprecated`. |
| `render_error(e: &Error, out)` | Appends `SOURCE:LINE: NAME: "value" what is wrong (hint)`, without a newline. |
| `is_warning(e: &Error) -> bool` | True for `Deprecated` only. |
| `max_input_len() -> i32` | The largest input a reader takes, 268435456 bytes. |

### INI

| Function | Does |
|---|---|
| `ini_options()`, `ini_options_python()`, `ini_options_git() -> IniOptions` | The dialect presets. |
| `ini_load(input: &[u8], name: &str, options) -> Result<Config, Error>` | Reads a file into a store, applying the duplicates policy. |
| `ini_parse(input, name, options) -> Result<IniFile, Error>` | Reads a file keeping every line. |
| `ini_config(doc: &IniFile) -> Config` | The settings of a parsed file. |
| `ini_get(doc, section, key, out) -> bool`, `ini_get_bytes`, `ini_has` | Read one value from an `IniFile`. |
| `ini_set(doc, section, key, value) -> bool`, `ini_set_bytes` | Change or add a value with the least change to the text. |
| `ini_remove(doc, section, key) -> bool` | Removes every line setting the key, with its continuation lines. |
| `ini_remove_section(doc, section) -> bool` | Removes a section's headers and lines, keeping comments above the next header. |
| `ini_write(doc, out)` | The file's text. |
| `ini_new(options) -> IniFile` | An empty file to build with `ini_set`. |
| `ini_write_config(cfg, options, out) -> bool` | Writes a store as INI, sections in order of first use. |

`IniFile.lines` holds one `IniLine` per line (`kind: LineKind` = `Blank`,
`Comment`, `Section`, `Key` or `Continuation`, the exact `raw` bytes, and
for keys the normalized `section`, `key` and decoded `value`).

### Other sources

| Function | Does |
|---|---|
| `dotenv_options() -> DotenvOptions` | `expand` on, `undefined: Undefined::Empty`, `env_first` off. |
| `dotenv_load(input, name, options, env: &Config) -> Result<Config, Error>` | Reads a `.env` file; `env` is where references fall back to. |
| `properties_load(input, name, latin1: bool) -> Result<Config, Error>` | Reads a `.properties` file. |
| `properties_write(cfg, ascii: bool, out) -> bool` | Writes one; false when `ascii` meets invalid UTF-8. |
| `environ() -> Result<Config, Error>`, `env_parse(data: &[u8]) -> Config` | The process environment; an environment block. |
| `env_map(env, prefix: &str, separator: &str) -> Config` | Environment names to settings. |
| `env_name(prefix: &str, name: &[u8]) -> bytes` | A setting's environment variable. |
| `overrides(args: &[bytes]) -> Result<Config, Error>` | `NAME=VALUE` items with the origin `--set`. |

### Schemas and layering

| Function | Does |
|---|---|
| `new_schema() -> Schema` | An empty schema. |
| `field(s, name, kind: ValueType, help) -> i32` | Declares a field (`Str`, `Int`, `Float`, `Bool`, `Duration`, `Size`, `List`, `Enum`). |
| `field_required`, `field_secret(s, id)` | Marks a field. |
| `field_default(s, id, value: &str)`, `field_range(s, id, low, high)`, `field_allowed(s, id, words: &str)`, `field_alias(s, id, old: &str)` | Default, range (milliseconds for durations, bytes for sizes), enumeration words, deprecated name. |
| `schema_find(s, name: &[u8]) -> i32` | The field of a name or alias, or -1. |
| `schema_defaults(s) -> Config` | The defaults, with the origin `defaults`. |
| `merge_schema(base, top, s)` | `merge`, renaming aliases (recorded in `Entry.was`). |
| `validate(s, cfg) -> [Error]` | Every problem: `Unknown` (with a suggestion), `Deprecated`, type and range errors, then `Missing`. |
| `render_problems(problems: &[Error], out) -> i32` | One line each; returns the number of errors. |
| `sample_ini(s, out)` | A commented sample INI file with the defaults. |
| `markdown_table(s, env_prefix: &str, out)` | A Markdown table of the settings. |
| `dump(cfg, s, out)` | `name = value  # origin` lines with secrets masked. |
| `looks_secret(name: &[u8]) -> bool` | Whether a name suggests a secret (`password`, `token`, ...). |
| `sources() -> Sources`, `load_layered(s, src: &Sources, env) -> Result<Config, Error>` | The layering recipe. |

## Known differences

- **configparser:** section names are trimmed (`[ a ]` is `a`) and text
  after `]` is an error, where configparser keeps the spaces and ignores the
  text; `DEFAULT` is an ordinary section; there is no `%(name)s`
  interpolation (as `interpolation=None`); keys are lowered in ASCII only.
- **git config:** key and section characters are not checked (git rejects
  `1key` or `a_b`); a comment after a bare key is accepted (git rejects
  it); `[include]` is not followed.
- **python-dotenv:** silt expands bare `$NAME` and `${NAME-default}`, uses a
  `:-` default for an empty variable as a shell does (python-dotenv only for
  an unset one), does not expand single-quoted values, rejects names outside
  `[A-Za-z0-9_.-]` and text after a closing quote (python-dotenv skips such
  lines with a warning), and does not take a lone CR as a line end.
- **Node's `dotenv` and `util.parseEnv`:** they end an unquoted value at any
  `#` and accept backtick quotes; neither expands variables.
- **java.util.Properties:** a lone `\uD800`-`\uDFFF` escape becomes U+FFFD
  (Java keeps the lone surrogate); invalid UTF-8 in UTF-8 mode is kept as it
  is (Java's reader replaces it); the store keeps file order (Java's
  `Properties` has none).

## Limits

- **Input size:** each reader takes at most 268435456 bytes (256 MiB);
  longer input is `TooLarge`.
- **Time:** reading is linear in the input; a 10 MB INI, `.env` or
  `.properties` file of 200 000 settings reads in under half a second with a release
  build. Names are found through `std::Map`, whose FNV-1a hash is not keyed,
  so input made to collide can make lookups slow. `remove` and each
  `ini_set` that adds a line take time linear in the store or file.
- **Environment:** `environ` is Linux-only (`/proc/self/environ`) and a
  snapshot of the environment at process start; silt never changes the
  environment.
- **Case:** `set_ignore_case`, the `lower_` options, boolean words, units and
  `env_map` fold ASCII letters only.
- **Expansion:** `.env` defaults nest at most 16 deep (`TooDeep`).
- `Config`, `IniFile`, `Schema` and their parts have public fields because
  Cave has no private ones. Change them only through the functions.

## Examples

- `examples/confdemo`: a schema, the full layering recipe (defaults,
  `demo.ini`, `demo.env`, `DEMO_` environment variables, `--set`), a dump
  with origins and a masked password, and the problems found; `--sample`
  and `--markdown` print the generated sample file and table.
- `examples/inifmt`: changes settings in an INI file without disturbing the
  rest, in the default, Python or git dialect.

```sh
quarry build --compiler /path/to/cave --manifest examples/confdemo/quarry.manifest
DEMO_LOG__LEVEL=debug examples/confdemo/quarry-out --ini examples/confdemo/demo.ini \
    --env examples/confdemo/demo.env --set server.workers=0
```

```text
Settings:
name            = demo  # examples/confdemo/demo.ini:2
server.host     = 0.0.0.0  # examples/confdemo/demo.ini:5
server.port     = 8080  # examples/confdemo/demo.ini:6
server.workers  = 0  # --set
server.timeout  = 1m30s  # examples/confdemo/demo.ini:7
server.max_body = 10MiB  # examples/confdemo/demo.ini:8
log.level       = debug  # $DEMO_LOG__LEVEL
log.color       = false  # defaults
cache.ttl       = 5m  # examples/confdemo/demo.env:3
log.colour      = yes  # examples/confdemo/demo.ini:12
db.url          = postgres://db.internal/app  # examples/confdemo/demo.ini:15
db.password     = ********  # examples/confdemo/demo.env:2

Problems:
examples/confdemo/demo.ini:6: warning: server.http_port: is a deprecated name; use server.port
--set: server.workers: "0" is out of range (expected 1 to 64)
examples/confdemo/demo.ini:12: log.colour: unknown setting (did you mean log.color?)
```

```sh
quarry build --compiler /path/to/cave --manifest examples/inifmt/quarry.manifest
examples/inifmt/quarry-out examples/inifmt/sample.ini --set smtp.port=587 \
    --set smtp.tls=on --unset queue.dir --set limits.max_size=10MiB
```

```text
# Mail relay settings.

[smtp]
host    = mail.example.org   ; the relay
port    = 587
# Leave empty for no authentication.
user    =
tls     = on

[queue]

[limits]
max_size = 10MiB
```

## Tests

```sh
cave test tests/silt_test.cave --dep silt=src
```

Run from the package directory: the layering tests read `tests/data/`.
The tests cover the store, every value syntax and its limits, each INI
option and preset, the `IniFile` editor (exact round trips, in-place
changes, new keys and sections, removal, and seeded random property tests
that set values in every dialect and read them back), `.env` quoting and
expansion rules, the `.properties` rules and writer, environment mapping,
schemas, validation, the generators and the layering recipe.

The readers were also compared with independent implementations over
randomly generated files (the generators stay inside the documented common
ground listed under Known differences):

| Check | Files | Result |
|---|---|---|
| INI, Python dialect vs `configparser` (Python 3) | 3000 | 2576 same settings, 424 rejected by both, 0 differ |
| INI, git dialect vs `git config --list` | 3000 | 2761 same, 239 rejected by both, 0 differ |
| `ini_set` edits read back by `configparser` | 3000 | 5221 edits, 2284 refused as unwritable, 3000 read back as expected |
| `ini_set` edits read back by `git config` | 3000 | 7399 edits, 0 refused, 3000 read back as expected |
| `.env` vs python-dotenv 1.2.4, Node `util.parseEnv`, npm `dotenv` 18, `bash` | 2000 each | 0 differ for all four |
| `.properties` read vs `Properties.load` (ISO 8859-1, UTF-8) | 2000 each | 0 differ |
| `properties_write` read by Java (UTF-8, ASCII); `Properties.store` read by silt | 1800 each | 0 differ |

A fuzzer fed two million generated inputs to every reader and to `ini_set`
(754 136 edits, each written, parsed again and read back) without a trap or
a wrong read-back.

## License

MIT or Apache-2.0, at your option.
