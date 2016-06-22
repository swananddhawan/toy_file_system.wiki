#Mount

This command loads the [file system image] provided as a paramter to the command in the main memory.

###Tasks done in mount function:
1. Open image in read mode
2. Read following contents from the image in memory:
    1. [Superblock]
    2. [DILB]
3. Initialize [File Table]
4. Initialize [UArea]

Note: You can mount one file system at a time.

[file system image]: https://github.com/swananddhawan/toy_file_system/wiki/File_System_Image
[Superblock]: https://github.com/swananddhawan/toy_file_system/wiki/Superblock
[DILB]: https://github.com/swananddhawan/toy_file_system/wiki/DILB
[File Table]: https://github.com/swananddhawan/toy_file_system/wiki/File_Table
[UArea]: https://github.com/swananddhawan/toy_file_system/wiki/UArea
