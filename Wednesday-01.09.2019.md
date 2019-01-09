# More Unix Commmands

***

## cp (copy) - `cp filesource filedestination`
### To copy file

2 cases:
1) If fildestination exists then it will be overrwritten by sourcefile
2) If it doesn't exist then it will just copy it into a new file  
example: `cp program.c ../backup/myprog.c`

### To copy multiple files
If the destination is a directory instead of file then you can copy multiple files at once.  

example:  
`cp *.c destinationDirectory`   
`cp *.mp3 ~/Music/`

### To Copy Directory use `-r` option
- `-r` means "recursively"

example:  
`cp dir1 -r dir2`

Example:

`cp hello.txt ../CSCD240F2017Dir` will copy file from current directory to sibling directory

***
## mv (move)
- mv is automatically recursive for directories
- moves all subdirectories and files by default.
- **if you use mv source gets moved and no longer exists at that location**  

***
## `ls [options] [file]`
- lists directory contents (including subdirectories)
- output: `[type][permissions] [number of hardlinks] [owner] [group] [size] [last modified date] [name]`
### `ls -l` 
- gives detailed information for everything in directory
### `ls -l [file]` 
- gives all information for a particular file or directory

### `ls -al` 
- `-a` option shows hidden files

### A single ls command can be used for multiple files/directories
- `ls -l file1 file2`
- `ls ~ FILE .` == will show all files in home directory, FILE directory, and current directory

### The Total: [number] at the top of the output shows how many blocks of memory
- a block of disk space is either 512 or 1024 bytes

### the very first letter in the permissions 
- `-` == file
- `d` == directory
- `l` == symbolic link
### date is ALWAYS last modification date, there is no creation date!!

***
## links
- soft links are like a shortcut in windows //wiki note: ambiguous definition from instructor. Needs clarification//
- ls -l shows the amount of HARD LINKS
### Soft Links (Symbolic Links)
- `ln -s fileName linkName` **NOTE THE `-s` OPTION!!**
- if the source file is deleted then the soft link is broken
- **works for files and directories**

### Hard Links
- `ln fileName linkName` **NOTE NO `-s` OPTION!**
- One difference between hardlink and softlink, if you delete source file the hardlink still exists
- Source file now at least has count of 2, if you delete source file and there is a hardlink still, that count goes to 1