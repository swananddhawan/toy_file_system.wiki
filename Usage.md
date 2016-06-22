#Usage

Following are the commands you can use in the interface provided by our file system:

Command | Parameter(s) | Short Description | Return Value
------- | --------- | ----------------- | -------------
lfs       | - | List existing file system images present in current working directory | If error, an appropriate message 
new     | - | Create new file system | -
[mount]   | `file-system-image` | Mount(load) `file-system-image` in main memory | If error, an appropriate message
[create]  | `file-name` | Create new file, named `file-name` | Unique file descriptor for created file
[write]   | `file-descriptor` | Write to the file pointed by `file-descriptor` | If success, then number of bytes written, else error message
[read]    | `file-descriptor`, `n-bytes` | Read `n-bytes` from the file pointed by `file-descriptor` | If success, then number of bytes read, else error message
[append]  | `file-descriptor` | Append to the file pointed by `file-descriptor` | If success, then number of bytes written, else error message
[open]    | `file-name`, `mode` | Open the `file-name` in `mode` mode | Unique file descriptor for opened file
[close]   | `file-descriptor` | Close the file pointed by `file-descriptor` | Success/Error message
[mkdir]   | `directory-name` | Creates new directory in current working directory | If error, an appropriate message
cd      | `path` | Changes the current working directory to `path` | If error, an appropriate message
stat    | `file-name` | Display stats of `file-name` | If error, an appropriate message
[cat]     | `file-name` | Display contents of `file-name` | If error, an appropriate message
copy    | `file-descriptor`, `destination-file-name` | Copy file pointed by `file-descriptor` to `destination-file-name` | If error, an appropriate message
rename  | `old-file-name`, `new-file-name` | Rename `old-file-name` to `new-file-name` | If error, an appropriate message
ls      | flags | List the entries in current directory according to flags specified | If error, an appropriate message
pwd     | -  | Print name of current/present working directory | If error, an appropriate message
rm      | `file-name` | Delete `file-name` permanently | If error, an appropriate message
clear     | - | Clear screen | -
q       | - | Exit the file system interface. Save the file system if it is new. | -


[mount]: https://github.com/swananddhawan/toy_file_system/wiki/Mount
[create]: https://github.com/swananddhawan/toy_file_system/wiki/Create
[write]:  https://github.com/swananddhawan/toy_file_system/wiki/Write
[read]:  https://github.com/swananddhawan/toy_file_system/wiki/Read
[append]: https://github.com/swananddhawan/toy_file_system/wiki/Append
[open]: https://github.com/swananddhawan/toy_file_system/wiki/Open
[close]: https://github.com/swananddhawan/toy_file_system/wiki/Close 
[mkdir]:  https://github.com/swananddhawan/toy_file_system/wiki/Mkdir
[cat]:  https://github.com/swananddhawan/toy_file_system/wiki/Cat
