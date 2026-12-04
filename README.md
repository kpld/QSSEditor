# QSSEditor

A Qt stylesheet (QSS) editor with real-time preview and stylesheet variables, written in C++/Qt.

Edit a stylesheet on the left and watch a gallery of widgets restyle themselves as you type. Define a color or size once as a variable and reuse it throughout the file — the editor tracks which variables are used, defined, or still missing.

## Screenshots

Dark stylesheet being edited, with the preview panel restyled by it:

![QSSEditor with a dark stylesheet](screenshot-dark.png)

The same editor with a light stylesheet:

![QSSEditor with a light stylesheet](screenshot-light.png)

## Features

- **Real-time preview** — a preview panel of standard Qt widgets (buttons, sliders, tabs, tables, and more) applies the stylesheet on every edit.
- **Stylesheet variables** — declare values at the top of the file and reference them anywhere:

  ```css
  $text = #222;
  $background = #FDFDFD;
  $selected = #8BF;

  QWidget {
      color: $text;
      background-color: $background;
  }
  ```

  Undefined variables are detected and reported, so a typo in a variable name does not silently produce a broken theme.
- **A real code editor** — built on QScintilla (bundled in this repository) with a custom QSS lexer for syntax highlighting, plus search and replace.
- **Color tools** — a color panel and palette dialog for picking colors instead of typing hex values by hand.
- **Skins included** — the editor itself ships with light and dark skins (`skin/`), and `default.qsst` is a complete working template that demonstrates variables.
- **Chinese UI** — a `zh_CN` translation is compiled into the application.

## About this port

This is a C++/Qt rewrite of **QssStylesheetEditor**, an editor originally written in Python (PyQt). The port reimplements the application — about 5,800 lines of C++ across the main window, editor, preview, and dialogs — using Qt Widgets, a `.ui`-based main window, and a hand-written QScintilla lexer for QSS. It is not a wrapper around the Python code; no Python is involved at runtime.

The project builds with both Qt 5.15 and Qt 6.5 (MSVC 2019, x64), and the build artifacts of both are kept under `build/` as a reference.

## Building

The top-level `QssEditor.pro` is a qmake subdirs project: it builds the bundled QScintilla first, then the editor, and places the binaries in `bin/`.

```sh
qmake QssEditor.pro
make        # or nmake / jom on Windows with MSVC
```

Or open `QssEditor.pro` in Qt Creator and build from there. C++17 and Qt Widgets (plus Core5Compat on Qt 6) are the only requirements beyond the bundled QScintilla.

## License

GPL-3.0, inherited from the original project. See `LICENSE`.

## Credit

Original Python/PyQt version: the QssStylesheetEditor project. This repository is the C++/Qt port.
