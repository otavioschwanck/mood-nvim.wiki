# Breaking Changes

After last upgrade (21/01/2023), you need to do some stuff:

Run at your terminal:

```sh
rm -rf ~/.config/nvim/lua/user/lsp.lua

rm -rf ~/.config/nvim/lua/user/plugins.lua

rm -rf ~/.config/nvim/plugin/packer_compiled.lua

rm -rf ~/.local/share/nvim
```