Welcome to the flexoki-nvim wiki!


## Plugin specific issues

### fzf-lua

If you have problems with the highlight groups, you may need to set [fzf-colors](https://github.com/ibhagwan/fzf-lua?tab=readme-ov-file#fzf-colors).

For example, this works well with light theme: 

```lua
fzf_colors = {
  ["bg"] = { "bg", "NormalFloat" },
  ["bg+"] = { "bg", "CursorLine" },
  ["fg+"] = { "fg", "Normal" },
  ["gutter"] = { "bg", "NormalFloat" },
  ["hl"] = { "fg", "Normal" },
  ["hl+"] = { "fg", "Boolean" },
},
```