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


## Table of Contents (TOC)
Table of contents is located directly after the archive header. TOC is divided to 4 parts: TOC header, Drive definition list, Folder definition list, File definition list and name list. 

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

### Folders definition

| Start | Stop | Size  | Type              | Name         |
| ----- | ---- | ----- | ----------------- | ------------ |
| 0     | 3    | 4     | UInt-32           | Name offset  |
| 4     | 5    | 2     | UInt-16           | First folder |
| 5     | 6    | 2     | UInt-16           | Last folder  |
| 7     | 8    | 2     | UInt-16           | First file   |
| 8     | 9    | 2     | UInt-16           | Last file    |

### File definition

| Start | Stop | Size  | Type              | Name              |
| ----- | ---- | ----- | ----------------- | ----------------- |
| 0     | 3    | 4     | UInt-32           | Name offset       |
| 0     | 3    | 4     | UInt-32           | Storage Flag      |
| 0     | 3    | 4     | UInt-32           | Data Offset       |
| 0     | 3    | 4     | UInt-32           | Compressed Size   |
| 0     | 3    | 4     | UInt-32           | Decompressed Size |

### Name list
Name list is positioned after file definition list and is a list of C strings names of all files and folders in archive. 

## Data Block