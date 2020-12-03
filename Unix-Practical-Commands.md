# Terminal

1. Change terminal or font size : crtl +
2. Up and down arrow to show previous commands
3. crtl +a => move the cursor to the start of the line
   crtl +e => move the cursor to end of the line
4. TAB -> complete the command or filename
5. TAB+TAB -> when tab doesn't complete, show list of possible matches
6. To run multiple commands separate them by semicolon(;)
    for example: echo -n "Hi"; echo "there"


# Kernel

Kernel is the core of OS, allocates memory and time to the programs
Shell is the outer layer of OS, interacts with user, sends request to kernel

To know you login shell, echo $SHELL
To know your shell,  echo $0

Unix manual pages, use man command 
  man -k <keyword> => searches all command having this keyword


# File System

* pwd => current working directory
* ls -a
     .     -> current directory
     ..    -> parent directory
     .filename -> config file
   drwx ......... => starts with d means directory

* ls -h => human  readable file sizes


