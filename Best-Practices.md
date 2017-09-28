This is the page where we list "best practices" used when developing.


### Pushing changes that are associated with a filed issue


    git checkout master  
    git pull  
    git checkout -b NN_description-of-issue (where NN is the issue number)  
    make changes to fix issue
    run tests 
    commit changes to local branch
    git push origin <branch name>  
    Switch to GitHub, create pull request  
    assign pull request to yourself  
    assign reviewer (if significant)  

After the reviewer has approved the changes

    Select Squash and Merge and click the button to do so. 
    This will popup another confirmation page with a Confirm squash and merge button and once that is done you can Delete branch when prompted.
    Finally go and close the issue.
    git checkout master
    git pull
    (optionally go and delete the local branch or if you'd like keep it around in case you want to go back to it)


In case there is an update for the pull request...

    make changes in your local branch
    run tests
    git commit -am "blah"  
    git checkout master  
    git pull  
    git checkout <branch>  
    git merge master  
    (fix things)  
    run tests  
    git push origin <branch>  

