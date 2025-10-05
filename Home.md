This wiki will contain documentation for the open-compote libraries and schema documentation for all supported formats and versions. Currently, only some versions of the Relic SGA archive format are supported. But I would like to support all .sga versions in the future.

If you find any errors in this wiki, please open a new GitHub issue.

# SGA Archive
Relic game archive is an binary file format. Is used for storing compress folder structure similar to ZIP or RAR formats. SGA is developed by Relic Entertainment for their Essence game engine. Can be identified by the .sga file extension.

SGA folder structure is similar to Windows file system. The structure is divided in to drives, folders and files. Where folder function as a root object of the folder structure, similarly to Windows drives.(`C:\`, `D:\`, ...) But unlike windows, SGA drives does not contains file directly. Each Drive needs to have one root folder. Each folder can contain files and other sub folders.

List of Essence engine games and associated .sga versions:

| Version        | Games                                                  |
| --------       | -------------                                          |
| [2.0](./SGA-V2)| Impossible Creatures,<br> Warhammer 40,000: Dawn of War|
| 3.0            | The Outfit                                             |
| [4.0](./SGA-V4)| Company of heroes                                      |
| [5.0](./SGA-V5)| Warhammer 40,000: Dawn of War 2                        |
| [7.0](./SGA-V7)| Company of Heroes 2                                    |
| 9.0            | Warhammer 40,000: Dawn of War 3                        |
| 10.0           | Age of Empires 4,<br> Company of Heroes 3              |

> SGA archives used by Impossible Creatures and Warhammer 40,000: Dawn of War are both marked as version 2, but both formats are incompatible with each other. More info in [2.0](./SGA-V2#file-definition).

## SGA structure overview 
Sga archive is divided into 3 main parts: archive header, Table of contents and data block. Position, size and exact fields of all parts are different between sga version.

### SGA Archive header
It`s always in the beginning of the file. It always start with an ascii string "ARCHVIE_" followed by version, and other global information about archive, like its size or MD5 checksum. 

### Table of contents (TOC)
Table of contents always contains metadata about files and folders in the archive like their names, structure, sizes. It is usually positioned after archive header, but in some versions(v5.0) of SGA format can also be positioned at the end of the file.

### Data block
Data block contains the actual content of archived files. In most cases the files are compressed using ZLIB compression, but SGA also supports storing uncompressed files. All file contents are put after each other without any spacing or metadata. Position, size and compression type is stored in file metadata in TOC.

Beginning of the data block does not need to be aligned with the start of the first file content.