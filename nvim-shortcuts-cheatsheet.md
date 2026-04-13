# Neovim Cheat Sheet

A beginner-friendly quick reference for your current workflow.

`Space` is your leader key.

## Modes

| Mode | What It's For | How To Enter | How To Leave |
| --- | --- | --- | --- |
| Normal | Moving around, editing, using commands | `Esc` usually returns here | Stay in it |
| Insert | Typing text | `i`, `a`, `o` | `Esc` |
| Visual | Selecting text | `v` | `Esc` |
| Visual Line | Selecting whole lines | `V` | `Esc` |
| Command | Running commands like save, quit, open | `:` | `Enter` or `Esc` |

## Core Shortcuts

### Discover

| Shortcut | What It Does |
| --- | --- |
| `Space` then pause | Show `which-key` |
| `Space f f` | Find files |
| `Space f g` | Search text in project |
| `Space f b` | Switch buffers |
| `Space e` | Toggle explorer if that mapping exists in your LazyVim setup |

### Buffers And Windows

| Shortcut | What It Does |
| --- | --- |
| `]b` | Next buffer |
| `[b` | Previous buffer |
| `Ctrl-h` | Move to left window |
| `Ctrl-l` | Move to right window |

### Undo And Search

| Shortcut | What It Does |
| --- | --- |
| `u` | Undo |
| `Ctrl-r` | Redo |
| `/` | Search in current file |
| `n` | Next search result |
| `N` | Previous search result |

### Movement

| Shortcut | What It Does |
| --- | --- |
| `gg` | Go to top of file |
| `G` | Go to bottom of file |
| `w` | Move forward by word |
| `b` | Move backward by word |
| `0` | Go to start of line |
| `$` | Go to end of line |
| `Ctrl-u` | Half-page up |
| `Ctrl-d` | Half-page down |
| `zz` | Center current line on screen |
| `%` | Jump between matching `()`, `[]`, `{}` |

### Editing

| Shortcut | What It Does |
| --- | --- |
| `i` | Insert before cursor |
| `a` | Insert after cursor |
| `o` | Open a new line below |
| `x` | Delete character |
| `dd` | Delete line |
| `yy` | Yank line |
| `p` | Paste |
| `dw` | Delete word |
| `cw` | Change word |

### Explorer

| Shortcut | What It Does |
| --- | --- |
| `:e .` | Open file explorer for current directory |

## Best Next Shortcuts To Practice

If you want the highest-value beginner set, start here:

1. `]b` / `[b`
2. `Space f f`
3. `Space f g`
4. `w` / `b`
5. `dw` / `cw`
6. `Ctrl-u` / `Ctrl-d`
7. `%`

## Tiny Mental Model

- A **buffer** is an open file in memory.
- A **window** is how a buffer is shown on screen.
- A **tab** is a layout of windows.

## One Good Habit

When you forget a shortcut, press `Space` and pause.
That will take you a lot further than trying to memorize everything at once.
