# How to commit to SVN repository using GIT client

# Short guide to use GIT to commit changes to SVN repository

Git is a version control system that has been gaining in popularity recently. There are main reasons for that, above all because it is easier and faster than other similar tools (CVS, SVN, etc).

Also the main difference with other tools is that GIT is a distributed system, that means that changes are tracked mainly locally as well as shared in a central remote repository.   

This page explain how to use GIT to manage changes locally and commit them to the public SVN source repository. 

 

## 1. Clone the project

In GIT lingo, cloning a project is something similar to SVN checkout, in other words it will create a local copy of the remote source repository. 

    git svn clone -T trunk -b branches -t tags https://tcoffee.googlecode.com/svn/<project-name> --username <user-name> 

The above command create in the current directory a folder named `project-name` containing a copy of the remote project including all branches and tags. The `master` will sync with SVN `trunk`. 

## 2. Update your repository

To update your working tree to the latest of the branch you are currently tracking, you would use 
    git svn rebase

This is similar to `svn update`. 

When you run 
    git svn fetch

all branches will be updated, and new branches on the remote will be added. `git svn fetch` fetches the updates with out modifying the local working files (which `git svn rebase` would). `git svn fetch` mimics standard `git fetch` behaviour with an upstream git server.

## 3. Commit changes to SVN repository

If you want to share something with the upstream SVN server, you will have to commit your changes, first locally and then upload to SVN, like the following: 

    git commit -m "enter a message"  <some file(s)>
    git svn dcommit

## 4. Managing branches

The `master` brach will track the SVN `trunk`. To see all the local branches use: 

    git branch

To switch between branches use: 

    git checkout -f <branch-name>

To see the remote SVN branches use the command: 

    git branch -r

Let's thus create a new branch for fixing a bug on the 1.2 branch for example.

{{{ 
git checkout -b fixing-bad-1.2-bug 1.2
}}}

## 5. Tagging

Tagging the local repository 

    git tag -a <the-tag> -m "a message string .. "

Tagging the remote SVN repo 

    git svn tag <tag label> -m "just a comment"

## 6. Undo a commit (without losing changes)

Undo a commit and redo
    $ git commit ...
    $ git reset --soft HEAD^      (1)
    $ edit                        (2)
    $ git add ....                (3)
    $ git commit -c ORIG_HEAD     (4)

This is most often done when you remembered what you just committed is incomplete, or you misspelled your commit message, or both. Leaves working tree as it was before "reset".

Make corrections to working tree files.

Stage changes for commit.

"reset" copies the old head to .git/ORIG_HEAD; redo the commit by starting with its log message. If you do not need to edit the message further, you can give -C option instead.


## 7. Revert (undo) a single file to previous version

    # revert the changes to fileB by checking out the parent version
    git checkout HEAD^ -- fileB
    
    # make an amended commit
    git commit --amend
    

## 8. Stashing

While you are in the middle of working on something complicated, you find an unrelated but obvious and trivial bug. You would like to fix it before continuing. You can use git stash to save the current state of your work, and after fixing the bug (or, optionally after doing so on a different branch and then coming back), unstash the work-in-progress changes.

    $ git stash save "work in progress for foo feature"

This command will save your changes away to the stash, and reset your working tree and the index to match the tip of your current branch. Then you can make your fix as usual.

    ... edit and test ...
    $ git commit -a -m "blorpl: typofix"

After that, you can go back to what you were working on with git stash apply:

    $ git stash apply

More [## 9. Pushing changes to a new SVN branch

If you created your local branch before the subersion branch existed and you now want to push your local branch into a subversion branch, you can do the following:

Create the svn branch from the revision that you created your local branch
a76fd42b69467ac5eb2455052539b1d6
Fetch the new svn branch so that your git repo knows about it
        $ git svn fetch
The svn branch should now be added as a remote in your git repo
        $ git branch -a
        * feature1
          master
          remotes/feature1
At this point your remote will still be trunk. You need to 'point' your local branch to the new remote branch. You can do this by rebasing your local branch from the remote branch:
        $ git rebase remotes/feature1
Now that your local branch refer to your remote branch, you can commit your changes onto it. First do a dry run so you are confident that your changes will go into your remote branch:
        $ git svn dcommit --dry-run
        Commiting to http://svn-repo/my_app/branches/feature1
Now you may commit changes to your remote branch
        $ git svn dcommit
Most how-tos will tell you to branch subversion first and then create a local branch which tracks the remote branch. But I often don't decide ahead of time whether my local branch should track a remote branch. Often I branch locally, and make changes without any intention of pushing to a remote branch. If I later decide to commit my local branch into a remote branch I perform the steps above.


Read more here http://stackoverflow.com/a/9840331/395921

## 10. Reset tracking for master

When merging a remote branch to the master, to be able to `dcommit` the changes to the svn trunk make sure to use the `--no-ff` switch. So for example: 

       git checkout master 
       git merge --no-ff feature2
       git svn dcommit
 
Read more http://stackoverflow.com/a/3469953/395921

## Other resources

- [http://www.vogella.de/articles/Git/article.html Useful and concise GIT tutorial](http://book.git-scm.com/4_stashing.html])
- [How to start using Git in SVN-based organization](http://www.beletsky.net/2011/06/how-to-start-using-git-in-svn-based.html)
- [GIT manual](http://www.kernel.org/pub/software/scm/git/docs/)
- [GIT Magic](http://www-cs-students.stanford.edu/~blynn//gitmagic/)
- [GIT quick intro](http://zgchurch.com/2010/03/01/why-should-i-use-git.html)
- [How track multiple SVN branches in GIT](http://www.jukie.net/~bart/blog/svn-branches-in-git)
- [GIT Crash Course for SVN users](http://git.or.cz/course/svn.html)
- [Develop with GIT on a Google Code project](http://google-opensource.blogspot.com/2008/05/develop-with-git-on-google-code-project.html)
- [A Successful Git Branching Model](http://nvie.com/posts/a-successful-git-branching-model/)
- [Top 10 Git Tutorials for Beginners](http://sixrevisions.com/resources/git-tutorials-beginners/)