1. Terminal  
    [alacritty](https://github.com/alacritty/alacritty)  

    Windows specific stuff:
     - Install [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
     - Get Xserver: [VcXsrv](https://sourceforge.net/p/vcxsrv/)
     - Follow [alternate setup](https://sourceforge.net/p/vcxsrv/wiki/VcXsrv%20%26%20Win10/)
     - Make [firewall safer](https://x410.dev/cookbook/wsl/protecting-x410-public-access-for-wsl2-via-windows-defender-firewall/)
     - Should already be setup, but [info](https://stackoverflow.com/questions/61860208/wsl-2-run-graphical-linux-desktop-applications-from-windows-10-bash-shell-erro) about the DISPLAY env variable

    Mac specific stuff:
     - Install [homebrew](https://brew.sh/)

2. Dotfile manager  
    [chezmoi](https://github.com/twpayne/chezmoi)  
    `chezmoi init https://github.com/Amndeep7/dotfiles`  
    `chezmoi apply`