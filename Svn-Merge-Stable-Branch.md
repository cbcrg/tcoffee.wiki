# How merge to T-Coffee stable branch.

# Introduction

T-Coffee stable sources are kept in a separate SVN brach to avoid that untested features and ongoing developments are released to the public.

The stable branch is the following 

    http://tcoffee.googlecode.com/svn/tcoffee/branches/stable/


## Create a new stable release

A new stable release is created automatically when the build server detected some changes in the stable SVN branch. 

So a common use case to release a new T-Coffee stable version is merge the current SVN `trunk`, containing the latest changes, to the `stable` branch. 

Follow the steps below:

1. Checkout the stable branch on your machine 
    $ svn co http://tcoffee.googlecode.com/svn/tcoffee/branches/stable/ tcoffee_stable

1a) If already have a folder containing the stable branch on your machine make sure the is updated and clean (does not contain pending changes)

    $ svn update 
    $ svn status
 

2) Merge the new features into the local stable folder   
    $ cd tcoffee_stable
    $ svn merge http://tcoffee.googlecode.com/svn/tcoffee/trunk 

If there are conflicts resolve them or postpone to edit later the files. 
 
3) Resolve any pending updates and make review all changes to be committed.  
    $ svn diff

4) **Important!** Updatet the `version_number.version` to the new version number to be used
    $ echo Version_X.YY >  t_coffee/src/version_number.version

5) Commit the changes 
    $ svn commit -m "T-Coffee release xyy ... "


Just wait that the automated build process detect the changes and produce the new stable version. 

To monitor the build process you can check the following url http://palestine:8080/hudson/

At the end the new stable packages are uploaded here http://www.tcoffee.org/Packages/Stable/ 


### Other Links

- [SVN Merge tutorial](http://svnbook.red-bean.com/en/1.5/svn.branchmerge.basicmerging.html)