# Git flow initialization

Start using git-flow by initializing it inside an existing git repository:

`git flow init`

This only needs to be run once per repo when you clone it.

You'll have to answer a few questions regarding the naming conventions for your branches.
It's recommended to use the default values. 

# Start a new feature

This action creates a new feature branch based on 'develop' and switches to it.

`git flow feature start MYFEATURE`

# Finish up a feature

Finish the development of a feature. This action performs the following:

* Merges MYFEATURE into 'develop'
* Removes the feature branch
* Switches back to 'develop' branch

`git flow feature finish MYFEATURE`

# Publish a feature

Are you developing a feature in collaboration?

Publish a feature to the remote server so it can be used by other users. 

`git flow feature publish MYFEATURE`

# Getting a published feature

Get a feature published by another user. 

`git flow feature pull origin MYFEATURE`

You can track a feature on origin by using

`git flow feature track MYFEATURE`