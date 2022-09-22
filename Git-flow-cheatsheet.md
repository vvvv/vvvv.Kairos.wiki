# Git flow initialization

`git flow init`

Start using git-flow by initializing it inside an existing git repository.

This only needs to be run once per repo when you clone it.

You'll have to answer a few questions regarding the naming conventions for your branches.
It's recommended to use the default values. 

# Start a new feature

`git flow feature start MYFEATURE`

This action creates a new feature branch based on 'develop' and switches to it.

# Finish up a feature

`git flow feature finish MYFEATURE`

Finish the development of a feature. This action performs the following:

* Merges MYFEATURE into 'develop'
* Removes the feature branch
* Switches back to 'develop' branch

# Publish a feature

`git flow feature publish MYFEATURE`

Are you developing a feature in collaboration?

Publish a feature to the remote server so it can be used by other users. 

# Getting a published feature

`git flow feature pull origin MYFEATURE`

Get a feature published by another user. 

You can track a feature on origin by using:

`git flow feature track MYFEATURE`


Source [here](https://danielkummer.github.io/git-flow-cheatsheet/)