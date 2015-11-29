Intro to git-flow:  [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)

Github and git-flow:  [http://datasift.github.io/gitflow/IntroducingGitFlow.html](http://datasift.github.io/gitflow/IntroducingGitFlow.html)

Installation
============

Mac Installation
----------------

    brew install git-flow


### Using git-flow

#### Cleanup before using:

    > git status     # make sure everything is checked in
    ...
    > git stash      # stash your changes...  to revert, use:  > git stash pop
    ...
    > git checkout develop    # start in your dev branch

####  Initialize repo (done once)

    > git init       # choose all default options by pressing enter/return

####  Creating a new branch to work on

    > git pull origin develop       # sync changes
    > git flow feature start feature_name    # creates a local branch named:  feature/feature_name

####  Push to github

    > git push -u origin feature/feature_name   # creates a branch called 'feature/feature_name' on github

#### Create a pull request on github:
https://help.github.com/articles/creating-a-pull-request/

#### Finalizing a feature branch:

##### 1. Remove the feature branch on github
https://help.github.com/articles/deleting-unused-branches/

##### 2. Remove the local feature branch:

     > git checkout develop 
     > git pull origin develop              # pulls new changes from pull request to local develop branch
     > git branch -D feature/feature_name   # deletes local branch