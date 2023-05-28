# Navigation
# Getting Information
Show my username: 
`$ whoami`<br>
Show my user ID and group ID: 
`$ id` <br>
Show running processes: 
`$ ps` <br>
Show resource usage:
`$ top` <br>
Show today's date:
`$ date` <br>
Show environment variables:
`$ Env` <br>
Show present working directory:
`$ pwd` <br>
Display only the time of the current date:
`$ date "+%T"` <br>


# Files
Print file contents:
`$ cat filename.txt` <br>
Count rows, words and characters in file: <br>
* Output like: 4  4  24  testfile.txt (number of lines, number of words, number of caracters) <br> *
`$ wc testfile.txt` <br>
Count only rows/lines in file:
`$ wc -l testfile.txt` <br>
Count only words in file:
`$ wc -w testfile.txt` <br>
Display last 10 lines of file _error.txt_ 
`$ tail error.txt` <br>
Copy a file:
`$ cp filename.txt filenameofcopy.txt` <br>
Move a file (if it already exists in the directory it will be overwritten!) 
`$ mv error.txt /directoryname` <br>

# Directories
List all files and directorys in current directory:
`$ ls -l` <br>
List files in directory in a **ascending order** of their access date/time:
`$ ls -ltr /directoryname` <br>
Count files in current directory:
`$ ls | wc -l` <br>



#Search, find and filter files
Find all files with ending _.txt_ in a a specific directory (e.g. /etc)
`$ find /directoryname -name '*.txt'`


# Scripts
Make a script executable for all usertypes (fileowner, group owner, others): 
`$ chmod +x testscript.sh` <br>
Take away executable rights from group owner:
`$ chmod g-x testscript.sh` <br>
Grand user read and wirte permissions:
`$ chmod u+r+w testscript.sh` <br>
Execute a script in current directory ( the dot '.' references the current directory):
`$ ./testscript.sh` <br>

# Cron