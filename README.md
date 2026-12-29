# Kitty Config
A pre-configured setup for the Kitty Terminal Emulator.

## Dependencies
1. [Kitty](https://sw.kovidgoyal.net/kitty/binary/) -- Duh. You can install via your distribution's repository if on Linux (for example, on Arch Linux: `sudo pacman -S kitty`), or on MacOS via homebrew (`brew install --cask kitty`)
2. [Matugen](https://github.com/InioX/matugen) -- Helps with the "Material You" aesthetic. 

## Material-You Support
This has automatic theming via Matugen. Go follow their repo's installation guide. 
My Matugen config will be [here](). You can follow those instructions there if you want my configuration. Alternatively, you can use your own Matugen configuration, provided it includes a compatible Kitty template that generates a `colors.conf` at `~/.config/kitty/colors.conf`.

## Dotfile installation
1. Clone this repository. `git clone https://github.com/punchuinthef/Kitty-Config.git`
2. Make SURE to backup your existing `kitty.conf` file before replacing it with my `.conf` file.
3. Go into the repository: `cd Kitty-Config`
4. Simply drag-n-drop the two dotfiles in `~/.config/kitty`. If the directory doesn't exist, create it: `mkdir -p ~/.config/kitty`.
5. Alternatively, use `cp colors.conf kitty.conf ~/.config/kitty`. Create the directory as needed.
6. Profit! (I would highly recommend removing the folder that you cloned. `rm -rf Kitty-Config`. (**Optional**))
