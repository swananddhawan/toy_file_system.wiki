#ialloc

###Algorithm : ialloc

1. while (not done)
	1. if ([inode] list in [super block] is Empty)
		1. get the last remembered [inode]
		2. fill the [inode] list
		3. if (no free [inode] found on disk)
			1. return -1
		4. set remember [inode] for next free [inode] search

	2. get [inode] number from [super block]

	3. initialize the [inode]    //inode becomes free or is free
	4. decrement the number of free [inodes] in [super block]
	5. return [inode]


[inodes]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[inode]: https://github.com/swananddhawan/toy_file_system/wiki/Inode
[super block]: https://github.com/swananddhawan/toy_file_system/wiki/Superblock
