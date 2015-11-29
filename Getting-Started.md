Mac
===

# Mac

## Homebrew

Intertwine uses [homebrew](http://brew.sh).

## Python

Intertwine uses Python3.

    brew install python3

## Git

    > brew install git

    > git config --global user.name "Your Name"
   
    > git config --global user.email your.name@intertwine.io

## Git flow

    See:  https://github.com/IntertwineIO/platform/wiki/Git-flow


## Setting up the repository

    > mkdir -p ~/repos/intertwine

    > cd ~/repos/intertwine
  
    > git clone git@github.com:IntertwineIO/platform.git platform

    > cd platform

    > git flow init

We develop on `feature` branches, integrate features on `develop` branch and release on `master`.

## Setting up virtual environment for python

    > python3 -m venv venv3

    > source ./venv3/bin/activate

    > pip install -r requirements.txt
