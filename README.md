# DnD 4 template

[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://pre-commit.com/) [![made-with-latex](https://img.shields.io/badge/Made%20with-LaTeX-1f425f.svg)](https://www.latex-project.org/)


This LaTeX template is inspired from the PHB of the 4th edition of one of the most famous roleplaying games.

![preview](./preview.png)

## Usage

This template requires XeLaTex.

### As a class

Start your document with `\documentclass{dnd4e}`.

See `main.tex` file for an example.

### As a package

Import the style file with `\usepackage{dnd4e}`


**Package options:**


* `lists` if you want to use the list style of the `dnd4e` class, with coloured diamond bullets (defined in `lists.sty`).




Usage: `\usepackage[<option>]{dnd4e}`.

See `example_import.tex` file for an example.

**Note** The environements are made for a two-columns document. You may use it in a one-columns document, but they will then be of the width of the entire page.

### Within a standalone

Maybe you just want to export a pdf or png of a monster or a power, you can do it with the standalone class:

```tex
%\documentclass[preview]{standalone} % use this to produce a cropped pdf
\documentclass[convert={density=300,outext=.png}]{standalone}  % use this to produce a cropped png
\usepackage{dnd4e}

\begin{document}
...
```

see the example in the repo `standalone.tex`.

Note: for png you need the `-shell-escape` option and also you may encounter [this problem, but there is a solution](https://stackoverflow.com/questions/52998331/imagemagick-security-policy-pdf-blocking-conversion).

## Compatibility

The compatilibity of this as a package has been tested with XeLaTeX and LuaLaTeX with versions 0.8 and [2dc5f9d](https://github.com/rpgtex/DND-5e-LaTeX-Template/commit/2dc5f9db702f21b2e904dcb9c6f0dbd15b8108f3) of the [D&D 5e LaTeX Template](https://github.com/rpgtex/DND-5e-LaTeX-Template) class.

Note that most boxes here have a white and not transparent background.


## Contributions welcome

Feel free to contribute (via pull requests) to correct or improve this template !

## Resources and license 
I found the fonts there
* [Vecna](https://www.dafont.com/vecna.font)
* [Mentor Std](https://fontsgeek.com/fonts/Mentor-Std-Regular)
* [Mentor Sans Std](https://fontsgeek.com/fonts/Mentor-Sans-Std-Regular)
* [Lolth](https://github.com/5e-Cleric/fonts-)
* [icon font](https://www.enworld.org/threads/new-4e-attack-icon-smilies.224174/page-10#post-4268238)

The license of this repo only applies to the `dnd4e.cls` file. Some other license may apply for the additional resources provided here.
