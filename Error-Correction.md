Error correction in .sga files is different between older versions of SGA files (v2 - v4) where entire archive is verified by checksum and newer version where each file is verified separately. 

# Older error correction (V2 - V5)
This method uses two archive header checksums to validate the contents of the archive file checksum and TOC checksum. Both are MD5 hashes of the file data.

## File checksum
File checksum is used to validate entire contents of the file. It starts after archive header and contains entire rest of the file including TOC. 

The hash uses an eigen value of `E01519D6-2DB7-4640-AF54-0A23319C56C3`.

## TOC checksum
TOC checksum is used to validate integrity of only the table of contents. 

The hash uses an eigen value of `DFC9AF62-FC1B-4180-BC27-11CCE87D3EFF`.

# Newer error correction (V7 - ?)
This method applies for each file separately. And you can chose between different error correction options:

- None 
- CRC
- MD5 hash
- SHA 1 hash