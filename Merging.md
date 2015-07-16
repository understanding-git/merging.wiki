## Table of Contents

* [Abstract](#abstract)
* [Setup](#setup)
* [Getting down to business](#getting-down-to-business)
* [Questions](#questions)

## Abstract

[Jump to Table of Contents](#table-of-contents).

We register the account *understanding-git* on GitHub and create a repository where we emulate a real workflow in which changes are made on separate branches and are then merged into a branch we call `devel` on which changes would be tested before they were to be merged into `master` for the next release of the emulated project.

## Setup

[Jump to Table of Contents](#table-of-contents).

We temporarily move our SSH-files and create new ones specific to the GitHub-user we have made for ourselves.

```bash
mv ~/.ssh/ ~/.ssh_
mkdir ~/.ssh/
chmod 700 ~/.ssh/
(echo;echo) | ssh-keygen -C nobody@localhost -t ED25519 -f ~/.ssh/id_nobody
cat >> ~/.ssh/config <<EOF
Host github.com
  IdentityFile ~/.ssh/id_nobody
EOF
cat ~/.ssh/id_nobody.pub
```

We copy-paste the public key into GitHub SSH keys and save. Next we set environment variables to override author and committer (otherwise specified by `~/.gitconfig`).

```bash
export GIT_AUTHOR_NAME="Understanding Git"
export GIT_AUTHOR_EMAIL=nobody@localhost
export GIT_COMMITTER_NAME="Understanding Git"
export GIT_COMMITTER_EMAIL=nobody@localhost
```

We create an empty repository on GitHub under the created user, calling the repository *merging*.

## Getting down to business

[Jump to Table of Contents](#table-of-contents).

```bash
mkdir -p ~/tmp/merging/
cd ~/tmp/merging/
git init .
git remote add origin git@github.com:understanding-git/merging.git
echo Tomato > fruits_and_vegetables.txt
git add .
git commit -m "Initial list of fruits and vegetables."
git tag -m 0.1.0 0.1.0
git log
git describe
```

We create a few branches.

```bash
git branch devel
git branch to-be-merged-1
git branch to-be-merged-2
```

Make edits on branch `to-be-merged-1`.

```bash
git checkout to-be-merged-1
echo Pear >> fruits_and_vegetables.txt 
git add .
git commit -m "Add pear to list of fruits and vegetables."
echo Strawberry >> fruits_and_vegetables.txt 
git add .
git commit -m "Add strawberry to list of fruits and vegetables."
```

Make edits on branch `to-be-merged-2`.

```bash
git checkout to-be-merged-2
echo Banana >> fruits_and_vegetables.txt 
git add .
git commit -m "Add banana to list of fruits and vegetables."
```

Merge these into `devel`.

```
git checkout devel
git merge to-be-merged-1
git merge to-be-merged-2
cat fruits_and_vegetables.txt 
egrep '^[^<=>]' fruits_and_vegetables.txt > keep
mv keep fruits_and_vegetables.txt 
cat fruits_and_vegetables.txt 
git add .
git commit
```

Make a change on `devel`. This change shall not be merged into `master`.

```bash
echo Cucumber >> fruits_and_vegetables.txt 
git add .
git commit -m "Add cucumber to list of fruits and vegetables."
```

Merge `to-be-merged-1` and `to-be-merged-2` into `master` and then tag a new release.

```bash
git checkout master
git merge to-be-merged-1 
git merge to-be-merged-2
egrep '^[^<=>]' fruits_and_vegetables.txt > keep
mv keep fruits_and_vegetables.txt
git add .
git commit
git tag -m 0.2.0 0.2.0
```

Merge `master` into `devel` to get the new release tag into the graph of that branch.

```bash
git checkout devel 
git merge master
cat fruits_and_vegetables.txt 
egrep '^[^<=>]' fruits_and_vegetables.txt > keep
mv keep fruits_and_vegetables.txt
git add .
git commit
```

Delete merged branches which we no longer need, then check what is not merged.

```bash
git branch --merged master
git branch -d to-be-merged-1 
git branch -d to-be-merged-2
git branch --no-merged master
```

Push `master` and `devel` to GitHub.

```bash
git checkout master
git push -u origin master
git checkout devel
git push --set-upstream origin devel
git push --tags
mv ~/.ssh/ ~/.ssh_nobody
mv ~/.ssh_/ ~/.ssh
```

## Questions

[Jump to Table of Contents](#table-of-contents).

1. On branch `devel`, how can we see all differences to `master` *except* merge-commits of commits which have also been merged into `master`?