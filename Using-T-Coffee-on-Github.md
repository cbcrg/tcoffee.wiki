### Configure SSH 

* If `~/.ssh/id_rsa` exists you are fine otherwise you have to create a SSH key by using ``ssh-keygen``
* Copy the public key file content ``~/.ssh/id_rsa.pub``
* Go to your [Github account SSH setting page](https://github.com/settings/ssh) 
* Click the "Add SSH key" button, copy the copied key and save it. 
 
### Clone the T-Coffee repository 

Cloning a repository is the operation of creating a working copy of the remote repository on your computer. 

* Move in the folder where you want to create your T-Coffee working project 
* Enter the following command:




    git clone git@github.com:cbcrg/tcoffee.git [target directory]

Replace ``[target directory]`` with the folder name you want to be created, by default ``tcoffee`` is used. 

### Check you changes 

In order the files to checked or added use the following command in the project root (or any subfolder): 

    git status