<h1 align="center">charcount.nvim</h1>

<p align="center">
  Live character and word counts for the current line and the whole file, in your Neovim statusline.
</p>

<p align="center">
  <a href="https://neovim.io/"><img alt="Neovim" src="https://img.shields.io/badge/Neovim-57A143?style=flat-square&amp;logo=neovim&amp;logoColor=white"></a>
  <a href="https://www.lua.org/"><img alt="Lua" src="https://img.shields.io/badge/Lua-2C2D72?style=flat-square&amp;logo=lua&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#installation">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#known-limitations">Limitations</a>
</p>

---

## What it does

A small Neovim plugin that replaces the statusline with a running count of characters and words, for the line under the cursor and for the whole buffer:

```
Line: 42 chars, 8 words | File: 1873 chars, 312 words
```

It was built for writing prose in Neovim (essays, notes, assignments with a word limit), where a word count normally means leaving the editor or running `g<C-g>` by hand.

## Installation

Requires Neovim 0.7+ (uses `vim.api.nvim_create_autocmd`).

**[lazy.nvim](https://github.com/folke/lazy.nvim)**

```lua
{ "mig-ael/charcount.nvim" }
```

**[packer.nvim](https://github.com/wbthomason/packer.nvim)**

```lua
use "mig-ael/charcount.nvim"
```

**Manual**

```bash
git clone https://github.com/mig-ael/charcount.nvim \
  ~/.local/share/nvim/site/pack/plugins/start/charcount.nvim
```

No `setup()` call is needed. The plugin activates as soon as Neovim loads it.

## How it works

```
charcount.nvim/
├── plugin/charcount.lua      # runs on load: sets the statusline, registers autocmds
└── lua/charcount/init.lua    # get_counts(): counts the line and the buffer
```

- **Statusline expression.** `plugin/charcount.lua` sets `vim.o.statusline` to `%!v:lua.require'charcount'.get_counts()`. The `%!` prefix tells Neovim to evaluate the expression every time the statusline is drawn and display whatever string it returns.
- **Counting.** `get_counts()` reads the current line with `nvim_get_current_line()` and the whole buffer with `nvim_buf_get_lines()`, joins the buffer with newlines, then counts:
  - **characters** as the length of the string;
  - **words** as runs of non-whitespace, using the Lua pattern `%S+` with `gsub`, which returns the number of matches.
- **Refreshing.** An autocmd on `CursorMoved` and `TextChanged` calls `redrawstatus` while in Normal mode, so the count follows the cursor and updates after edits such as `dd` or `p`.

## Development history

| Commit | Change |
|---|---|
| init commit | Plugin skeleton |
| update command / fix run plugin | Fixed loading so the plugin runs from `plugin/` on startup |
| added charcount and wordcount display | Line and file counts in the statusline |

## Known limitations

- **Bytes, not characters.** Lua's `#` operator counts bytes, so accented letters, emoji and other multi-byte UTF-8 characters count as more than one. `vim.fn.strchars()` would count characters instead.
- **Replaces your statusline.** The plugin overwrites `statusline` globally on load, so the filename, mode and position indicators disappear. It does not integrate with lualine or other statusline plugins yet.
- **Recounts the whole buffer on every redraw.** Fine for essays and notes; slow on very large files. Caching the file count and recomputing only on `TextChanged` would fix it.
- **File character count includes line breaks**, since lines are joined with `\n` before measuring.
- **No configuration.** The format string and the refresh events are fixed.

## Roadmap

- Count UTF-8 characters correctly
- Expose `get_counts()` as a lualine component instead of taking over the statusline
- Optional selection count in Visual mode
- `setup({ format = ... })` for a custom display string
