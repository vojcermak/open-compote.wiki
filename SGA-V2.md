## Archive Header

| Start | Stop | Size  | Type              | Name         |
| ----- | ---- | ----- | ----------------- | ------------ |
| 0     | 7    | 8     | ASCII             | Magic word   |
| 8     | 11   | 4     | UInt-32           | Version      |
| 12    | 27   | 16    | MD5 Hash          | File hash    |
| 28    | 155  | 112   | String (utf-16-le)| Archive name |
| 156   | 171  | 16    | MD5 Hash          | TOC hash     |
| 172   | 175  | 4     | UInt-32           | TOC size     |
| 176   | 179  | 4     | UInt-32           | Data offset  |

1. Magic word - Used to identify binary file as SGA archive. Always contains ASCII string "ARCHIVE_".
2. Version - Used to identify exact version of sga archive. For SGA V2 it should always be 2. 

> Other SGA versions can divide this field to major and minor values, but I was not able to verify this for SGA v2 archives. 

3. File hash - Used for [error correction](./Error-Correction).
4. Archive name - Utf-16-le string with name of the archive. This name is not the same as the name of the .sga file.
5. TOC hash - Used for [error correction](./Error-Correction).
6. TOC size - Table of contents size in bytes. 
7. Data offset - The starting position of the data block.

## Table of Contents (TOC)
Table of contents is located directly after the archive header. TOC is divided to 5 parts: TOC header, Drive definition list, Folder definition list, File definition list and name list. 

### TOC Header

| Start | Stop | Size  | Type              | Name         |
| ----- | ---- | ----- | ----------------- | ------------ |
| 0     | 3    | 4     | UInt-32           | Drive offset |
| 4     | 5    | 2     | UInt-16           | Drive count  |
| 6     | 9    | 4     | UInt-32           | Folder offset|
| 10    | 11   | 2     | UInt-16           | Folder count |
| 12    | 15   | 4     | UInt-32           | File offset  |
| 16    | 17   | 2     | UInt-16           | File count   |
| 18    | 21   | 4     | UInt-32           | Name offset  |
| 22    | 23   | 2     | UInt-16           | Name count   |

1. Drive offset -
2. Drive count -
3. Folder offset -
4. Folder count -
5. File offset -
6. File count -
7. Name offset -
8. Name count -

### Drives definition

| Start | Stop | Size  | Type              | Name         |
| ----- | ---- | ----- | ----------------- | ------------ |
| 0     | 63   | 64    | String            | Alias        |
| 64    | 127  | 64    | String            | Name         |
| 128   | 129  | 2     | UInt-16           | First folder |
| 130   | 131  | 2     | UInt-16           | Last folder  |
| 132   | 133  | 2     | UInt-16           | First file   |
| 134   | 135  | 2     | UInt-16           | Last file    |
| 136   | 137  | 2     | UInt-16           | Root folder  |

1. Alias -
2. Name -
3. First folder -
4. Last folder -
5. First file -
6. Last file -
7. Root folder -

### Folders definition

| Start | Stop | Size  | Type              | Name         |
| ----- | ---- | ----- | ----------------- | ------------ |
| 0     | 3    | 4     | UInt-32           | Name offset  |
| 4     | 5    | 2     | UInt-16           | First folder |
| 5     | 6    | 2     | UInt-16           | Last folder  |
| 7     | 8    | 2     | UInt-16           | First file   |
| 8     | 9    | 2     | UInt-16           | Last file    |

1. Name offset -
2. First folder -
3. Last folder -
4. First file -
5. Last file -

### File definition

| Start | Stop | Size  | Type              | Name              |
| ----- | ---- | ----- | ----------------- | ----------------- |
| 0     | 3    | 4     | UInt-32           | Name offset       |
| 0     | 3    | 4     | UInt-32           | Storage Flag      |
| 0     | 3    | 4     | UInt-32           | Data Offset       |
| 0     | 3    | 4     | UInt-32           | Compressed Size   |
| 0     | 3    | 4     | UInt-32           | Decompressed Size |

1. Name offset -
2. Storage Flag -

> Difference between the Impossible Creatures archives and DOW archives is the size of the storage flag; Dawn Of War uses 4 bytes, where as Impossible Creatures uses only 1 byte.

3. Data Offset -
4. Compressed Size -
5. Decompressed Size -

### Name list
Name list is an Array of ASCII null terminated strings representing names of all files and folders in archive.

## Data Block
Data block is always the same between all version, for more info see [Data block](./Home#data-block).