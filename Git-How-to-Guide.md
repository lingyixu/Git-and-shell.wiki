This page contains useful git commands that we frequently will use.


## 
## (1) Basic Workflow

* git status: check the status of repository. Could see untracked files and use add command to save it

* git diff: show all the changes in repository

    git diff + directory: show the changes to the files in some directory

    git diff + filename:  compare the current file to that is last saved

    git diff -r HEAD: compare to the most recent commits

    git diff -r HEAD + path: compare to a single file or directory

* git add + filename: add a file to the staging area

* nano + filename: open the file for editing, or create it if it doesn't already exist

	    operation:

	    Ctrl-K: delete a line

	    Ctrl-U: un-delete a line

	    Ctrl-O: save the file

	    Ctrl-X: exit the editor

* git commit: save the changes in the staging area

    git commit -m + message: save and add a single-line message

    git commit --amend - m + message: change the message

* git log: view the log of the project's history. Log entries are shown most recent first

    git log + path: inspect only the changes to particular files or directories

	    exit: q


## 
## (2) Repository

* git show + the first few characters of the commit's hash: view the details of a specific commit

    git show HEAD:  show the most recent commit

    git show HEAD~n: show the n-th commit before the most recent one

* git annotate + file: show who made the last change to each line of a file and when

* git diff ID1..ID2: show the changes between two commits

	    e.g. git diff HEAD~1..HEAD~3: show the differences between the state of the repository one commit in the past and its state three commits in the past

* .gitignore: use repository/file name and wildcards to specify the files you don't want Git to save

* git clean -n: show a list of files that are in the repository, but whose history Git is not currently tracking. Only works on untracked files

    git clean -f: delete files above

* ls: list the files in directory

* git config --list --system/global/local: see default settings. system>global>local

    git config --global + name + value: change the user name and email for all projects on a particular computer


## 
## (3) Undo

* git add + filename: stage a single file

* git reset HEAD + filename: unstage files that are previously staged

    git reset HEAD + directory name: unstage any files from the directory

    git reset: unstage everything

* git checkout -- + filename: undo changes to unstaged files since the last commit

	    chain the above two command: undo changes to staged files

    git checkout + hash (6 digits) + filename: restore an old version of file, where hash value could be found via 'git log'

    git checkout -- + directory name: restore all files in the directory to their previous state

    git checkout -- .: revert all files in the current directory (the current directory is referred to as .)

* git log -n + filename: show the last n commits involving the given file

* cat + filename: display the updated contents of the file


## 
## (4) Working with Branches

* git branch: list all of the branches in a repository. The branch we are currently in will be shown with a * beside its name

* git diff revision-1..revision-2: show the difference between two versions of a repository

    git diff branch-1..branch-2: show the difference between two branches

* git checkout + branch:  switch to that branch

* git rm + filename: remove the file and stage the removal of that file with 'git ads'

* git checkout -b + branch: create a branch and switch to it. The contents of the new branch are initially identical to the contents of the original

* git merge branch1 branch2: merge changes in branch1 (source branch) into branch2 (destination branch)


## 
## (5) Collaborating

* git init + project name: create a repository for a new project. Avoid creating one Git repository inside another

    git init + path: turn an existing project into a Git repository

* git clone + URL/path + new name: clone an existing repository

* git remote: list the names of a repository's remotes

    git remote -v: show more information about the remote's URLs

    git remote add + remote name + URL/path: add more remotes when cloning a repository

    git remote rm + remote name: remove existing remote

* git pull + remote branch: pull changes (get everything in this branch)

	    If we have unsaved work in my current branch, Git stops me from switching branches and from pulling in changes from a remote repository. I should either commit local changes or revert them, and then try to pull again. To revert, use 'git checkout -- .'

* git push + remote name + branch name: push the changes in the local branch into a branch with the same name in remote repository
