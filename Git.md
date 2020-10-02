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

## What is git for?

1. It's a common place for storing shared code.

2. It automatically merges differences between edited code copies.

3. Let's you branch independent copies of a repository.

## Branches

## Working with Git Branches

A **branch** is like a parallel universe copy of a directory.

To checkout an existing branch

    git checkout feature/fooooo

To checkout and create a new branch at the same time:

    git checkout -b feature/fooooo

To checkout a repository for the first time

    git clone https:///fooooooo

To see the branches you have worked with:

    git branch

To see all the remote branches

    git branch -r