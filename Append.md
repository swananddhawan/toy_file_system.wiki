#Append

### Algorithm: write (file-descriptor)
1. If invalid file-descriptor:
	1. return -1

2. get [file table] entry from [UFDT] using file descriptor
3. if file does not have write permissions:
	1. print error message
	2. return -1

4. Enter data into buffer
5. get [inode] table entry from [file table]
6. if error in appending data into [inode]:
	1. print error message
	2. return -1

7. Change the last_accessed, last_modified, inode_modified time for inode to current time
8. return no-of-bytes-written

[inode]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[file table]: https://github.com/swananddhawan/toy_file_system/wiki/File_Table
[UFDT table]: https://github.com/swananddhawan/toy_file_system/wiki/UFDT
