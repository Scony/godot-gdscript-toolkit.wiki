**GDScript Toolkit** provides a set of tools for daily work with `GDScript` in Godot `3.x` releases.

At the moment it provides:

- **formatter** - application that formats the code strictly to the [GDScript style guidelines](https://docs.godotengine.org/en/3.4/getting_started/scripting/gdscript/gdscript_styleguide.html).
- **linter** - application that looks for potential problems in the code.
- **parser** - application that checks if the code conforms to the GDScript syntax.
- **emacs mode** - module that allows one to format GDScript buffers inplace.
- **VSCode extension** - extension that allows one to format and re-order GDScript code within Visual Studio Code.

## Topics

- [Installation](1.%20Installation)
- [Parser - `gdparse`](2.%20Parser)
- [Linter - `gdlint`](3.%20Linter)
- [Formatter - `gdformat`](4.%20Formatter)
- [Development](5.%20Development)

## Quickstart

- Install the latest stable version:
```
pip3 install gdtoolkit
# or
pipx install gdtoolkit
```

- Format the file:
```
gdformat source/Game.gd
```

- Lint the file:
```
gdlint source/Game.gd
```

- Parse the file and pretty-print a parse tree:
```
gdparse -vp source/Game.gd
```
