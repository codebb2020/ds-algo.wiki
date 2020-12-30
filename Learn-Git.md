Git:
  - A version control system
  - Tracks all history of changes

Git is tool to keep track of history of changes to the files/folders.

Github is the public repository of projects.

Git command line:
  - git clone <url> <directory>
  - git add -> track your files and changes in git
  - git commit -> save your files in git
  - git push -> upload git commits to remote repo, like Github
  - git pull -> pull updated files from 
  - git status -> lists all tracked/untracked/modified files/folders

SSH Key:

 For the Github and local repo to push the files, we need valid ssh keys.
Generate keys locally using the command:
   ssh-keygen -t rsa -b 4096 -C "<email>"

Commands:
  git push origin master:
 
      - origin => location of git repository
      - master => branch of the repo
