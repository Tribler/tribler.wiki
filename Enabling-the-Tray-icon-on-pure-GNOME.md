# Enabling the Tray icon on pure GNOME (Fedora 42)

The following steps have been tested on Fedora 42 and will allow you to see the Tribler tray icon:

1. [Software] Install pending Software updates
2. [Software] Install Extensions Manager & start Extensions Manager once
3. Restart machine 
***

4. [Terminal] Execute `sudo dnf install gnome-shell-extension-appindicator`
5. [Software] Install Tribler
6. [Terminal] Execute `mkdir -p ~/.local/share/gnome-shell/extensions/`
7. [Terminal] Execute `ln -s /usr/share/gnome-shell/extensions/appindicatorsupport@rgcjonas.gmail.com ~/.local/share/gnome-shell/extensions/appindicatorsupport@rgcjonas.gmail.com`
8. Restart machine
***

9. [Terminal] Execute `gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com`
