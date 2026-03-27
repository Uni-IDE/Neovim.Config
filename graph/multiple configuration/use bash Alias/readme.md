# Doc:
- https://neovim.io/doc/user/starting/#%24NVIM_APPNAME
- https://www.w3schools.com/bash/bash_alias.php

# Example:
[kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim?tab=readme-ov-file#faq)

# Steps:
Replace `{{alias}}` & `{{config}} with your preferred name. For example: `kickstart`

move `.config/nvim` to `.config/nvim-{{config}}`

and add to ~/.profile  
`alias {{alias}}='NVIM_APPNAME="nvim-{{config}}" nvim`

Then Logout & Login to pickup your `.profile` changes.

## code:
```
alias=nvk
config=kickstart

mkdir -p .config/nvim-${alias}

echo -e "alias ${alias}='NVIM_APPNAME=\"nvim-${config}\" nvim'" >> ~/.profile
```

## Test:
```
echo 'print("Hello from ${config} profile!")' >> ~/.config/nvim-${config}/init.lua
```
now run: `nvk`

## prime
[bash echo escape quotes](https://askubuntu.com/questions/1502573/how-can-i-echo-double-quotes-around-text)
