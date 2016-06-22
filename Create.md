#Create

###Algorithm: Create (File-Name, Permission)
1. assign a free [inode] by [ialloc]
2. create new directory entry in parent directory
3. allocate file table entry for [inode] and initialize count field in [File Table]
4. if [UFDT] == Full:
5. 	print error-message
6. 	return -1
7. return `file-descriptor`

**Output:**
- If Success: a unique **non-negative integer** referred as `file-descriptor`
- If Error/Failure: **-1**

[inode]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[ialloc]: https://github.com/swananddhawan/toy_file_system/wiki/ialloc
[File Table]: https://github.com/swananddhawan/toy_file_system/wiki/File_Table
[UFDT]: https://github.com/swananddhawan/toy_file_system/wiki/UFDT
