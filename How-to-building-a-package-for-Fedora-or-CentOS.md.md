## How to building a package for Fedora/CentOS.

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
</pre>

The location of the libraries of modifications is also on the same principle.
<pre>
/usr/lib/"internal game name"/"Mod name"/
/usr/lib64/"internal game name"/"Mod name"/
/usr/lib/i386-linux-gnu/"internal game name"/"Mod name"/
/usr/lib/x86_64-linux-gnu/"internal game name"/"Mod name"/
/usr/lib/arm-linux-gnueabihf/"internal game name"/"Mod name"/
/usr/lib/aarch64-linux-gnu/"internal game name"/"Mod name"/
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
</pre>

The game executable first loads the engine library, which loads the remaining libraries from the subdirectory with the game's internal name.

To get output names by convention, use the cmake build key **-DCMAKE_INSTALL_PREFIX:PATH=/usr**

In accordance with the naming convention, we get the following location of the executable files, game libraries Serious Sam The First Encounter and Serious Sam The Second Encounter for Ubuntu/Dedian x86_64:

<pre>
/usr/bin/serioussam
/usr/bin/serioussam-ded
/usr/bin/serioussam-mkfont
/usr/lib64/libEngine.so
/usr/lib64/serioussam/libShaders.so
/usr/lib64/serioussam/libGame.so
/usr/lib64/serioussam/libEntities.so
/usr/lib64/serioussam/libamp11lib.so
/usr/bin/serioussamse
/usr/bin/serioussamse-ded
/usr/bin/serioussamse-mkfont
/usr/lib64/libEngineMP.so
/usr/lib64/serioussamse/libShaders.so
/usr/lib64/serioussamse/libGameMP.so
/usr/lib64/serioussamse/libEntitiesMP.so
/usr/lib64/serioussamse/libamp11lib.so
</pre>

For mod XPLUS:
<pre>
/usr/lib64/serioussam/XPLUS/libGame.so
/usr/lib64/serioussam/XPLUS/libEntities.so
/usr/lib64/serioussamse/XPLUS/libGameMP.so
/usr/lib64/serioussamse/XPLUS/libEntitiesMP.so
</pre>

For mod Serious Sam Alpha Remake (SSA):
<pre>
/usr/lib64/serioussam/SSA/libGame.so
/usr/lib64/serioussam/SSA/libEntities.so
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
```bash 
USER_NAME=$(logname)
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
* Remark: [You can download ready-made rpm packages and templates for building rpm packages here.](https://github.com/tx00100xt/serioussam-packages)

Now that we know how the executable files, libraries and game data should be located, let's start building rpm packages for Fedora/CentOS x86_64.

#### Installing dependencies