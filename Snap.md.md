[![serioussamc-vk](https://snapcraft.io//serioussam/badge.svg)](https://snapcraft.io/serioussam)

<h1 align="center">
  <img src="https://raw.githubusercontent.com/tx00100xt/SeriousSamClassic/main/SamTFE/serioussam.png" alt="SeriousSamClassic-VK">
  <br />
  SeriousSamClassic
</h1>

## Version
1.10.6d

## Installation
([Don't have snapd installed?](https://snapcraft.io/docs/core/install))

### From the store

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/serioussam)

This snap is now in the store, simply run

    $ sudo snap install serioussam --beta

## Game data

  This package only provides the engine, you need a valid copy of the (proprietary) game data to launch the game.
  When you first start the game, you will be asked to place your game data along the following paths:

    ~/snap/serioussam/current/.local/share/Serious-Engine/serioussam

    ~/snap/serioussam/current/.local/share/Serious-Engine/serioussamse

  You can place game data in these paths before starting the game. Then the game will start immediately.

## Running SeriousSamClassic
Run it from shell:

    $ serioussam

or

    $ serioussam.se

or simply run the desktop entry, called:  
  
**Serious Sam The First Encounter**,  
**Serious Sam The Second Encounter**.

## Running SeriousSamClassic with XPLUS modification
Run it from shell:

    cd ~/.
    wget https://archive.org/download/sam-tfe-xplus/SamTFE-XPLUS.tar.xz
    wget https://archive.org/download/sam-tse-xplus/SamTSE-XPLUS.tar.xz
    tar -xJvpf SamTFE-XPLUS.tar.xz -C ~/snap/serioussam/current/.local/share/Serious-Engine/serioussam
    tar -xJvpf SamTSE-XPLUS.tar.xz -C ~/snap/serioussam/current/.local/share/Serious-Engine/serioussamse

Next, run the modification from the game menu

## Known Issues

* There is no multiplayer compatibility between Windows and *nix systems.
* If there is no sound at startup, select its format from the audio menu. If you cannot select an audio format, restart the game.
