# git

## Configuration

Configure user information for all local repositories.

### Tooling

```bash

# Sets the name you want attached to your commit transactions
$ git config --global user.name "[name]"

# Sets the email you want attached to your commit transactions
$ git config --global user.email "[email address]"

# Enables helpful colorization of command line output
$ git config --global color.ui auto
```

### Aliases

```bash

$ git config --global alias.s "status -s"

$ git config --global alias.ll "log --oneline --decorate"

```

### Editor

```bash
$ git config --global core.editor /usr/bin/vim
```

## Undo last commit

```bash
$ git reset --soft HEAD~1
```

References:
 - http://stackoverflow.com/questions/927358/undo-the-last-git-commit


## Change an incorrect commit message

If you have committed with an incorrect commit message:

```bash
$ git commit -m "Added a heler function to FT"
```

You can *amend* the message with this:

```bash
$ git commit --amend -m "Added a helper function to FT"
```

(via http://stackoverflow.com/questions/179123/edit-an-incorrect-commit-message-in-git)

## Remote

## Track a remote branch

```bash

$ git branch -u origin/develop
Branch develop set up to track remote branch develop from origin.

```

http://stackoverflow.com/questions/520650/make-an-existing-git-branch-track-a-remote-branch

## Branching and merging


### Create a new (feature) branch

sources:

 - http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging

Create a new branch:

	$ git checkout -b backbonejs


### Switch branch

	$ git checkout master
	Switched to branch 'master'

### Where I am?

	$ git branch
	  backbonejs
	* master


## Info

```bash

$ git log --oneline --decorate

```
