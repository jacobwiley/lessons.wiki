## These are the Git commands you will use everyday

To see what needs to happen next:

    git status

To make git aware of new files:

    git add "path/to/file"

To prime up your files before a push:

    git commit -am "This is my message"

To pull down any changes on the remote copy:

    git pull

To push my change back up to the remote copy:

    git push

I like to combine the last 3 commands into 1 line:

    git commit -am "This is my message" && git pull && git push

## What is git for?

1. It's a common place for storing shared code.

2. It automatically merges differences between edited code copies.

3. Let's you branch independent copies of a repository.

## Working with Git Branches

A **branch** is like a parallel universe copy of a directory.

To checkout an existing branch:

    git checkout feature/fooooo

To create a new branch and checkout that branch at the same time:

    git checkout -b feature/fooooo

To checkout a repository for the first time

    git clone https://github.com/jacobwiley/lessons.git

To see the branches you have worked with locally:

    git branch

To see all the remote branches:

    git branch -r


## Advanced Git Commands

### Merging

To merge branch **feature/beta** into branch **feature/alpha**:

First, checkout the branch you want to put all the changes into:

    git checkout feature/alpha

Then stuff in all the changes from **feature/beta**

    git merge feature/beta

**feature/alpha** will now include all the changes from **feature/beta**.  **feature/beta** will be unchanged.  
