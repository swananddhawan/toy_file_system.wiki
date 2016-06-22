#Mkdir

###Algorithm: mkDir (directory-name)
1. get free [inode] by [ialloc]
2. make it's entry in [DILB] as of type Directory
3. assign parent directory, name in [inode]
4. insert `.` and `..` entries in new directory

[inode]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[DILB]: https://github.com/swananddhawan/toy_file_system/wiki/DILB
[ialloc]: https://github.com/swananddhawan/toy_file_system/wiki/ialloc
