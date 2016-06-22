#Close

###Algorithm: closeFile (file-descriptor)
1. If invalid file-descriptor:
	1. return -1

2. get [file table] entry from [UFDT] using file descriptor

3. Remove corresponding [file table] entry from [file table]
4. Mark the file-descriptor as available/free in [UFDT]

[UFDT]: https://github.com/swananddhawan/toy_file_system/wiki/UFDT
[file table]: https://github.com/swananddhawan/toy_file_system/wiki/File_Table
