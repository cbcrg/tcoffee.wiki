# Quick reference to most important SVN commands.

# Introduction

Here you can find a short tutorial of the most important SVN commands to work with T-Coffee sources. 

Please note that this source repository contains multiple projects that belongs to the T-Coffee *family*. 

This guide assumes that you want to work with a single project at time and the showed command will operate on a single project independently from all the others.

More about the project structure [[Svn Top Level Structure|here]].


*This is not a Subversion manual. You can find a complete reference manual [here](http://svnbook.red-bean.com/) OR an handy cheat sheet [here](http://www.addedbytes.com/cheat-sheets/subversion-cheat-sheet/).* 

## Prerequisites

All commands require that you:

- Have the `svn` tool installed on your local machine. You can download [here](http://subversion.apache.org/packages.html) - OR - ask (gently) to your sys admin.

And require that (except for the *Anonymous Check-out*): 

- Have a Google account
- Have been granted at least with *committer* role by the project *owner*
- Have a Google Code password. You can obtain your [here](https://code.google.com/hosting/settings)


## Project check-out

Use the following command to download a work copy of a project.  

    svn co https://tcoffee.googlecode.com/svn/<project-name>/trunk/ <your-local-folder> --username <your-google-user-name>


When asked enter your Google code [password](https://code.google.com/hosting/settings). 

Note that the protocol used is `HTTPS` (not `http`).

For example: 

    svn co https://tcoffee.googlecode.com/svn/tcoffee/trunk/ tcoffee --username cedric.notredame


## Anonymous Check out

Use this command if you don't have a Google account or you want just watch a project without committing any changes. 


    svn co http://tcoffee.googlecode.com/svn/<project-name>/trunk/ <your-local-folder> 

Note that in this case the protocol used is `HTTP` (not `https`)

## Commit changes

To upload ALL your changes to the repository use the following command:  

    svn commit -m "your comment" <local-project-root>

If you want to commit only a single resource or sub-folder replace `local-project-root` with that resource/sub-folder.


## Project update

To update your local copy with ALL latest changes in the repository use the following command: 

    svn up <local-project-root>

To update only a single resource or a sub-folder replace `local-project-root` with that resource/sub-folder.
 

Obviously you can update a project if you have already checked it out.


## Import a new project

Use this command the first time to uplod a new project into the repository. 


    svn import <local-project-root> https://tcoffee.googlecode.com/svn/<project-name>/trunk/ -m "your-comments"  --username <your-account>

## Tagging a project

A tag is just a “snapshot” - or a copy -  of a project at a specific time. Each repository revision is exactly that—a snapshot of the filesystem after each commit.

To tag a project -  by convention - copy a the project under the `tags` folder:  

    svn copy https://tcoffee.googlecode.com/svn/<project-name>/trunk https://tcoffee.googlecode.com/svn/<project-name>/tags/<tag-label> --username <your-account> -m "your-comment" 