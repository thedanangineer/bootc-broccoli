
# bootc-broccoli

![bootc broccoli](/scrot/broccoli.png)

It is not all that important.

Veggies are good for you. Bootc is good for you.

Hence bootc-broccoli, where I mix and stir-fry anything. 

Dec 1, 2026: Currently on the menu: an adjusted Cosmic desktop, based on the Ublue base:main image.


### Added:
   
      @cosmic-desktop-environment
      htop
      distrobox
      eza
      fastfetch
      mc
      nnn
      zoxide
      zsh

### Removed:

      ark
      cosmic-edit
      cosmic-player
      firefox
      gnome-calculator
      gnome-disk-utility
      gnome-system-monitor
      im-chooser
      libreoffice-base
      libreoffice-calc
      libreoffice-impress
      libreoffice-writer
      nheko
      nvtop
      okular
      rhythmbox
      system-config-language
      thunderbird
         
  
Most of these have been removed because they are not consistent with Cosmic (ark, okular?) or are available as a flatpak or via distrobox. This is mainly a result of using the metapackage for Cosmic as a base for our bootc image.

From the terminal flatpak and distrobox are available. You can easily install an appstore like Easyflatpak. I install my applications from the cli.

---------

KISS. Install any Fedora-based bootc image first (Silverblue, Kinoite, Bluefin). 

Then:

        sudo bootc switch ghcr.io/thedanangineer/bootc-broccoli


Currently the image gets renewed every Monday, Wednesday and Friday, so sit back and relax. 

---------

Feel free to use these builds and dots. I do not, however, offer or imply any form of support or ongoing maintenance. And of course, you use them entirely at your own risk.

### Bon appetit!
