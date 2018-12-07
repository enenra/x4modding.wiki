Cat and Dat files are the primary Archive files for X4 and older X Titles.

In their current iteration the .dat File contains the Data of all files concentrated together. The .cat has the file paths and names, the file starting position/offset, the file size (both in bytes), the edit date (in UNIX time), and a md5 checksum. All of them are seperated by Spaces (Note that the File name may contain Spaces, too, so just using it like a csv with space as seperator wont work.)

(put example file here)


# Loading order/Priority of cat/dat files
(TODO: check if the unix timestamp has any relevancy here)
Cat/Dat files are loaded in a virtual file System for the Game, and when an already existing file is encountered it is overwritten.
Load order is:
* Plain files in Game Root
* 01.cat/dat
* 02.cat/dat
* .....
* 99.cat/dat
* ( Plain files in Game Root if parameter -prefersinglefiles is set ) (TODO: needs verification, might even be after subst cat/dats)
*  => now the extensions are loaded following mod dependencies
* subst_01.cat/dat (into the root directory, possibly overwriting core files)
* subst_02.cat/dat
* ......
* subst_99.cat/dat
* plain files in extension directory
* ext_01.cat/dat (into the extension directory)
* ext_02.cat/dat
* ......
* ext_99.cat/dat


# Extraction of cat/dat files
## Official Tools (Name suggests X Rebirth, but they also work for X4)
* steam://install/282160
* https://www.egosoft.com/download/x_rebirth/bonus_en.php (X Rebirth Catalog Tool 1.10 )

### Full game extraction Script for these
When installing manually install the X Rebirth Tools next to the Game directory (not inside) in a Folder usually named "X Rebirth Tools"
create a new "extract X4.bat" file there with the content:

```RD /S /Q "..\X4 Foundations\X4_extracted"
mkdir "..\X4 Foundations\X4_extracted"
XRcatTool.exe -in "..\X4 Foundations\01.cat" "..\X4 Foundations\02.cat" "..\X4 Foundations\03.cat" "..\X4 Foundations\04.cat" "..\X4 Foundations\05.cat" "..\X4 Foundations\06.cat" "..\X4 Foundations\07.cat" "..\X4 Foundations\08.cat" "..\X4 Foundations\09.cat" "..\X4 Foundations\10.cat" -out "..\X4 Foundations\X4_extracted"```