A-Using ssh
1-if ~/.ssh/id_rsa exists you are fine otherwise run ssh-keygen
2-copy the public key (~/.ssh/id_rsa.pub)
3-go to account setting (middle icon top right)
4-select ssh key (left panel)

B-Using https
1-go into project
2-get the https url
3-git clone <url>
4-work on your files
5-git status to see files that have been modified or created 
6-git add to prepare ALL files for comit (including the new ones)
7-git commit to commit this set 
8-git checkout -b <branch name> #to create and switch to a new branch. Note that all changes will be commited to this branch only (i.e. this branch inherits everything)
9-git checkout <tcoffee or any existing branch name> #to switch to an existing bra
