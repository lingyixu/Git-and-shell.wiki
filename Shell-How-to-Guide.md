This page contains useful Shell commands that we frequently will use.


## 
## (1) Manipulating Files and Directories

* pwd: print working directory, show where I am in the file system

* ls: list the contents of the current directory

    ls + filename: show the files in that directory

* absolute path vs relative path: whether starts with a slash

* cd: change directory

* .: the current directory

* ..: the directory above the one I'm currently in

* ~: home directory

* cp: copy, default overwritten

    cp + filename1 + filename2: copy file1 in name file2 in the current directory

    cp+ filenames + existing directory name: copy files listed to the named directory

* mv: move, default overwritten

    mv+ filenames + existing directory name: move files listed to the named directory

    mv + filename1 + filename2: rename the file

	    Warning: if a file named name2 already exists then the new file will overwrite the old one.

    mv + directory1 + directory2: rename the directory

* rm: remove

    rm + filenames

* rmdir + directory: remove a directory (only when it's empty)

* mkdir + directory: create a new directory


## 
## (2) Manipulating Data

* cat + filenames: print the contents of files in order (concatenate)

* less + filename: only display one page at a time

	    spacebar to page down

	    q to quit

    multiple files:

	    :n to move to the next file

	    :p to go back to the previous one

	    :q to quit

* head + filename: look at the first few rows (namely 10)

    head -n + xx: display the first xx lines of the file

	    -n: command-line flag

* tail + filename: print the last 10 rows of the file

    tail -n + xx: print the last xx rows of the file

* tab completion: auto-complete the path

* ls -R: show every file and directory in the current level, then everything in each sub-directory, and so on

    ls -R -F: additionally print a / after the name of every directory and a * after the name of every runable program
man + command: get help for a command

	    N.B. man automatically invokes less.

* cut -f + columns + -d +delimiter: select columns by the predefined delimiter

* ! + number: re-run the nth command in my history

* ! + command name: re-run the most recent use of that command

* history: look at all history commands

* grep + keyword + filenames: print all rows in files that contain the keyword

	    -c: print a count of matching lines rather than the lines themselves

	    -h: do not print the names of files when searching multiple files

	    -i: ignore case

	    -l: print the names of files that contain matches, not the matches

	    -n: print line numbers for matching lines

	    -v: invert the match, i.e., only show lines that don't match


## 
## (3) Combining Tools

* \>: redirection, save the outputs to a new file; must appear at the end of the pipeline

	    e.g. head -n 5 summer.csv > head.csv

* |: pipe symbol, combine commands

	    e.g. head -n 5 summer.csv | tail -n 3

	         cut -f 1 -d , summer.csv | grep -v tooth

* */?/[...]/{...}: wildcards, similar to what we use in NLP

	    e.g. cut -d , -f 1 seasonal/*.csv

* wc + filename: word count, print the number of characters(-c)/words(-w)/lines(-l)

* sort + filename: default ascending alphabetical order

	    -n to sort numerically

	    -r to reverse the order

	    -b to ignore leading blanks

	    -f to be case-sensitive

* uniq: remove adjacent duplicated lines (save memory)

* ctrl+c/^c: stop a running program



## 
## (4) Batch Processing

* set: see environment variables

	    e.g. set | grep + keyword: see the value of the keyword

* echo $X: get the variable X's value

* name=filename: assign the file to the variable (no space)

	    e.g. datasets=seasonal/*.csv

* loop structure: for ...variable... in ...list... ; do ...body... ; done

	    N.B. Body could be a pipeline or multiple commands.


## 
## (5) Creating New Tools

* nano + filename: edit the file

	    Ctrl + K: delete a line

	    Ctrl + U: un-delete a line

	    Ctrl + O: save the file

	    Ctrl + X: exit the editor

* bash + script: execute the command

    bash + script + filenames: execute the commands for multiple files (use @ as file name inside the script)

    bash + script + values: similar to .format() in Python (use $n as variable name inside the script)

