`gdlint` is a static code analysis tool used to find potential problems in GDScript code.

For each provided file, this tool executes two phases in order:

1. It parses the file thus checking if the code conforms to GDScript syntax
2. It runs various predefined checks against the code

## Linting with gdlint

To run a linter, just execute the `gdparse` command with some files as arguments e.g.:

```
$ gdlint misc/MarkovianPCG.gd
```

The command's exit code is `0` if both - parsing succeeded and checks were successful. Any lines in `stdout` mean that there were some problems found like e.g.:

```
misc/MarkovianPCG.gd:96: Error: Function argument name "aOrigin" is not valid (function-argument-name)
misc/MarkovianPCG.gd:96: Error: Function argument name "aPos" is not valid (function-argument-name)
```

## Tweaking default check settings

To tweak the default check settings, you can dump the default config to a file:

```
$ gdlint -d
$ cat gdlintrc
class-load-variable-name: (([A-Z][a-z0-9]*)+|_?[a-z][a-z0-9]*(_[a-z0-9]+)*)
class-name: ([A-Z][a-z0-9]*)+
class-variable-name: _?[a-z][a-z0-9]*(_[a-z0-9]+)*
constant-name: '[A-Z][A-Z0-9]*(_[A-Z0-9]+)*'
disable: []
enum-element-name: '[A-Z][A-Z0-9]*(_[A-Z0-9]+)*'
enum-name: ([A-Z][a-z0-9]*)+
function-argument-name: _?[a-z][a-z0-9]*(_[a-z0-9]+)*
function-arguments-number: 10
function-preload-variable-name: ([A-Z][a-z0-9]*)+
function-name: (_on_([A-Z][a-z0-9]*)+(_[a-z0-9]+)*|_?[a-z][a-z0-9]*(_[a-z0-9]+)*)
function-variable-name: '[a-z][a-z0-9]*(_[a-z0-9]+)*'
load-constant-name: (([A-Z][a-z0-9]*)+|[A-Z][A-Z0-9]*(_[A-Z0-9]+)*)
loop-variable-name: _?[a-z][a-z0-9]*(_[a-z0-9]+)*
signal-name: '[a-z][a-z0-9]*(_[a-z0-9]+)*'
sub-class-name: _?([A-Z][a-z0-9]*)+
```

Once the dump is performed, you can modify the `gdlintrc` file and optionally rename it to `.gdlintrc`.
From now on, linter will use this config file to override the default config.

## Checks

The linter checks are divided into categories:

- *name checks* - the checks which are checking the naming conventions as per [GDScript style guide](https://docs.godotengine.org/pl/stable/tutorials/scripting/gdscript/gdscript_styleguide.html)
- *basic checks* - checks for very basic problems
- *class checks* - checks for problems related to classes
- *design checks* - checks for problems related to classes/functions design
- *format checks* - checks for file structure problems
- *misc checks* - other checks

### Name checks

- `function-name`
- `class-name`
- `sub-class-name`
- `signal-name`
- `class-variable-name`
- `class-load-variable-name`
- `function-variable-name`
- `function-preload-variable-name`
- `function-argument-name`
- `loop-variable-name`
- `enum-name`
- `enum-element-name`
- `constant-name`
- `load-constant-name`

### Basic checks

- `duplicated-load`
- `expression-not-assigned`
- `unnecessary-pass`
- `unused-argument`
- `comparison-with-itself`

### Class checks

- `private-method-call`
- `class-definitions-order`

### Design checks

- `max-public-methods`
- `function-arguments-number`

### Format checks

- `max-file-lines`
- `trailing-whitespace`
- `max-line-length`
- `tab-characters`
- `mixed-tabs-and-spaces`

### Misc checks

- `excluded_directories`
- `no-elif-return`
- `no-else-return`
