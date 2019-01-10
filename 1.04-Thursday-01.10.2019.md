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
- requires the folder to be empty
- to delete the folder and all the contents with `rm`, use the `-r` option (for recursively)
***

## `rm [options] <filename>`
- remove (or delete) the file called <filename>
### Some more `rm` uses
- `rm *` - removes all file in the current directory (not folders)
- `rm *.jpg` - removes every .jpg file in the current directory.
- `rm -i <filename>` - will ask the user to confirm the deletion
- `rm -r <directoryname> - will remove a directory and all of it's contents

### `rm` helpful tips
- Be careful since you cannot get files back
- It is good practice to make an alias with the confirmation check
- `alias rm="rm -i"`

***

## `alias`
- creates a new alias for the command
- an alias is active as long as the terminal is open
- example: `alias dir="ls -l"` to mimic the windows command

### To globally create alias or run commands
- navigate to home directory
- open `.bashrc` using `nano .bashrc`
- write the `alias` command in the `.bashrc` file
- every time terminal opens it runs through the `.bashrc` file

## `unalias <aliasname>`
- removes the entries from the current user's list of alias `dir`

***

## Exercises (See slides)
1) to copy HW1 from Homeworks to Assignments  
`cp Homeworks/HW1 ~/Desktop/Assignments`

2) copy Lab1 to Documents  
`cp Labs/Lab1 ~/Documents` OR `cp Labs/Lab1 ..`

3) copy Homeworks to Desktop  
`cp -r Homeworks ~/Deskop`  

4) Move Labs to Assignments  
`mv Labs ~/Desktop/Assignments`  
- NOTE: `mv` does not require `-r` option  

5) Remove all files under Homeworks  
`rm Homeworks/*`  

6) Remove all Labs under CSCD240. Will you use `rm` or `rmdir`?  
`rm -r Labs` 

***

## Permissions
### `chmod` command
### Users and Groups

- All accounts are presided over by the super user, or **root** account.
- Each user has absolute control over any files they own  

- First three = **user** permissions
- Second three = **group** permissions
- Third three = **others** permissions

### `chmod <mode> <file>`
- The format of <mode> is a combination of 3 fields
- `chmod ug+rx myFile` == Adds read and execute permissions for the user and the group
- `chmod a-r myFile` == Removes read access for everyone
- `chmod ugo-rwx myFile` == Removes all permissions for everyone 
- `chmod u-r,g+r myFile` == Removes read from user and adds read to group