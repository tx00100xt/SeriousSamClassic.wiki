## How to build and setup on Arch Linux.

To build under Arch Linux, you should use the package serioussam from AUR.

#### Installing dependencies
```bash 
sudo pacman -S --needed base-devel
sudo pacman -S cmake git wget sdl2 nasm zlib libogg libvorbis vulkan-headers vulkan-validation-layers
```
#### Download serioussam snapshot
```bash 
wget https://aur.archlinux.org/cgit/aur.git/snapshot/serioussam.tar.gz
```
#### Unpack and build
```bash 
tar -xzvpf serioussam.tar.gz
cd serioussam
makepkg
sudo pacman -U serioussam-1.10.4-5-x86_64.pkg.tar.zst
```
#### Download serioussam-alpha snapshot
```bash 
wget https://aur.archlinux.org/cgit/aur.git/snapshot/serioussam-alpha.tar.gz
```
#### Unpack and build
```bash 
tar -xzvpf serioussam-alpha.tar.gz
cd serioussam-alpha
makepkg
sudo pacman -U  serioussam-alpha-1.5-1-x86_64.pkg.tar.zst
```
#### Game resources

To start the game, you'll need the original resurces of a licensed copy of Serious Sam: The First Encounter and Serious Sam: The Second Encounter.

#### Steam version. 

If you have a digital copy of the game on Steam then the resources can be found in 
~/.local/share/Steam/SteamApps/common/Serious Sam Classic The Second Encounter/ (the default Steam game installation directory on Linux).

```bash 
cd SeriousSamClassic
sudo cp -vfr "~/.local/share/Steam/SteamApps/common/Serious Sam Classic The First Encounter/"{*.gro,Levels,Help} /usr/share/serioussam/SamTFE/
sudo cp -vfr "~/.local/share/Steam/SteamApps/common/Serious Sam Classic The Second Encounter/"{*.gro,Levels,Help} /usr/share/serioussam/SamTSE/
```

#### GOG version.

If you bought a digital on GOG, you can unpack the resources with the innoextract CLI tool. To install innoextract via your package manager, run:

```bash 
sudo pacman -S innoextract
```

Copy files "setup_serious_sam_the_first_encounter_2.0.0.10.exe" and "setup_serious_sam_the_second_encounter_2.1.0.8.exe" 
to a home directory and run the following commands:

```bash 
innoextract --gog setup_serious_sam_the_first_encounter_2.0.0.10.exe
sudo cp -vfr "app/"{*.gro,Levels,Help} /usr/share/serioussam/SamTFE/
rm setup_serious_sam_the_first_encounter_2.0.0.10.exe
rm -rf app
rm -rf tmp
innoextract --gog setup_serious_sam_the_second_encounter_2.1.0.8.exe
sudo cp -vfr "app/"{*.gro,Levels,Help} /usr/share/serioussam/SamTSE/
rm setup_serious_sam_the_first_encounter_2.0.0.10.exe
rm -rf app
rm -rf tmp
rm -rf commonappdata
```
#### Physical  version.

If you bought a physical copy of the game and you have an ISO of your disk, you can unpack the resources with the any archive manager. 
Game resources are located in the Install directory of the disk. Just copy all the *.gro files from there, 
as well as the Levels directory to directories /usr/share/serioussam/SamTFE/ and /usr/share/serioussam/SamTSE/, respectively, for games Serious Sam: The First Encounter and Serious Sam: The Second Encounter.

#### Launching the game.

After installation, shortcuts for launching games will appear in the menu,

![menu](https://i121.fastpic.org/big/2023/0419/84/4e2b3b142ef10cdb822d006f9e661084.jpeg)
