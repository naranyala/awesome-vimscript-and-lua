# Awesome Vimscript & Lua for Vim/Neovim

> A curated list of Vimscript (VimL) and Lua resources, tools, and utilities for Vim and Neovim plugin development and configuration.

Vimscript is the built-in scripting language of Vim. Lua is an embedded scripting language in Neovim, introduced in version 0.5 with the `vim.api` interface. This list focuses on the languages themselves — learning resources, development tools, libraries, and plugins written in these languages.

---

## Contents

- [Vimscript Language Resources](#vimscript-language-resources)
- [Vim9 Script](#vim9-script)
- [Lua Language Resources](#lua-language-resources)
- [Lua for Neovim](#lua-for-neovim)
- [Official Documentation](#official-documentation)
- [Plugin Managers](#plugin-managers)
- [Neovim Distributions & Starter Configs](#neovim-distributions--starter-configs)
- [Plugin Development Tools](#plugin-development-tools)
- [Testing Frameworks](#testing-frameworks)
- [Static Analysis & Formatting](#static-analysis--formatting)
- [Style Guides](#style-guides)
- [Lua Libraries & Utility Modules](#lua-libraries--utility-modules)
- [Vimscript Libraries & Utility Modules](#vimscript-libraries--utility-modules)
- [Plugins Written in Lua](#plugins-written-in-lua)
  - [Editor UI](#editor-ui)
  - [File Navigation](#file-navigation)
  - [Code Editing](#code-editing)
  - [LSP & Diagnostics](#lsp--diagnostics)
  - [Git Integration](#git-integration)
  - [General Utilities](#general-utilities)
- [Plugins Written in Vimscript](#plugins-written-in-vimscript)
  - [File Navigation](#file-navigation-1)
  - [Code Editing](#code-editing-1)
  - [General Utilities](#general-utilities-1)
- [Cross-Compatible Plugins (Vim & Neovim)](#cross-compatible-plugins-vim--neovim)
  - [Editor UI](#editor-ui-1)
  - [Code Editing](#code-editing-2)
  - [General Utilities](#general-utilities-2)
- [Treesitter & Syntax Highlighting](#treesitter--syntax-highlighting)
- [Note-Taking & Markup](#note-taking--markup)
- [Community & Discovery](#community--discovery)
- [Related Awesome Lists](#related-awesome-lists)

---

## Vimscript Language Resources

Official references and tutorials for learning Vimscript (VimL):

- [Learn Vimscript the Hard Way](https://learnvimscriptthehardway.stevelosh.com/) — Book by Steve Losh covering Vimscript as a programming language.
- [Learn Vimscript in Y Minutes](https://learnxinyminutes.com/vimscript/) — Single-page syntactic overview.
- [Vim User Manual: Write a Vim Script](https://vimdoc.sourceforge.net/htmldoc/usr_41.html) (`:help usr_41`) — Official tutorial: variables, expressions, control flow, functions, autocommands.
- [Vim eval.txt](https://vimdoc.sourceforge.net/htmldoc/eval.html) (`:help eval`) — Canonical reference for Vimscript expression evaluation. Describes types (Numbers, Strings, Lists, Dictionaries, Funcrefs, Blobs), operators, and built-in functions.
- [Wikibooks: VimL Script Language](https://en.wikibooks.org/wiki/Learning_the_vi_Editor/Vim/VimL_Script_language) — Free chapter covering VimL variables, conditionals, loops, functions, strings.
- [Vimscript Reference: Developer's Guide](https://www.referencecollection.com/references/vimscript_reference.vim.html) — Covers mappings, functions, and custom commands.

## Vim9 Script

Vim 9's revised scripting language with type declarations and compiled execution:

- [Vim9 Script Documentation](https://vimdoc.sourceforge.net/htmldoc/vim9.html) (`:help vim9`) — Official Vim reference for Vim9 syntax and semantics, including typed variables, compile-time checks, and class/object syntax.
- [Learn Vim9 Script in Y Minutes](https://learnxinyminutes.com/vim9script/) — Single-page overview of Vim9 syntax with comparisons to Vim legacy script.
- [Vim9 Script Style Guide](https://github.com/DanBradbury/vim9script-style-guide) — Community style guide for Vim9 script covering naming conventions, formatting, and plugin organization.

## Lua Language Resources

Resources for learning Lua as used in Neovim (Neovim uses LuaJIT, based on Lua 5.1):

- [Programming in Lua](https://www.lua.org/pil/contents.html) — Official Lua book by language creator Roberto Ierusalimschy. First edition free online. Covers types, control structures, functions, tables, metatables, coroutines.
  - [Chapter 13: Metatables and Metamethods](https://www.lua.org/pil/13.html) — `__index`, `__newindex`, `__tostring`, `__call`, operator overloading, weak tables.
  - [Chapter 16: Object-Oriented Programming](https://www.lua.org/pil/16.html) — OOP patterns using metatables, used in most Neovim plugin architectures.
- [Lua 5.1 Reference Manual](https://www.lua.org/manual/5.1/) — Language specification for Lua 5.1. Available inside Neovim via `:h luaref`.
- [LuaJIT](https://luajit.org/) — Just-In-Time compiler for Lua used by Neovim.
- [Lua Users Wiki](http://lua-users.org/wiki/) — Community-maintained tutorials, libraries, and examples.
- [Learn Lua in Y Minutes](https://learnxinyminutes.com/docs/lua/) — Lua syntax reference.

## Lua for Neovim

Applying Lua specifically within Neovim:

- [Neovim Lua Guide](https://github.com/nanotee/nvim-lua-guide) (archived) — Community-maintained guide covering Lua basics, Neovim-specific patterns, the `vim` module, and plugin structure. Content now incorporated into `:help lua-guide`.
- [Plugin Structure, Setup Pattern & Custom Commands](https://www.youtube.com/watch?v=ZCpU-DmqvAU) — Video covering the `setup()` function pattern, module organization, and custom command registration in Neovim.
- [Neovim Source: runtime/lua/vim/\_editor.lua](https://github.com/neovim/neovim/blob/master/runtime/lua/vim/_editor.lua) — Source of Neovim's Lua stdlib (`vim` module). Reference for understanding the API.
- [nvim-lua-guide-zh](https://github.com/glepnir/nvim-lua-guide-zh) — Chinese translation of the nvim-lua-guide with additional API function explanations.
- [Writing Neovim Plugins: Beginner Guide](https://alpha2phi.medium.com/writing-neovim-plugins-a-beginner-guide-part-2-c1afa4a7f1b4) — Walkthrough covering signature help, completion setup, and Neovim Lua API usage.
- [Developing Neovim Plugins in Lua (YouTube)](https://www.youtube.com/watch?v=yN04HCeOjmo) — Video tutorial covering full plugin development including Treesitter integration.

## Official Documentation

- [Neovim Lua Guide](https://neovim.io/doc/user/lua-guide.html) (`:help lua-guide`) — Official guide for using Lua in Neovim: configuration, keymaps, autocommands, API usage.
- [Neovim Lua Plugin Development](https://neovim.io/doc/user/lua-plugin.html) (`:help lua-plugin`) — Official guide for developing Lua plugins: structure, metadata, lazy loading, distribution.
- [Neovim Lua API](https://neovim.io/doc/user/lua.html) (`:help lua`) — Documentation for Neovim's Lua integration.
- [Neovim API Reference](https://neovim.io/doc/user/api.html) (`:help vim.api`) — Neovim API reference accessible from Lua.
- [Neovim Vimscript Compatibility](https://neovim.io/doc/user/vim_diff.html) (`:help vim_diff`) — Differences between Vim and Neovim.
- [Vim Help System](https://vimhelp.org/) — Official Vim documentation hosted online.
- [Vimscript Reference (`:help eval`)](https://vimhelp.org/eval.txt.html) — Vim's expression and scripting evaluation reference.
- [Vim Write Plugin (`:help write-plugin`)](https://vimhelp.org/usr_41.html#write-plugin) — Official Vim guide to writing plugins.
- [Vim User Manual (`:help user-manual`)](https://vimhelp.org/usr_toc.txt.html) — Vim user guide organized by topic.
- [Neovim Documentation](https://neovim.io/doc/) — Complete Neovim documentation.

---

## Plugin Managers

Tools for installing, updating, and managing Vim/Neovim plugins:

### Cross-Compatibility (Vim & Neovim)

- [vim-plug](https://github.com/junegunn/vim-plug) — Plugin manager with parallel installation, on-demand loading, and rollback support. Configured in Vimscript.
- [Vundle](https://github.com/VundleVim/Vundle.vim) — Vim plugin manager. Uses `Plugin` declarations in `.vimrc`.
- [Pathogen](https://github.com/tpope/vim-pathogen) — Prepends directories to `'runtimepath'`. Requires manual cloning of plugin repositories.
- [dein.vim](https://github.com/Shougo/dein.vim) — Plugin manager with lazy loading support, TOML-based configuration. Successor to NeoBundle.
- [Vim 8+ Native Packages](https://vimhelp.org/repeat.txt.html#packages) — Vim 8.0+ built-in package management via `pack/` directory.

### Neovim-Only (Lua Configuration)

- [lazy.nvim](https://github.com/folke/lazy.nvim) — Plugin manager with dependency resolution, lazy loading, and a UI for managing plugins. Configured in Lua.
- [packer.nvim](https://github.com/wbthomason/packer.nvim) — Plugin manager using Neovim's native package system with Lua DSL configuration. Supports compilation of plugin specs.
- [mini.deps](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-deps.md) — Plugin management module from the mini.nvim collection.

---

## Neovim Distributions & Starter Configs

Pre-configured Neovim setups demonstrating Lua configuration patterns:

- [LazyVim](https://github.com/LazyVim/LazyVim) — Neovim configuration built on lazy.nvim. Provides a plugin extension system.
- [Kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) — Single-file Neovim configuration (~500 lines) with commented examples of plugin manager, LSP, Treesitter, completion, and telescope.
- [NvChad](https://github.com/NvChad/NvChad) — Neovim configuration with custom UI, plugin management via lazy.nvim, and theme support.
- [LunarVim](https://github.com/LunarVim/LunarVim) — Neovim distribution with its own CLI tool (`lvim`), built-in plugin management, and IDE-like defaults.
- [AstroNvim](https://github.com/AstroNvim/AstroNvim) — Neovim configuration focused on providing a complete IDE experience with LSP, DAP, and Treesitter pre-configured.
- [Mini.Starter](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-starter.md) — Configurable start screen, can serve as a minimal starting point.

---

## Plugin Development Tools

Tools for writing, debugging, and maintaining Vim/Neovim plugins:

### Lua Plugin Development

- [neodev.nvim](https://github.com/folke/neodev.nvim) — Type checking, signature help, and autocompletion for the Neovim Lua API during plugin development.
- [lazydev.nvim](https://github.com/folke/lazydev.nvim) — Follow-up to neodev.nvim. Lua type checking and autocompletion for Neovim development.
- [nvim-luaref](https://github.com/tami5/nvim-luaref) — Displays built-in Lua function reference documentation within Neovim.
- [nlua.nvim](https://github.com/tjdevries/nlua.nvim) — Lua development tools for Neovim with debugging capabilities and REPL integration.
- [nvim-plugin-dev-handbook](https://github.com/nvim-neotest/nvim-plugin-dev-handbook) — Guide for Neovim plugin development best practices.

### Vimscript Plugin Development

- [scriptease.vim](https://github.com/tpope/vim-scriptease) — Commands for Vimscript development: `:Scriptnames`, `:Messages`, `:Verbose`, `:Time`. Includes profiling.
- [vim-test](https://github.com/vim-test/vim-test) — Run tests for Vimscript/Neovim plugins from the editor.
- [vader.vim](https://github.com/junegunn/vader.vim) — BDD-style testing framework for Vimscript plugins.
- [vim-themis](https://github.com/thinca/vim-themis) — Vim script testing framework with various assertion styles.

---

## Testing Frameworks

Frameworks for writing and running tests for Vim/Neovim plugins:

- [plenary.test_harness](https://github.com/nvim-lua/plenary.nvim) — Neovim Lua test runner. Provides `describe()` / `it()` blocks, async test support, and temporary directory management.
- [busted](https://github.com/Olivine-Labs/busted) — General-purpose Lua testing framework. Compatible with Neovim plugin testing.
- [luassert](https://github.com/Olivine-Labs/luassert) — Assertion library for Lua. Commonly paired with busted.
- [vader.vim](https://github.com/junegunn/vader.vim) — BDD-style testing framework for Vimscript plugins.
- [vim-themis](https://github.com/thinca/vim-themis) — Vim script testing framework with various assertion styles.
- [vim-vspec](https://github.com/kana/vim-vspec) — Vimscript testing framework.

---

## Static Analysis & Formatting

Tools for analyzing and formatting Vimscript and Lua code:

### Lua

- [stylua](https://github.com/JohnnyMorganz/StyLua) — Lua code formatter. Written in Rust. Configurable indent width, column width, and quote style.
- [luacheck](https://github.com/mpeterv/luacheck) — Static analyzer for Lua code. Detects unused variables, globals, unreachable code, and style issues.
- [selene](https://github.com/Kampfkarren/selene) — Lua linter written in Rust. Provides type checking and configurable lint rules.
- [lua-language-server](https://github.com/LuaLS/lua-language-server) — Language Server Protocol implementation for Lua. Provides diagnostics, autocompletion, and go-to-definition.

### Vimscript

- [vimlint](https://github.com/syngan/vim-vimlint) — Lint checker for Vim script. Detects unused variables, undefined functions, and style issues.
- [vimlparser](https://github.com/ynkdir/vim-vimlparser) — Vim script parser library. Used by vimlint and other Vimscript analysis tools.

---

## Style Guides

- [Google Vimscript Style Guide](https://google.github.io/styleguide/vimscriptguide.xml) — Indentation, line length, naming conventions, function structure, plugin layout.
- [Google Vimscript Style Guide (Full)](https://github.com/google/styleguide/blob/gh-pages/vimscriptfull.xml) — Extended version with additional examples.
- [Vim9 Script Style Guide](https://github.com/DanBradbury/vim9script-style-guide) — Naming conventions, formatting, and plugin organization for Vim9 script.

---

## Lua Libraries & Utility Modules

Lua modules providing reusable functionality for Neovim plugin development:

- [plenary.nvim](https://github.com/nvim-lua/plenary.nvim) — Utility library providing: async job control (`plenary.job`), path/file manipulation (`plenary.path`), testing framework (`plenary.test_harness`), module reloading (`plenary.reload`), JSON/XML parsing, and data structures.
- [nvim-nio](https://github.com/nvim-neotest/nvim-nio) — Async I/O library for Neovim. Provides an `async`/`await` API for non-blocking operations.
- [dressing.nvim](https://github.com/stevearc/dressing.nvim) — Overrides `vim.ui.select` and `vim.ui.input` with alternative UI implementations.
- [persistence.nvim](https://github.com/folke/persistence.nvim) — Session management with auto-save and restore.
- [snacks.nvim](https://github.com/folke/snacks.nvim) — Collection of QoL features: dashboard, picker, notifier, terminal, indentation, scope, words.
- [mini.nvim](https://github.com/echasnovski/mini.nvim) — Library of 40+ independent Lua modules covering pairs, surround, completion, align, comment, and more.
- [neoconf.nvim](https://github.com/folke/neoconf.nvim) — Manage global and project-local Neovim settings with JSON/JSONC files.
- [nabla.nvim](https://github.com/jbyuki/nabla.nvim) — Take notes with LaTeX and code support directly in Neovim.
- [sqlite.lua](https://github.com/krystalwang070/sqlite.lua) — SQLite binding for Neovim. Provides a Lua interface for SQLite databases.

## Vimscript Libraries & Utility Modules

Vimscript libraries providing reusable functionality:

- [vital.vim](https://github.com/vim-jp/vital.vim) — Module library for Vim plugins. Provides modules for data structures (`Data.List`, `Data.Set`, `Data.OrderedSet`), strings (`String`, `String.Builders`), process management (`Process`), mapping utilities, option parsing, and prelude functions.
- [ingo-library](https://github.com/vim-scripts/ingo-library) — Autoload library of common Vimscript functions used across multiple plugins. Includes functions for text manipulation, pattern matching, window/buffer management, and plugin interaction.
- [vimproc.vim](https://github.com/Shougo/vimproc.vim) — External command execution library for Vim. Provides functions for running commands in the background.
- [plib.vim](https://github.com/tjdevries/plib.vim) — Python standard library-style functions applied to Vim objects (lists, strings, tables).

---

## Plugins Written in Lua

Plugins implemented primarily in Lua, demonstrating Lua plugin development patterns:

### Editor UI

- [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) — Status line plugin. Configurable sections (mode, filename, git branch, diagnostics). Supports themes and custom components.
- [noice.nvim](https://github.com/folke/noice.nvim) — Replaces Vim's default UI for messages, command line, and popup menu. Provides configurable message history and cmdline UI.
- [nvim-notify](https://github.com/rcarriga/nvim-notify) — Notification manager. Supports grouping, icons, timeout, and animation stages. Overrides `vim.notify`.
- [nvim-tree.lua](https://github.com/nvim-tree/nvim-tree.lua) — File explorer. Displays directory tree with file icons and git status indicators.
- [oil.nvim](https://github.com/stevearc/oil.nvim) — File explorer that renders the file system as an editable buffer. File operations are performed by editing buffer text.
- [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim) — File tree explorer. Supports file system, buffers, and git sources.
- [alpha-nvim](https://github.com/goolord/alpha-nvim) — Dashboard/start screen. Configurable with buttons, headers, file lists, and session management.
- [dashboard-nvim](https://github.com/nvimdev/dashboard-nvim) — Dashboard plugin. Supports themes, recent files, and custom sections.
- [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim) — Displays indentation guides and scope lines. Supports Treesitter-aware scope detection.
- [which-key.nvim](https://github.com/folke/which-key.nvim) — Displays available keybindings in a popup panel as the user types a prefix.
- [hydra.nvim](https://github.com/anuvyklack/hydra.nvim) — Creates keybinding modes with multiple heads.
- [nvim-ufo](https://github.com/kevinhwang91/nvim-ufo) — Code folding. Uses LSP and Treesitter for fold detection.
- [nvim-scrollbar](https://github.com/petertriho/nvim-scrollbar) — Scrollbar. Displays diagnostic, search, and git signs.
- [no-neck-pain.nvim](https://github.com/shortcuts/no-neck-pain.nvim) — Centers the main buffer and dims surrounding windows.

### File Navigation

- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) — Fuzzy finder. Built on a picker/sorter/previewer architecture. Provides built-in finders for files, buffers, grep, LSP symbols, help tags, and more.
  - [telescope-fzf-native.nvim](https://github.com/nvim-telescope/telescope-fzf-native.nvim) — Native C-based FZF sorter.
  - [telescope-live-grep-args.nvim](https://github.com/nvim-telescope/telescope-live-grep-args.nvim) — Extends grep with argument parsing.
  - [telescope-zf-native.nvim](https://github.com/nvim-telescope/telescope-zf-native.nvim) — Native zf sorter.
  - [telescope-project.nvim](https://github.com/nvim-telescope/telescope-project.nvim) — Project directory switcher.
  - [telescope-ui-select.nvim](https://github.com/nvim-telescope/telescope-ui-select.nvim) — Replaces `vim.ui.select` with a telescope picker.
  - [telescope-frecency.nvim](https://github.com/nvim-telescope/telescope-frecency.nvim) — Sorts results by frequency and recency.
- [fzf-lua](https://github.com/ibhagwan/fzf-lua) — Fuzzy finder built as a Lua wrapper around the `fzf` command-line tool.
- [mini.pick](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pick.md) — Fuzzy picker from the mini.nvim collection. Uses a `pick()` function with a source and action model.
- [nvim-spectre](https://github.com/nvim-pack/nvim-spectre) — Panel-based search and replace. Uses ripgrep as the search backend.

### Code Editing

- [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) — Autocompletion engine. Supports multiple sources via separate source plugins.
  - [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp) — LSP completion source.
  - [cmp-buffer](https://github.com/hrsh7th/cmp-buffer) — Buffer word completion source.
  - [cmp-path](https://github.com/hrsh7th/cmp-path) — File system path completion source.
  - [cmp_luasnip](https://github.com/saadparwaiz1/cmp_luasnip) — LuaSnip snippet source.
  - [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline) — Command line completion source.
  - [cmp-emoji](https://github.com/chrisgrieser/cmp-emoji) — Emoji completion source.
  - [cmp-nvim-lua](https://github.com/hrsh7th/cmp-nvim-lua) — Neovim Lua API completion source.
  - [cmp-under-comparator](https://github.com/lukas-reineke/cmp-under-comparator) — Sorts items starting with underscores below other items.
- [LuaSnip](https://github.com/L3MON4D3/LuaSnip) — Snippet engine. Supports VS Code snippet format, nested snippets, conditionals, and dynamic snippets.
- [coq_nvim](https://github.com/ms-jpq/coq_nvim) — Autocompletion engine using SQLite for candidate storage.
- [nvim-surround](https://github.com/kylechui/nvim-surround) — Add, delete, and change surround characters (parentheses, quotes, HTML tags).
- [Comment.nvim](https://github.com/numToStr/Comment.nvim) — Line and block commenting. Uses Treesitter for language-aware comment strings.
- [nvim-autopairs](https://github.com/windwp/nvim-autopairs) — Auto-pairs for brackets, quotes, and tags. Configurable rules and conditional pairing.
- [leap.nvim](https://github.com/ggandor/leap.nvim) — Cursor motion. Assigns labels to visible targets for jumping across lines and windows.
- [flash.nvim](https://github.com/folke/flash.nvim) — Navigation. Provides labeled jumping, Treesitter-aware motions, and search integration.
- [Hop.nvim](https://github.com/smoka7/hop.nvim) — Cursor motion. Displays hints at visible positions for jumping.
- [flit.nvim](https://github.com/ggandor/flit.nvim) — Extends native `f`/`F`/`t`/`T` motions with leap.nvim-based multi-line jumping.
- [multicursors.nvim](https://github.com/smoka7/multicursors.nvim) — Multiple cursors. Integrates with hop.nvim for cursor placement.
- [yanky.nvim](https://github.com/gbprod/yanky.nvim) — Yank and put. Maintains a yank ring, supports clipboard, and provides a picker to browse yank history.
- [todo-comments.nvim](https://github.com/folke/todo-comments.nvim) — Highlights and searches for `TODO`, `FIXME`, `HACK`, `NOTE`, and other comment markers. Provides Telescope integration.
- [smartcolumn.nvim](https://github.com/m4xshen/smartcolumn.nvim) — Displays a colorcolumn at a configurable column width.

### LSP & Diagnostics

- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) — Default configurations for language servers used with Neovim's built-in LSP client.
- [mason.nvim](https://github.com/williamboman/mason.nvim) — Package manager for LSP servers, DAP servers, linters, and formatters.
- [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim) — Integration between mason.nvim and nvim-lspconfig.
- [mason-tool-installer.nvim](https://github.com/WhoIsSethDaniel/mason-tool-installer.nvim) — Automatically installs mason.nvim packages on Neovim startup.
- [lsp-zero.nvim](https://github.com/VonHeikemen/lsp-zero.nvim) — Pre-configured LSP setup bundling nvim-lspconfig, nvim-cmp, and related plugins.
- [conform.nvim](https://github.com/stevearc/conform.nvim) — Code formatter. Integrates with LSP formatters and CLI formatters.
- [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim) — Injects diagnostics, code actions, and formatting from CLI tools into Neovim's LSP system.
- [none-ls.nvim](https://github.com/nvimtools/none-ls.nvim) — Fork of null-ls.nvim. Maintains compatibility with the null-ls API.
- [lspsaga.nvim](https://github.com/nvimdev/lspsaga.nvim) — LSP UI: hover, code actions, rename, diagnostics, and call hierarchy in floating windows.
- [lsp-lines](https://git.sr.ht/~whynothugo/lsp_lines) — Displays LSP diagnostics using `virt_text` on the line below the error.
- [trouble.nvim](https://github.com/folke/trouble.nvim) — Displays diagnostics, references, LSP symbols, quickfix, and location lists in a formatted list.
- [fidget.nvim](https://github.com/j-hui/fidget.nvim) — Displays LSP server progress indicators in the status line.
- [lsp_signature.nvim](https://github.com/ray-x/lsp_signature.nvim) — Displays function signature hints while typing.
- [refactoring.nvim](https://github.com/ThePrimeagen/refactoring.nvim) — Refactoring operations: extract to function/variable, inline variable, toggle anonymous function.
- [nvim-dap](https://github.com/mfussenegger/nvim-dap) — Debug Adapter Protocol client. Provides breakpoints, step execution, variable inspection, and watch expressions.
- [nvim-dap-ui](https://github.com/rcarriga/nvim-dap-ui) — UI for nvim-dap. Displays variables, breakpoints, watches, and a REPL.
- [nvim-dap-virtual-text](https://github.com/theHamsta/nvim-dap-virtual-text) — Displays variable values as virtual text inline during debug sessions.
- [one-small-step-for-vimkind](https://github.com/jbyuki/one-small-step-for-vimkind) — DAP adapter for Lua code running inside Neovim.

### Git Integration

- [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) — Git integration. Displays diff signs, provides stage/unstage hunks, blame preview, and hunk navigation.
- [neogit](https://github.com/NeogitOrg/neogit) — Git interface. Provides interactive staging, committing, branching, rebasing, and log viewing.
- [diffview.nvim](https://github.com/sindrets/diffview.nvim) — Tab-based diff viewer. Supports file history, merge conflict resolution, and range diffs.
- [octo.nvim](https://github.com/pwntester/octo.nvim) — GitHub integration. Browse, review, and manage issues and pull requests.
- [lazygit.nvim](https://github.com/kdheepak/lazygit.nvim) — Opens lazygit (terminal Git UI) inside Neovim.
- [git.nvim](https://github.com/dinhhuy258/git.nvim) — Git plugin providing blame, browse, commit, and diff functionality.

### General Utilities

- [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim) — Manages persistent terminal buffers. Supports floating windows, split terminals, and lazy loading.
- [overseer.nvim](https://github.com/stevearc/overseer.nvim) — Task runner and job management. Provides a task template system and UI for running build commands.
- [project.nvim](https://github.com/ahmedkhalf/project.nvim) — Project management. Auto-detects project directories, provides Telescope integration.
- [harpoon](https://github.com/ThePrimeagen/harpoon) — File bookmarking. Marks files for access with numbered shortcuts.
- [harpoon2](https://github.com/ThePrimeagen/harpoon/tree/harpoon2) — Updated version of harpoon with revised API and UI.
- [grapple.nvim](https://github.com/cbochs/grapple.nvim) — File tagging and navigation. Supports scopes, git integration, and persistent tags.
- [marks.nvim](https://github.com/chentoast/marks.nvim) — Mark management. Displays marks in the sign column, provides navigation and deletion commands.
- [clipboard-image.nvim](https://github.com/ekickx/clipboard-image.nvim) — Pastes images from clipboard into buffers. Supports Markdown, Org, and AsciiDoc.
- [registers.nvim](https://github.com/tversteeg/registers.nvim) — Displays register contents in a popup window.
- [aerial.nvim](https://github.com/stevearc/aerial.nvim) — Displays a symbol outline (functions, classes, variables) in a sidebar. Uses LSP or Treesitter.
- [nvim-bqf](https://github.com/kevinhwang91/nvim-bqf) — Modifies Vim's built-in quickfix window with preview, filtering, and fzf integration.
- [symbols-outline.nvim](https://github.com/simrat39/symbols-outline.nvim) — Tree view of document symbols using LSP.

---

## Plugins Written in Vimscript

Plugins implemented primarily in Vimscript, demonstrating Vimscript plugin development patterns:

### File Navigation

- [NERDTree](https://github.com/preservim/nerdtree) — File system tree browser. Supports file operations (open, delete, rename, copy).
- [vim-dirvish](https://github.com/justinmk/vim-dirvish) — File browser that replaces Vim's built-in netrw. Displays directory listing in a normal buffer.
- [vim-vinegar](https://github.com/tpope/vim-vinegar) — Extends Vim's netrw file browser with additional navigation and file operation features.
- [fern.vim](https://github.com/lambdalisue/fern.vim) — File explorer. Supports multiple sources and custom actions.
- [vim-startify](https://github.com/mhinz/vim-startify) — Start screen. Displays recent files, sessions, and bookmarks.

### Code Editing

- [vim-surround](https://github.com/tpope/vim-surround) — Add, delete, and change surround characters.
- [vim-commentary](https://github.com/tpope/vim-commentary) — Comment/uncomment lines with `gcc` and `gc` motions.
- [vim-sneak](https://github.com/justinmk/vim-sneak) — `f`/`F`/`t`/`T` motions that work across lines.
- [vim-easymotion](https://github.com/easymotion/vim-easymotion) — Cursor motion using labeled targets.
- [vim-multiple-cursors](https://github.com/terryma/vim-multiple-cursors) — Multiple cursor selection.
- [undotree](https://github.com/mbbill/undotree) — Visualizes Vim's undo history as a tree. Allows diff between undo states.
- [gundo.vim](https://github.com/sjl/gundo.vim) — Graphical undo tree browser.

### General Utilities

- [vim-fugitive](https://github.com/tpope/vim-fugitive) — Git wrapper. Provides commands for `:Git`, `:Gread`, `:Gwrite`, `:Gdiff`, `:Gblame`, and more.
- [vim-rhubarb](https://github.com/tpope/vim-rhubarb) — Fugitive extension for GitHub. Enables `:GBrowse` to open files on GitHub.
- [vim-gitgutter](https://github.com/airblade/vim-gitgutter) — Shows Git diff signs in the sign column.
- [vim-signify](https://github.com/mhinz/vim-signify) — Shows diff signs from Git, SVN, or Mercurial in the sign column.
- [vim-sleuth](https://github.com/tpope/vim-sleuth) — Auto-detects `shiftwidth` and `tabstop` from file content.
- [vim-speeddating](https://github.com/tpope/vim-speeddating) — Extends `Ctrl-A`/`Ctrl-X` to increment/decrement dates, times, fractions, and more.
- [vim-abolish](https://github.com/tpope/vim-abolish) — Substitution and abbreviation. Handles case variations (snake_case, camelCase, TitleCase).
- [vim-unimpaired](https://github.com/tpope/vim-unimpaired) — Complementary key mappings for built-in Vim commands.
- [vim-repeat](https://github.com/tpope/vim-repeat) — Enables `.` (dot command) to repeat custom mappings from other plugins.
- [vim-move](https://github.com/matze/vim-move) — Move lines up/down with `Alt+j`/`Alt+k`.
- [vim-bookmarks](https://github.com/MattesGroeger/vim-bookmarks) — Bookmark management.
- [vim-signature](https://github.com/kshenoy/vim-signature) — Toggle, navigate, and display marks in the sign column.
- [vim-yoink](https://github.com/tpope/vim-yoink) — Yank ring and clipboard manager.
- [vim-obsession](https://github.com/tpope/vim-obsession) — Session management. Wraps Vim's `:mksession` with modified defaults.
- [ALE (Asynchronous Lint Engine)](https://github.com/dense-analysis/ale) — Linting and fixing engine. Runs linters asynchronously. Supports 100+ tools across 50+ filetypes.

---

## Cross-Compatible Plugins (Vim & Neovim)

Plugins that work in both Vim and Neovim, demonstrating cross-compatible development patterns:

### Editor UI

- [vim-airline](https://github.com/vim-airline/vim-airline) — Status/tab line plugin. Provides extensions for branch, diagnostics, file encoding, and more.
  - [vim-airline-themes](https://github.com/vim-airline/vim-airline-themes) — Collection of color scheme files.
- [lightline.vim](https://github.com/itchyny/lightline.vim) — Status line plugin. Configurable left/right components.
- [indentLine](https://github.com/Yggdroot/indentLine) — Displays thin vertical lines at each indentation level.
- [vim-which-key](https://github.com/liuchengxu/vim-which-key) — Vimscript port of which-key functionality.

### Code Editing

- [vim-textobj-user](https://github.com/kana/vim-textobj-user) — Framework for creating custom text objects.
  - [vim-textobj-indent](https://github.com/kana/vim-textobj-indent) — Text object for indented blocks.
  - [vim-textobj-syntax](https://github.com/kana/vim-textobj-syntax) — Text object for syntax regions.
  - [vim-textobj-function](https://github.com/kana/vim-textobj-function) — Text object for functions.
  - [vim-textobj-argparam](https://github.com/kana/vim-textobj-argparam) — Text object for function arguments.
- [targets.vim](https://github.com/wellle/targets.vim) — Additional text objects. Adds pairs, separators, and alphanumeric targets.
- [vim-polyglot](https://github.com/sheerun/vim-polyglot) — Collection of language packs. Bundles syntax files for 100+ languages.
- [vim-matchup](https://github.com/andymass/vim-matchup) — `%` matching. Works with Treesitter and supports multi-word matching.
- [vim-markdown](https://github.com/preservim/vim-markdown) — Markdown syntax highlighting and folding.
- [vimwiki](https://github.com/vimwiki/vimwiki) — Personal wiki. Supports Markdown, HTML, and custom syntax.
- [tcomment_vim](https://github.com/tomtom/tcomment_vim) — Flexible commenting plugin. Supports block and line comments.
- [nerdcommenter](https://github.com/preservim/nerdcommenter) — Commenting plugin with filetype support.
- [vim-auto-pairs](https://github.com/jiangmiao/auto-pairs) — Auto-pairs for brackets, quotes, and tags.
- [vim-visual-multi](https://github.com/mg979/vim-visual-multi) — Multiple cursors plugin.

### General Utilities

- [vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator) — Navigation between Vim splits and tmux panes.
- [vimux](https://github.com/preservim/vimux) — Runs Vim commands in a tmux pane.
- [neoterm](https://github.com/kassio/neoterm) — Manages terminal REPL sessions integrated with Vim/Neovim.
- [vim-slime](https://github.com/jpalardy/vim-slime) — Sends text from Vim to a tmux pane (or other terminal multiplexer).
- [vim-clipboard](https://github.com/chrisbra/vim-clipboard) — Clipboard integration.
- [emmet-vim](https://github.com/mattn/emmet-vim) — HTML/CSS abbreviation expansion.
- [ctrlp.vim](https://github.com/ctrlpvim/ctrlp.vim) — Full-path fuzzy file, buffer, and tag finder.
- [fzf.vim](https://github.com/junegunn/fzf.vim) — Vimscript wrapper around `fzf`. Provides commands (`:Files`, `:Buffers`, `:Lines`, `:Tags`).
- [denite.nvim](https://github.com/Shougo/denite.nvim) — Unified interface for gathering and displaying information from any source. Written in Python3 and Vimscript.
- [coc.nvim](https://github.com/neoclide/coc.nvim) — IntelliSense engine. Runs as a Node.js process. Provides LSP, snippets, completion, diagnostics, and code actions.
  - [coc-marketplace](https://github.com/fannheyward/coc-marketplace) — Plugin marketplace browser.
  - [coc-json](https://github.com/neoclide/coc-json) — JSON language support.
  - [coc-tsserver](https://github.com/neoclide/coc-tsserver) — TypeScript/JavaScript language support.
- [vim-dadbod](https://github.com/tpope/vim-dadbod) — Database interface. Connects to databases via URL strings.
- [vim-dadbod-ui](https://github.com/kristijanhusak/vim-dadbod-ui) — UI for vim-dadbod. Provides a query buffer and results display.
- [vim-qf](https://github.com/romainl/vim-qf) — Modifies Vim's quickfix window with navigation and usability features.
- [vim-adequate-yank](https://github.com/svermeulen/vim-yoink) — Yank/put management.
- [jedi-vim](https://github.com/davidhalter/jedi-vim) — Python autocompletion using the Jedi library.
- [vim-go](https://github.com/fatih/vim-go) — Go development plugin. Provides syntax, linting, testing, and code generation.
- [vim-ruby](https://github.com/vim-ruby/vim-ruby) — Ruby syntax highlighting and indentation.
- [vim-elixir](https://github.com/elixir-editors/vim-elixir) — Elixir syntax highlighting.
- [typescript-vim](https://github.com/leafgarland/typescript-vim) — TypeScript syntax highlighting.
- [vim-jsx](https://github.com/MaxMEILHON/vim-jsx-pretty) — JSX syntax highlighting.
- [vim-toml](https://github.com/cespare/vim-toml) — TOML syntax support.
- [rust.vim](https://github.com/rust-lang/rust.vim) — Rust syntax highlighting and configuration.

---

## Treesitter & Syntax Highlighting

Treesitter-related plugins for Neovim (nvim-treesitter provides the core integration):

- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) — Treesitter integration for Neovim. Provides syntax highlighting, incremental selection, indentation, and text objects.
- [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) — Treesitter-based text objects for functions, classes, parameters, loops, conditionals.
- [nvim-treesitter-context](https://github.com/nvim-treesitter/nvim-treesitter-context) — Displays code context (function/class/if block) at the top of the window as the cursor scrolls.
- [playground.nvim](https://github.com/nvim-treesitter/playground) — Treesitter syntax tree viewer. Displays the parsed AST with query highlighting.
- [ts-comments.nvim](https://github.com/folke/ts-comments.nvim) — Treesitter-aware comment string detection.
- [nvim-treesitter-refactor](https://github.com/nvim-treesitter/nvim-treesitter-refactor) — Treesitter-based refactoring module. Provides rename and extract functionality.
- [rainbow-delimiters.nvim](https://github.com/HiPhish/rainbow-delimiters.nvim) — Rainbow-colored bracket/parenthesis highlighting using Treesitter parsing.
- [vim-polyglot](https://github.com/sheerun/vim-polyglot) — Collection of language packs for Vim/Neovim. Bundles syntax files for 100+ languages. Written in Vimscript.

## Note-Taking & Markup

Plugins demonstrating text markup integration with Vimscript/Lua patterns:

- [vimwiki](https://github.com/vimwiki/vimwiki) — Personal wiki. Supports Markdown, HTML, and custom syntax. Written in Vimscript.
- [vim-markdown](https://github.com/preservim/vim-markdown) — Markdown syntax highlighting and folding. Written in Vimscript.
- [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim) — Markdown preview plugin. Opens rendered Markdown in a web browser with live reload.
- [render-markdown.nvim](https://github.com/MeanderingProgrammer/render-markdown.nvim) — Renders Markdown with Treesitter: checkboxes, code blocks, headings, tables, and callouts.
- [obsidian.nvim](https://github.com/epwalsh/obsidian.nvim) — Integration for Obsidian.md vaults. Supports note linking, tags, templates, daily notes, and YAML frontmatter.
- [neorg](https://github.com/nvim-neorg/neorg) — Note-taking and task management. Uses a custom file format (`.norg`) parsed by Treesitter.
- [orgmode.nvim](https://github.com/nvim-orgmode/orgmode.nvim) — Emacs Org-mode implementation. Supports agendas, TODO tracking, clocking, and Treesitter parsing.

---

## Community & Discovery

- [Vim Awesome](https://vimawesome.com/) — Plugin directory sourced from GitHub and Vim.org. Provides usage statistics from dotfiles repositories.
- [Neovimcraft](https://neovimcraft.com/) — Directory of Neovim plugins with search and category filtering.
- [r/neovim](https://www.reddit.com/r/neovim/) — Neovim community on Reddit.
- [r/vim](https://www.reddit.com/r/vim/) — Vim community on Reddit.
- [Neovim Discourse](https://neovim.discourse.group/) — Official Neovim forum.
- [Vim Stack Exchange](https://vi.stackexchange.com/) — Q&A site for Vim users.
- [Neovim GitHub Discussions](https://github.com/neovim/neovim/discussions) — Official Neovim discussions on GitHub.
- [Neovim Matrix Chat](https://matrix.to/#/#neovim:matrix.org) — Real-time Neovim chat on Matrix.
- [Vim Dev Mailing List](https://groups.google.com/g/vim_dev) — Vim development mailing list.

---

## Related Awesome Lists

- [awesome-neovim](https://github.com/rockerBOO/awesome-neovim) — List of Neovim plugins, tools, and resources.
- [awesome-vim](https://github.com/akrawchyk/awesome-vim) — Vim plugin list organized by category.
- [vim-plugin-list](https://github.com/altermo/vim-plugin-list) — JSON-formatted list of Vim/Neovim plugins.
- [awesome-lua](https://github.com/LewisJEllis/awesome-lua) — Lua ecosystem resources, including a Neovim section.
- [neovim-plugin-list](https://github.com/topics/neovim-plugins?l=lua) — GitHub topic page for Lua-based Neovim plugins.
- [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) — Single-file Neovim configuration with documentation. Suitable as a learning resource.

---

## Contributing

Contributions are welcome. Please follow these guidelines:

- Add resources related to Vimscript or Lua for Vim/Neovim.
- Include a factual description of what the resource does.
- Avoid subjective claims.
- Prefer linking to the primary source repository.
- Note whether a plugin is Vim-compatible, Neovim-only, or Lua-only.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the authors have waived all copyright and related or neighboring rights to this work.
