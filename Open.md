#Open

###Algorithm: openFile (path, mode)

1. If incorrect path:
	1. print appropriate error message
	2. return -1

2. get [inode] number from directory name
3. if [inode] already present in [file table]: //File is already opened
	1. print appropriate error message
	2. return -1

4. If invalid mode specified:
	1. print appropriate error message
	2. return -1

5. Make entry in [file table] with respective [inode] number and mode specified

6. If [UFDT] is full:
	1. print no free space available
	2. return -1

7. Add [file table] entry into [UFDT] and get file-descriptor
8. Return file-descriptor


[inode]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[file table]: https://github.com/swananddhawan/toy_file_system/wiki/File_Table
[UFDT]: https://github.com/swananddhawan/toy_file_system/wiki/UFDT
