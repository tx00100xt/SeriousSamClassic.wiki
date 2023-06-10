## How to building a package for Debian/Ubuntu.

### Introduction

This implementation of the source code provides for installation in the system, in the /usr/bin, /usr/lib, /usr/share directories.

During the launch of the game, the engine determines the place of launch, and if the launch occurred from the /usr/bin directory, it switches to the libraries search mode in the system directories. Also adds searching for game data in various directories. About the search for game data will be written below.

Otherwise, the engine considers that a local launch of the game has occurred and will look for game data in the root directory of the game. User data, such as game settings, log, saves, demos will be located in:
<pre>
~/.local/share/Serious-Engine/serioussam/ - for TFE
~/.local/share/Serious-Engine/serioussamse/ - for TSE
</pre>

If you start the game with the **<span style="color:blue">+portable</span>** key, then there will be a full portable mode and user data, such as game settings, log, saves, demos will also be located in the root directory of the game.

#### Naming conventions for executable files and libraries

Internal game name for Serious Sam The First Encounter is s **<span style="color:blue">serioussam</span>**, for Serious Sam The Second Encounter is **<span style="color:blue">serioussamse</span>**.
These names are initially accepted in the engine and are used for example in a network game and a master server.

#### Location of executables, libraries, and modification libraries.

The executable files of the game are located in the '/usr/bin' directory.
<pre>
/usr/bin/"internal game name"
</pre>

The dedicated server and the font creation utility for the game are also located in this directory.
<pre>
/usr/bin/"internal game name"-ded
/usr/bin/"internal game name"-mkfont
</pre>

