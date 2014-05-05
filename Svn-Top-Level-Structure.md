# About the SVN projects organization.

### SVN Repository Top level structure

I would suggest the following SVN top level directory structure to host all team's projects. 

    ROOT/
    
      <project name>/
    
         trunk/
            <your favourite sources organization>         
            :
    
         branches/
            :
        
         tags/
            : 
    
             
Where the `ROOT` stands for: 

{{{ 
http://tcoffee.googlecode.com/svn/ 
}}}

In other words place each project (tcoffee, blastR, web server, etc.) in a top level folder under the main SVN root. Each project folder follows the "classic" SVN structures ( `trunk`, `branches`, `tags` ) and finally the `trunk` folder contains the project specific sources. 

In this way we could host each project independently in the same SVN repository.  