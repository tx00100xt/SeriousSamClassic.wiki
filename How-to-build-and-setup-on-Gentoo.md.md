## How to build and setup on Gentoo Linux.

To build under Gentoo, you should use the serioussam overlay,  
which is included in the [https://github.com/gentoo/api-gentoo-org](https://github.com/gentoo/api-gentoo-org)

### Getting serioussam overlay

Type this in your terminal:
```bash 
emerge eselect-repository
eselect repository enable serioussam
emaint sync --repo serioussam
```
### To install the games and all add-ons use the metapackage
Assign a value for CD_ROOT
```bash
export CD_ROOT=/mnt/cdrom
```
Mount the СD image of game Serious Sam Classic The First Encounter to /mnt/cdrom
```bash
emerge serioussam-tfe-meta --autounmask=y
unmount /mnt/cdrom
```
Mount the СD image of game Serious Sam Classic The Second Encounter to /mnt/cdrom
```bash
emerge serioussam-tse-meta --autounmask=y
unmount /mnt/cdrom
```
After installation, shortcuts for launching games will appear in the menu,

![menu](https://i121.fastpic.org/big/2023/0419/84/4e2b3b142ef10cdb822d006f9e661084.jpeg)