The game libraries will be searched in the following [directories:](https://github.com/tx00100xt/SeriousSamClassic/blob/main/SamTFE/Sources/Engine/Engine.cpp#L748)
<pre>
/usr/lib/"internal game name"/
/usr/lib64/"internal game name"/
/usr/lib/i386-linux-gnu/"internal game name"/
/usr/lib/x86_64-linux-gnu/"internal game name"/
/usr/lib/arm-linux-gnueabihf/"internal game name"/
/usr/lib/aarch64-linux-gnu/"internal game name"/
/usr/lib/riscv64-linux-gnu/"internal game name"/
/usr/lib/powerpc64-linux-gnu/"internal game name"/
/usr/lib/s390x-linux-gnu/"internal game name"/
</pre>

The location of the libraries of modifications is also on the same principle.
<pre>
/usr/lib/"internal game name"/Mods/"Mod name"/
/usr/lib64/"internal game name"/Mods/"Mod name"/
/usr/lib/i386-linux-gnu/"internal game name"/Mods/"Mod name"/
/usr/lib/x86_64-linux-gnu/"internal game name"/Mods/"Mod name"/
/usr/lib/arm-linux-gnueabihf/"internal game name"/Mods/"Mod name"/
/usr/lib/aarch64-linux-gnu/"internal game name"/Mods/"Mod name"/
/usr/lib/riscv64-linux-gnu/"internal game name"/Mods/"Mod name"/
/usr/lib/powerpc64-linux-gnu/"internal game name"/Mods/"Mod name"/
/usr/lib/s390x-linux-gnu/"internal game name"/Mods/"Mod name"/
</pre>

Game libraries are assigned a suffix defined in file ModEXT.txt
The suffix is assigned to both game libraries and mod libraries.

The game library engine must be located in the standard library search area. In one of:
<pre>
/usr/lib
/usr/lib64
/usr/lib/i386-linux-gnu
/usr/lib/x86_64-linux-gnu
/usr/lib/arm-linux-gnueabihf
/usr/lib/aarch64-linux-gnu
/usr/lib/riscv64-linux-gnu
/usr/lib/powerpc64-linux-gnu
/usr/lib/s390x-linux-gnu
</pre>

The game executable first loads the engine library, which loads the remaining libraries from the subdirectory with the game's internal name.

To get output names by convention, use the cmake build key **-DCMAKE_INSTALL_PREFIX:PATH=/usr**

In accordance with the naming convention, we get the following location of the executable files, game libraries Serious Sam The First Encounter and Serious Sam The Second Encounter for Ubuntu/Dedian x86_64:

<pre>
/usr/bin/serioussam
/usr/bin/serioussam-ded
/usr/bin/serioussam-mkfont
/usr/lib/x86_64-linux-gnu/libEngine.so
/usr/lib/x86_64-linux-gnu/serioussam/libShaders.so
/usr/lib/x86_64-linux-gnu/serioussam/libGame.so
/usr/lib/x86_64-linux-gnu/serioussam/libEntities.so
/usr/lib/x86_64-linux-gnu/serioussam/libamp11lib.so
/usr/bin/serioussamse
/usr/bin/serioussamse-ded
/usr/bin/serioussamse-mkfont
/usr/lib/x86_64-linux-gnu/libEngineMP.so
/usr/lib/x86_64-linux-gnu/serioussamse/libShaders.so
/usr/lib/x86_64-linux-gnu/serioussamse/libGameMP.so
/usr/lib/x86_64-linux-gnu/serioussamse/libEntitiesMP.so
/usr/lib/x86_64-linux-gnu/serioussamse/libamp11lib.so
</pre>

For mod XPLUS:
<pre>
/usr/lib/x86_64-linux-gnu/serioussam/Mods/XPLUS/libGame.so
/usr/lib/x86_64-linux-gnu/serioussam/Mods/XPLUS/libEntities.so
/usr/lib/x86_64-linux-gnu/serioussamse/Mods/XPLUS/libGameMP.so
/usr/lib/x86_64-linux-gnu/serioussamse/Mods/XPLUS/libEntitiesMP.so
</pre>

For mod Serious Sam Alpha Remake (SSA):
<pre>
/usr/lib/x86_64-linux-gnu/serioussam/Mods/SSA/libGame.so
/usr/lib/x86_64-linux-gnu/serioussam/Mods/SSA/libEntities.so
</pre>

#### Location of game data, user data, and data modifications

During the launch of the game, the engine determines the launch location, and if the launch occurred from the /usr/bin directory, then the game data will be searched for the recommended paths. If the game data is not found using the recommended paths, then the search will be in the home directory, and when the game files are found, the path will be written to the configuration file (not recommended). If the game files are not found, a message box will appear.

Recommended paths for hosting game data:
<pre>
/usr/share/serioussam/ - for TFE
/usr/share/serioussamse/ - for TSE
</pre>
or
<pre>
~/.local/share/Serious-Engine/serioussam/ - for TFE
~/.local/share/Serious-Engine/serioussamse/ - for TSE
</pre>
Mod Data:
<pre>
/usr/share/serioussam/Mods/"Mod name" - for TFE
/usr/share/serioussamse/Mods/"Mod name" - for TSE
</pre>
or
<pre>
~/.local/share/Serious-Engine/serioussam/Mods/"Mod name" - for TFE
~/.local/share/Serious-Engine/serioussamse/Mods/"Mod name" - for TSE
</pre>

t is not allowed to arrange game data parts in different recommended paths. Also, if you chose your own path (which is not recommended), it must be the only one.

The file SE1_10b.gro is not included in the game data distributed on CDs or digital stores.
If you chose the first recommended option, set it to:
<pre>
/usr/share/serioussam/SE1_10b.gro - for TFE
/usr/share/serioussamse/SE1_10b.gro - for TSE
</pre>
If you have chosen the second recommended option, then add additional lines to the post install script:  
* Remark: For Ubuntu use **USER_NAME=$(loginctl user-status|awk 'NR==1{print $1}')** instead of **USER_NAME=$(logname)**
```bash 
USER_NAME=$(logname)
if test -z "$USER_NAME" ; then USER_NAME=$(loginctl user-status|awk 'NR==1{print $1}')  ; fi
USER_GROUP=$(id -gn $USER_NAME)
HOME_DIR=$(cat /etc/passwd | grep $USER_NAME |  sed -r 's!^[^/]+!!' | sed -r 's/:.+//')
mkdir -p $HOME_DIR/.local/share/Serious-Engine
mkdir -p $HOME_DIR/.local/share/Serious-Engine/serioussam
mkdir -p $HOME_DIR/.local/share/Serious-Engine/serioussamse
cp -rf /usr/share/serioussam/SE1_10b.gro $HOME_DIR/.local/share/Serious-Engine/serioussam
cp -rf /usr/share/serioussamse/SE1_10b.gro $HOME_DIR/.local/share/Serious-Engine/serioussamse
chown -R $USER_NAME:$USER_GROUP $HOME_DIR/.local/share/Serious-Engine
```
As an example, when creating packages and placing data, we will choose the second option of the recommended location.  
* Remark: [You can download ready-made deb packages and templates for building deb packages here.](https://github.com/tx00100xt/serioussam-packages)

Now that we know how the executable files, libraries and game data should be located, let's start compiling and building packages for Ubuntu/Dedian x86_64.

#### Installing dependencies
```bash 
sudo apt-get install build-essential cmake flex bison nasm git wget libsdl2-dev libvorbis-dev zlib1g-dev debhelper lintian gdebi md5deep 
```
#### Getting the source code
```bash 
git clone https://github.com/tx00100xt/SeriousSamClassic.git
git clone https://github.com/tx00100xt/SeriousSamAlphaRemake.git
```
#### Change CMakeLists.txt
Since you are building a package for everyone, you need to replace -march=native to mtune=generis in the CMakeLists.txt file
```bash 
cd SeriousSamClassic
find . -name "CMakeLists.txt" -exec sed -i 's/-march=native/-mtune=generic/g' {} +
cd ..
cd SeriousSamAlphaRemake
find . -name "CMakeLists.txt" -exec sed -i 's/-march=native/-mtune=generic/g' {} +
cd ..
```
#### Building SamTFE and SamTFE XPLUS
```bash 
cd SeriousSamClassic/SamTFE/Sources
mkdir build
mkdir build-xplus
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DCMAKE_BUILD_TYPE=Release -DTFE=TRUE ..
make ecc
make -j8
cd ..
cp -vfr Entities/PlayerWeaponsHD.es Entities/PlayerWeapons.es
cd build-xplus
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DCMAKE_BUILD_TYPE=Release -DTFE=TRUE ..
make ecc
make -j8
cd ../../../../
```
#### Building SamTSE and SamTSE XPLUS
```bash 
cd SeriousSamClassic/SamTSE/Sources
mkdir build
mkdir build-xplus
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DCMAKE_BUILD_TYPE=Release ..
make ecc
make -j8
cd ..
cp -vfr EntitiesMP/PlayerWeaponsHD.es EntitiesMP/PlayerWeapons.es
cd build-xplus
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DCMAKE_BUILD_TYPE=Release ..
make ecc
make -j8
cd ../../../../
```
#### Build for SeriousSamAlphaRemake
```bash 
cd SeriousSamAlphaRemake/Sources
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DTFE=TRUE ..
make ecc
make -j8
cd ../../../
```
### Prepare and building deb package

#### serioussamclassic:

Create directories for the package being created.
```bash 
mkdir serioussamclassic-1.10.4-1_buster13_amd64
cd serioussamclassic-1.10.4-1_buster13_amd64
mkdir {DEBIAN,usr,usr/bin,usr/share,usr/share/serioussam,usr/share/serioussamse,usr/share/applications}
mkdir {usr/lib,usr/lib/x86_64-linux-gnu,usr/lib/x86_64-linux-gnu/serioussam,usr/lib/x86_64-linux-gnu/serioussamse}
mkdir {usr/share/icons,usr/share/icons/hicolor,usr/share/icons/hicolor/32x32,usr/share/icons/hicolor/32x32/apps,,usr/share/icons/hicolor/48x48,usr/share/icons/hicolor/48x48/apps}
cd ..
```
Let's copy the compiled files and data files.
```bash
cd SeriousSamClassic
cp -vfr SamTFE/Sources/build/serioussam* ../serioussamclassic-1.10.4-1_buster13_amd64/usr/bin
cp -vfr SamTSE/Sources/build/serioussamse* ../serioussamclassic-1.10.4-1_buster13_amd64/usr/bin
cp -vfr SamTFE/Sources/build/Debug/libEngine.so ../serioussamclassic-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu
cp -vfr SamTSE/Sources/build/Debug/libEngineMP.so ../serioussamclassic-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu
cp -vfr SamTFE/Sources/build/Debug/{libShaders.so,libGame.so,libEntities.so,libamp11lib.so} ../serioussamclassic-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussam
cp -vfr SamTSE/Sources/build/Debug/{libShaders.so,libGameMP.so,libEntitiesMP.so,libamp11lib.so} ../serioussamclassic-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussamse
cp -vfr SamTFE/{SE1_10b.gro,ModEXT.txt} ../serioussamclassic-1.10.4-1_buster13_amd64/usr/share/serioussam
cp -vfr SamTSE/{SE1_10b.gro,ModEXT.txt} ../serioussamclassic-1.10.4-1_buster13_amd64/usr/share/serioussamse
cd ..
```
Now let's create the files to create the deb package.

```bash
cd serioussamclassic-1.10.4-1_buster13_amd64/DEBIAN
```
```bash
nano -w control
```
```bash
Package: serioussamclassic
Version: 1.10.4-0
Architecture: amd64
Section: games
Priority: optional
Installed-Size: 12600
Maintainer: tx00100xt <tx00100xt@yandex.ru>
Homepage: https://github.com/tx00100xt/SeriousSamClassic.git
Pre-Depends:
Conflicts: serioussamclassic-vk
Recommends: mangohud
Depends: libc6 (>= 2.28), libsdl2-2.0-0 (>= 2.0.6), libstdc++6 (>= 5), zlib1g (>= 1:1.1.4), libvorbisfile3
Description: Open source game engine version developed by Croteam for Serious Sam Classic (Windows, Linux, FreeBSD, Raspberry Pi OS)
```

```bash
nano -w postinst
chmod 775 postinst
```
```bash
#!/bin/bash
set -e
USER_NAME=$(logname)
if test -z "$USER_NAME" ; then USER_NAME=$(loginctl user-status|awk 'NR==1{print $1}')  ; fi
USER_GROUP=$(id -gn $USER_NAME)
HOME_DIR=$(cat /etc/passwd | grep $USER_NAME |  sed -r 's!^[^/]+!!' | sed -r 's/:.+//')
mkdir -p $HOME_DIR/.local/share/Serious-Engine
mkdir -p $HOME_DIR/.local/share/Serious-Engine/serioussam
mkdir -p $HOME_DIR/.local/share/Serious-Engine/serioussamse
cp -rf /usr/share/serioussam/SE1_10b.gro $HOME_DIR/.local/share/Serious-Engine/serioussam
cp -rf /usr/share/serioussamse/SE1_10b.gro $HOME_DIR/.local/share/Serious-Engine/serioussamse
chown -R $USER_NAME:$USER_GROUP $HOME_DIR/.local/share/Serious-Engine
set -e
if [ "$1" = "configure" ] && [ -x "`which update-menus 2>/dev/null`" ] ; then update-menus ; fi
if [ "$1" = "configure" ] && [ -x "`which update-desktop-database 2>/dev/null`" ] ; then update-desktop-database ; fi
```

```bash
nano -w postrm
chmod 775 postrm
```
```bash
#!/bin/bash
set -e
USER_NAME=$(logname)
if test -z "$USER_NAME" ; then USER_NAME=$(loginctl user-status|awk 'NR==1{print $1}')  ; fi
HOME_DIR=$(cat /etc/passwd | grep $USER_NAME |  sed -r 's!^[^/]+!!' | sed -r 's/:.+//')
rm -rf $HOME_DIR/.local/share/Serious-Engine/serioussam/SE1_10b.gro
rm -rf $HOME_DIR/.local/share/Serious-Engine/serioussamse/SE1_10b.gro
set -e
if [ -x "`which update-menus 2>/dev/null`" ] ; then update-menus ; fi
if [ -x "`which update-desktop-database 2>/dev/null`" ] ; then update-desktop-database ; fi
```

```bash
cd ..
cd usr/share/applications
```

```bash
nano -w serioussam.desktop
```
<pre>
[Desktop Entry]
Name=Serious Sam The First Encounter
Type=Application
Comment=Linux port of Serious Sam Classic The First Encounter
Exec=serioussam
TryExec=serioussam
Icon=serioussam
Categories=Application;Game;
</pre>

```bash
nano -w serioussamse.desktop
cd ../../../
```

<pre>
[Desktop Entry]
Name=Serious Sam The Second Encounter
Type=Application
Comment=Linux port of Serious Sam Classic The Second Encounter
Exec=serioussamse
TryExec=serioussamse
Icon=serioussam
Categories=Application;Game;
</pre>

Choose a suitable game icon for the shortcut in the menu and copy it to the prepared package
```bash
cp serioussam.png usr/share/icons/hicolor/32x32,usr/icon/hicolor/32x32/apps
cp serioussam.png usr/share/icons/hicolor/48x48,usr/icon/hicolor/48x48/apps
```

Let's calculate the md5 sums of the files in the package.
```bash
md5deep -rl usr > DEBIAN/md5sums
```
Assign file permissions

```bash
cd ../
sudo chown -R root:root serioussamclassic-1.10.4-1_buster13_amd64
```
Let's build a deb package.

```bash
sudo dpkg-deb --build serioussamclassic-1.10.4-1_buster13_amd64
```
Now let's build deb packages for modifications

#### serioussamclassic-xplus:

Create directories for the package being created.
```bash 
mkdir serioussamclassic-xplus-1.10.4-1_buster13_amd64
cd serioussamclassic-xplus-1.10.4-1_buster13_amd64
mkdir {DEBIAN,usr,usr/lib,usr/lib/x86_64-linux-gnu}
mkdir {usr/lib/x86_64-linux-gnu/serioussam,usr/lib/x86_64-linux-gnu/serioussamse}
mkdir {usr/lib/x86_64-linux-gnu/serioussam/Mods,usr/lib/x86_64-linux-gnu/serioussam/Mods/XPLUS}
mkdir {usr/lib/x86_64-linux-gnu/serioussamse/Mods,usr/lib/x86_64-linux-gnu/serioussamse/Mods/XPLUS}
cd ..
```
Let's copy the compiled files and data files.
```bash
cd SeriousSamClassic
cp -vfr SamTFE/Sources/build-xplus/Debug/libGame.so ../serioussamclassic-xplus-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussam/Mods/XPLUS
cp -vfr SamTFE/Sources/build-xplus/Debug/libEntities.so ../serioussamclassic-xplus-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussam/Mods/XPLUS
cp -vfr SamTSE/Sources/build-xplus/Debug/libGameMP.so ../serioussamclassic-xplus-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussamse/Mods/XPLUS
cp -vfr SamTSE/Sources/build-xplus/Debug/libEntitiesMP.so ../serioussamclassic-xplus-1.10.4-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussamse/Mods/XPLUS
cd ..
```
Now let's create the files to create the deb package.

```bash
cd serioussamclassic-xplus-1.10.4-1_buster13_amd64/DEBIAN
```
```bash
nano -w control
```
```bash
Package: serioussamclassic-xplus
Version: 1.10.4-0
Architecture: amd64
Section: games
Priority: optional
Installed-Size: 12600
Maintainer: tx00100xt <tx00100xt@yandex.ru>
Homepage: https://github.com/tx00100xt/SeriousSamClassic-VK.git
Pre-Depends:
Recommends: mangohud
Depends: libc6 (>= 2.28), libsdl2-2.0-0 (>= 2.0.6), libstdc++6 (>= 5), zlib1g (>= 1:1.1.4), libvorbisfile3, serioussamclassic | serioussamclassic-vk
Description: Open source nodifications based on game engine version developed by Croteam for Serious Sam Classic (Windows, Linux, FreeBSD, Raspberry Pi OS)
```

```bash
nano -w postinst
chmod 775 postinst
```
<pre>
#!/bin/bash
set -e
if [ "$1" = "configure" ] && [ -x "`which update-menus 2>/dev/null`" ] ; then update-menus ; fi
if [ "$1" = "configure" ] && [ -x "`which update-desktop-database 2>/dev/null`" ] ; then update-desktop-database ; fi
</pre>

```bash
nano -w postrm
chmod 775 postrm
```
<pre>
#!/bin/bash
set -e
if [ -x "`which update-menus 2>/dev/null`" ] ; then update-menus ; fi
if [ -x "`which update-desktop-database 2>/dev/null`" ] ; then update-desktop-database ; fi
</pre>

Let's calculate the md5 sums of the files in the package.
```bash
cd ../
md5deep -rl usr > DEBIAN/md5sums
```
Assign file permissions

```bash
cd ../
sudo chown -R root:root serioussamclassic-xplus-1.10.4-1_buster13_amd64
```
Let's build a deb package.

```bash
sudo dpkg-deb --build serioussamclassic-xplus-1.10.4-1_buster13_amd64
```
#### serioussamclassic-alpha:

Create directories for the package being created.
```bash 
mkdir serioussamclassic-alpha-1.5.1-1_buster13_amd64
cd serioussamclassic-alpha-1.5.1-1_buster13_amd64
mkdir {DEBIAN,usr,usr/lib,usr/lib/x86_64-linux-gnu,usr/lib/x86_64-linux-gnu/serioussam}
mkdir {usr/lib/x86_64-linux-gnu/serioussam/Mods,usr/lib/x86_64-linux-gnu/serioussam/Mods/SSA}
cd ..
```
Let's copy the compiled files and data files.
```bash
cp -vfr SeriousSamAlphaRemake/Sources/build/Debug/*.so serioussamclassic-alpha-1.5.1-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussam/Mods/SSA
```
Since the Alpha Remake modification contains mp3 files, you need to create a symbolic link to library amp11lib.
```bash
cd serioussamclassic-alpha-1.5.1-1_buster13_amd64/usr/lib/x86_64-linux-gnu/serioussam/Mods/SSA
ln -sf ../../libamp11lib.so libamp11lib.so
cd ../../../../../../../
```

Now let's create the files to create the deb package.

```bash
cd serioussamclassic-alpha-1.5.1-1_buster13_amd64/DEBIAN
```
```bash
nano -w control
```
```bash
Package: serioussamclassic-alpha
Version: 1.5.1-1
Architecture: amd64
Section: games
Priority: optional
Installed-Size: 12600
Maintainer: tx00100xt <tx00100xt@yandex.ru>
Homepage: https://github.com/tx00100xt/SeriousSamAlphaRemake.git
Pre-Depends:
Recommends: mangohud
Depends: libc6 (>= 2.28), libsdl2-2.0-0 (>= 2.0.6), libstdc++6 (>= 5), zlib1g (>= 1:1.1.4), libvorbisfile3, serioussamclassic | serioussamclassic-vk
Description: Open source nodifications based on game engine version developed by Croteam for Serious Sam Classic (Windows, Linux, FreeBSD, Raspberry Pi OS)
```

```bash
nano -w postinst
chmod 775 postinst
```
<pre>
#!/bin/bash
set -e
if [ "$1" = "configure" ] && [ -x "`which update-menus 2>/dev/null`" ] ; then update-menus ; fi
if [ "$1" = "configure" ] && [ -x "`which update-desktop-database 2>/dev/null`" ] ; then update-desktop-database ; fi
</pre>

```bash
nano -w postrm
chmod 775 postrm
```
<pre>
#!/bin/bash
set -e
if [ -x "`which update-menus 2>/dev/null`" ] ; then update-menus ; fi
if [ -x "`which update-desktop-database 2>/dev/null`" ] ; then update-desktop-database ; fi
</pre>

Let's calculate the md5 sums of the files in the package.
```bash
cd ../
md5deep -rl usr > DEBIAN/md5sums
```
Assign file permissions

```bash
cd ../
sudo chown -R root:root serioussamclassic-alpha-1.5.1-1_buster13_amd64
```
Let's build a deb package.

```bash
sudo dpkg-deb --build serioussamclassic-alpha-1.5.1-1_buster13_amd64
```

You can use gdebi-gtk to install the package.

![gdebi](https://i121.fastpic.org/big/2023/0422/13/118c62414b52ab8bdaca0bc6cb821513.jpeg)

### Modifications resources

#### Getting Aplha Remake Data
```bash 
wget https://archive.org/download/serioussam-alpharemake-mod-data/SeriousSamAlphaRemake_v1.5.7z
7z x -o~/.local/share/Serious-Engine/serioussam SeriousSamAlphaRemake_v1.5.7z
```
or
```bash 
for var in a b c d; do wget https://github.com/tx00100xt/serioussam-mods/raw/main/SamTFE-SSA/SeriousSamAlphaRemake_v1.5.tar.xz.parta$var; done; cat SeriousSamAlphaRemake_v1.5.tar.xz.part* > SeriousSamAlphaRemake_v1.5.tar.xz
```

```bash
tar -xJvpf SeriousSamAlphaRemake_v1.5.tar.xz 
mkdir ~/.local/share/Serious-Engine/serioussam/Mods
cp -vfr Mods/* ~/.local/share/Serious-Engine/serioussam/Mods
rm -rf Mods
```

#### Getting XPLUS Data
```bash 
wget https://archive.org/download/sam-tfe-xplus/SamTFE-XPLUS.tar.xz

wget https://archive.org/download/sam-tse-xplus/SamTSE-XPLUS.tar.xz
```
or
```bash
for var in a b c; do wget https://github.com/tx00100xt/serioussam-mods/raw/main/SamTFE-XPLUS/SamTFE-XPLUS.tar.xz.parta$var; done; cat SamTFE-XPLUS.tar.xz.part* > SamTFE-XPLUS.tar.xz

for var in a b c; do wget https://github.com/tx00100xt/serioussam-mods/raw/main/SamTSE-XPLUS/SamTSE-XPLUS.tar.xz.parta$var; done; cat SamTSE-XPLUS.tar.xz.part* > SamTSE-XPLUS.tar.xz
```
```bash
tar -xJvpf SamTFE-XPLUS.tar.xz
cp -vfr Mods/* ~/.local/share/Serious-Engine/serioussam/Mods
rm -rf Mods
```
```bash
tar -xJvpf SamTSE-XPLUS.tar.xz
mkdir ~/.local/share/Serious-Engine/serioussamse/Mods
cp -vfr Mods/* ~/.local/share/Serious-Engine/serioussamse/Mods
rm -rf Mods
```

### Game resources

To start the game, you'll need the original resurces of a licensed copy of Serious Sam: The First Encounter and Serious Sam: The Second Encounter.

#### Steam version. 

If you have a digital copy of the game on Steam then the resources can be found in 
~/.local/share/Steam/SteamApps/common/Serious Sam Classic The Second Encounter/ (the default Steam game installation directory on Linux).

```bash 
cd SeriousSamClassic
cp -vfr "~/.local/share/Steam/SteamApps/common/Serious Sam Classic The First Encounter/"{*.gro,Levels,Help} ~/.local/share/Serious-Engine/serioussam
cp -vfr "~/.local/share/Steam/SteamApps/common/Serious Sam Classic The Second Encounter/"{*.gro,Levels,Help} ~/.local/share/Serious-Engine/serioussamse
```

#### GOG version.

If you bought a digital on GOG, you can unpack the resources with the innoextract CLI tool. To install innoextract via your package manager, run:

```bash 
sudo apt-get install innoextract
```

Copy files "setup_serious_sam_the_first_encounter_2.0.0.10.exe" and "setup_serious_sam_the_second_encounter_2.1.0.8.exe" 
to a home directory and run the following commands:

```bash 
cd ~/.
innoextract --gog setup_serious_sam_the_first_encounter_2.0.0.10.exe
cp -vfr "app/"{*.gro,Levels,Help} ~/.local/share/Serious-Engine/serioussam
rm setup_serious_sam_the_first_encounter_2.0.0.10.exe
rm -rf app
rm -rf tmp
innoextract --gog setup_serious_sam_the_second_encounter_2.1.0.8.exe
cp -vfr "app/"{*.gro,Levels,Help} ~/.local/share/Serious-Engine/serioussamse
rm setup_serious_sam_the_first_encounter_2.0.0.10.exe
rm -rf app
rm -rf tmp
rm -rf commonappdata
```
#### Physical  version.

If you bought a physical copy of the game and you have an ISO of your disk, you can unpack the resources with the any archive manager. 
Game resources are located in the Install directory of the disk. Just copy all the *.gro files from there, 
as well as the Levels directory to directories ~/.local/share/Serious-Engine/serioussam and ~/.local/share/Serious-Engine/serioussamse, respectively, for games Serious Sam: The First Encounter and Serious Sam: The Second Encounter.

#### Launching the game.

To start the game type in consolet:
```bash
serioussam
```
or
```bash
serioussamse
```

You can also use the launch of the game through the menu.
After installing the packages and copying all the data, you can check what we got.

![alpha1](https://i121.fastpic.org/big/2023/0422/fe/c2f7001fb0a2435d9e207c3e3f5613fe.jpeg)
![alpha2](https://i121.fastpic.org/big/2023/0422/89/52187fef5b1e91b0757a71b70ba0a089.jpeg)