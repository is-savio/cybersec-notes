#input and output buffers
--they are spaces in ram and I/O hardware that  fasten the I/O processes.

stdout
-- the output of a program stored here
--has file descriptor 1(file descriptors are numbers assigned to specific resources for a program)
![alt text](image-3.png)

*stdin*
--file descriptor 1
-- uses <  for redirection(as in cat < peanut.txt where the contents of peanut is connected to the stdin)


stderr
-- the diagonsitics of a program stored here
-- uses 2> symbol to redirect the diagonistics to a file
-- the symbol 2>&1 means that let the stderr stream be redirected to the location of stdout (&1)   [a common shortcut for this is &> which combines both sterr and stdout destination to the argument file of this symbol]
-- /dev/null a garbage place where we can dump(redirect) expected and unwanted errors


info: a commmand checks both arguments and stdin
       ---when u dont pass a file argument to a command like grep it then moves onto its stdin and if 
       you do pass a file argument stdin is ignored.


pipe and tee
--pipe operator | connects the stdout of the left command to the stdin of right command
--tee command is used to copy the contents received to a file as well as send it to stdout stream for the next command
-- tee can be used to save inteermediate data between the pipeline processes to a file.


env variables
-- name and value pair that exits for a current bash session
-- it can contain important info and credentials regarding a session.
![alt text](image-4.png)  
export keyword ensures that parent env variables are passed onto children process also.

-for future/new login sessions to get ur old env variables save it in ~/.bashrc