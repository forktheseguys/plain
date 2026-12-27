<img src="logo.svg" alt="" width="120">

# plain

A design tool in plain HTML, CSS and JavaScript. No install, no build, no packages.

Draw boards, boxes and text, use auto layout, components and variables, and save the result as HTML.

[Use it live](https://forktheseguys.github.io/plain/). GitHub serves these same files: there is no build.

![plain with a checkout design open: layers on the left, two boards in the middle, properties on the right](screenshot.png)

## Start

Press "Use this template" on GitHub, or download the files. Then open `index.html`. Open and New board are in the menu at the top left.
The page keeps your work only while it is open, so save before you close it.

To run the tests, open `test.html`. The result is on the page and in its title.

## Files

| File | What it is |
| --- | --- |
| `index.html` | the page, and the design you see first |
| `style.css` | the look |
| `main.js` | the behaviour, in parts with a heading each |
| `test.html` | the tests |
| `logo.svg`, `screenshot.png` | the pictures on this page |

Change a file and reload. That is the whole workflow.

## Keys

| Key | What it does |
| --- | --- |
| V, H | Select, Hand |
| F, R, T | Frame, Rectangle, Text |
| Shift+A | Put the selection in auto layout |
| Shift+1, Shift+2 | Fit all boards, fit the selection |
| Shift+R, Shift+G | Rulers, layout guides |
| Command or Control with Z, D, C, V | Undo, duplicate, copy, paste |

## How it works

- The browser is the layout engine: each board is real HTML in a frame that runs no scripts.
- The saved file is the truth: every change is a small edit of its text, so the rest stays byte for byte as it was.
- A file with scripts or handlers in it is refused.

## License

[MIT](LICENSE). Free for everyone.
