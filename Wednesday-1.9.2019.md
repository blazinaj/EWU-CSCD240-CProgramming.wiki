# More Unix Commmands

## cp (copy) - `cp filesource filedestination`
2 cases:
1) If fildestination exists then it will be overrwritten by sourcefile
2) If it doesn't exist then it will just copy it into a new file  
example: `cp program.c ../backup/myprog.c`

If the destination is a directory instead of file then you can copy multiple files at once.  
example:  
`cp *.c destinationDirectory`   
`cp *.mp3 ~/Music/`

### To Copy Directory use `-r` option
- `-r` means "recursively"
example:  
`cp dir1 -r dir2`