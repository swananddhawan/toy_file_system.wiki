#Read

**read (file-descriptor)** internally calls **readFile (file-descriptor, buffer, number-of-bytes-to-read)**

###Algorithm: readFile (file-descriptor, buffer, number-of-bytes-to-read)

1. If invalid file-descriptor:
	1. return -1

2. get [file table] entry from [UFDT] using file descriptor
3. get [inode] number from [file table] entry
4. copy data into buffer from inode
5. Change the last_accessed time for inode to current time
6. return no-of-bytes-read

[inode]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[file table]: https://github.com/swananddhawan/toy_file_system/wiki/File_Table
[UFDT table]: https://github.com/swananddhawan/toy_file_system/wiki/UFDT
