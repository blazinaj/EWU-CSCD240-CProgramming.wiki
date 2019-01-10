# Continued UNIX commands
## Links
### Hard Links
- Points to the same block of memory
- Only when the number of hard links goes to zero does it get completely removed
- The number of hard links for any created directory is 2.
- Automatically 2 entries in every directory
1) `.` - which points to itself
2) `..` - which points to it's parent

- **Thus any directory has 2+n number of hard links**  

### Soft Links (Symbolic Links)
- `ls -l` for a soft link will always show **1** link

***

## `rmdir [directoryName]`
- removes the directory

***

## `rm [options] <filename>`
- remove (or delete) the file called <filename>
### Some more `rm` uses
- `rm *` - removes all file in the current directory (not folders)
- `rm *.jpg` - removes every .jpg file in the current directory.
- `rm -i <filename>` - will ask the user to confirm the deletion

### `rm` helpful tips
- Be careful since you cannot get files back
- It is good practice to make an alias with the confirmation check
- `alias rm="rm -i"`

***

## `alias`
- creates a new alias for the command
- an alias is active as long as the terminal is open
- example: `alias dir="ls -l"` to mimic the windows command


