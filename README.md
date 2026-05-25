# nvim-config

Personal Neovim configuration built with [lazy.nvim](https://github.com/folke/lazy.nvim).

## Dependencies

Install with Homebrew before launching Neovim:

```bash
brew install neovim lazygit ripgrep fd node
```

| Tool | Used by |
|------|---------|
| `neovim` >= 0.9 | Core |
| `lazygit` | lazygit.nvim |
| `ripgrep` | Telescope live grep |
| `fd` | Telescope file finder |
| `node` | LSP servers (via Mason) |

## Install

```bash
git clone git@github.com:jarias/nvim-config.git ~/.config/nvim
nvim  # lazy.nvim will auto-install plugins on first launch

## Customization

### Username namespace

The `lua/jarias/` folder uses my name as a Lua namespace. To use your own:

**1. Rename the folder**
```bash
mv ~/.config/nvim/lua/jarias ~/.config/nvim/lua/yourusername
```

**2. Update the references** — these files import from that namespace:

| File | Line to update |
|------|----------------|
| `init.lua` | `require("jarias")` |
| `lua/jarias/core/init.lua` | any `require("jarias.*")` calls |
| `lua/jarias/lazy.lua` | any `require("jarias.*")` calls |

```bash
# Quick find & replace across all files
grep -r "jarias" ~/.config/nvim --include="*.lua" -l
```
```bash
# Replace all occurrences at once
find ~/.config/nvim -name "*.lua" -exec sed -i '' 's/jarias/yourusername/g' {} +
