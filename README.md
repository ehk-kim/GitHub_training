# GitHub training

## Table of contents
1. [Intro to GitHub](#introduction)
2. [GitHub overview](#github-overview)
3. [Git overview](#git-overview)
4. [Tutorial - forking](#interactive-tutorial---forking)
5. [Tutorial - branching](#interactive-tutorial---branching)
6. [Useful git commands](#useful-git-commands)

## Introduction

GitHub is a very powerful tool that can be used to not only store share code after publication, but also to track and manage changes and even collaboratively code with others. Think of it as a lab notebook for coding projects - you can track every little change that happens to your "experiment", AKA your code.

GitHub is generally managed through Git, which is a "version-control system". Basically, it tracks who makes what changes and provides a way to manage all of these changes no matter who makes them or what is changed.

GitHub provides a great overview of GitHub/Git in [their documentation](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git). I highly recommend looking over these, as they provide a great deal of information and tutorials.

Here, I'm going to provide a brief and interactive overview of GitHub and Git so that you can start documenting your code with this tool.

[Jump to table of contents](#table-of-contents)

## GitHub overview

Let's go through some basics! Go to `github.com/your-user-here` to see your profile.

You'll see the following tabs: `Overview`, `Repositories`, `Projects`, `Packages`, and `Stars`. For this training, we will only focus on `Overview` and `Repositories`.

### Overview
This is where you can see your GitHub profile. It has some basic information about you on the left panel. You can also see your GitHub contributions in the grid. The more green it is, the more you've been working on GitHub. You can see detailed activity in the `Contribution activity` section below.

### Repositories
GitHub repositories (repos) are like project folders. Think of the project folders you create on the SCC; this is the same thing. You can navigate within each repo just like you would a folder in the SCC or on your computer. Each one has a different set of privacy settings, contributors, history, etc.

You can create a new repository by following [this tutorial](https://docs.github.com/en/get-started/start-your-journey/hello-world#step-1-create-a-repository).

[Jump to table of contents](#table-of-contents)

## Git overview
Like I mentioned above, Git can be used to manage changes to your code. GitHub is actually a Git server, so you can access Git through not just GitHub but also other Git servers; GitHub just happens to be one of the most popular ways to access Git.

To start using Git, you need to download it. Follow the [instructions here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

If you're using Git on the SCC, Git is already downloaded. Follow the [instructions here](https://www.bu.edu/tech/support/research/system-usage/connect-scc/access-and-security/using-scc-with-github-2fa/) to set up Git for your SCC account.

### Git commands

Git uses commands for navigation. Much like navigating the SCC via the terminal, you can navigate Git using the terminal. An example line of code is below:

`git commit -m "This is a commmit message"`

This is comparable to running a script on the SCC using the terminal.

`python helloworld.py`

The first word (`git` or `python`) tells the system what program to use (`Git` or `Python`). Everything after the first word is a program-specific command.

There are lots of Git commands, but here are the ones that you will work the most with:
- clone
- pull
- add
- commit
- push

[Jump to table of contents](#table-of-contents)

## Interactive tutorial - forking

Below is an interactive tutorial that will show you how to use Git and GitHub via forking a repository.

### 0. Fork a repository
Depeding on the project, you may be working on a repo that someone else made, but you don't have write permissions for the original repo. This can be the case in open-source projects or projects where the original owner does not want other people making changes without their permission.

In these situations, the first thing you need to do is fork their repo. Forking a repo allows you to create your own copy of the original repo, make changes, and then send a request to the original owner to look over these changes.

Let's practice this! Fork this repo by doing the following:

1. Go to https://github.com/ehk-kim/GitHub_training
2. Click `Fork` on the top right
![fork screenshot](./readme_images/image_fork.png)
3. Fill out the details and click `Create fork`

Congrats! Now you have a working copy of the repository.

### 1. Clone a repository
Now that you have a working copy of the repo under your account, you need to clone it. This allows you to work on the code on your desktop/SCC instead of just uploading files through GitHub.

1. Go to your forked repo
2. Click `<> Code`. This should bring up the following menu.
![clone screenshot](./readme_images/image_clone.png)

If you're working on the SCC, click the `SSH` tab and copy the link. If you're working on your local desktop, click the `HTTPS` tab and copy the link.

3. Go to your terminal, navigate to the directory you want to copy the repo into, and type in `git clone <insert link here>`.

I typically clone repos into my Desktop directory, but this is personal preference.
```bash
cd Desktop
git clone https://github.com/ehk-kim/GitHub_training.git
```

Now you should have a folder in the directory you specified called `GitHub_training`! You'll notice that you can navigate this folder like you would any other folder; you can add files, edit files, delete files, etc.

### 2. Sync your fork with the upstream repository
You now have a working copy of the repository, but you won't be able to update your local copy with changes that are made to the original repo. Now, you want to sync your local repo with the "upstream repo" (AKA the original).

1. Go to the original repo.
2. Click `<> Code` and copy either the SSH or HTTPS link, depending on how you originally cloned it.
3. In your terminal, change the directory to your local copy of the forked and cloned repo.
4. Type `git remote add upstream <clone link>`
5. To verify that it worked, you can type `git remote -v` and check that there are two URLs for your fork labeled `origin` and two URLs for the upstrea repo labeled `upstream`.
```bash
cd Desktop/GitHub_training
git remote add upstream https://github.com/ehk-kim/GitHub_training.git
```

You will now be able to update your fork with any changes that are made to the upstream repo.

### 3. Work on code
For this tutorial, your "code" will consist of the following:
- Your own folder
- A text file in your folder

[Here's](https://github.com/ehk-kim/GitHub_training/blob/main/example_emily) an example.

### 4. Upload your changes to GitHub
Now that you've finished making your changes to the code or repo, you'll want to upload everything to GitHub. 

1. Navigate to the repo and type `git add <file>` in the terminal

This "stages" your files. Basically, you're telling Git "These are the changes and files I want to upload and document". This command works well if you have one or a few files that you changed. Alternatively, you can do `git add .` to stage all changes in the current directory and its subdirectories.

2. Type `git commit -m "<your message here>"`

This will save your changes while adding a description. Commit messages should be clear and direct. Some examples are below.

**Good**
- `fix: set timezone to EST`
- `doc: correct spelling of GitHub`

**Bad**
- `timezone`: not descriptive enough
- `corrected the spelling of GitHub. Original was "gitthub", new is "GitHub".`: too long, too specific

Commits may seem trivial but they are super important for tracking changes in a clear and concise manner. See [this link](https://www.conventionalcommits.org/en/v1.0.0/) for some good commit message practices.

A good rule of thumb is to commit often, with each commit consisting of a single logical change. For example, don't try to fix a major bug, restructure the repo, and add a new function all in one commit. This makes the review process incredibly difficult! Instead, break up this work into three commits: (1) fix a major bug, (2) restructure the repo, and (3) add a new function.

3. Type `git push`

This will sync your changes on your local computer to GitHub! To check that it worked, go to GitHub, find your forked repo, and see when the latest commit was.

```bash
cd Desktop/GitHub_training
git add myfile.txt
git commit -m "feat: upload tutorial files"
git push
```

### 5. Open a pull request
You've made your changes and uploaded them all to GitHub. Now what?

Well, you *have* made changes and definitely did upload them to GitHub, but you've only updated your forked repo. The original has not been edited, and that's where you want to send your changes! This is where pull requests come in. A pull request (PR) signals to the original repo owner(s) that you have made a change and you want the original repo to be updated with these changes. To do this, you have to:

1. Navigate to your forked repo on GitHub
2. Click `Contribute`

![contribute screenshot](./readme_images/image_open_pr.png)

You'll notice that your forked repo will say "This branch is 1 commit ahead of \<upstream_repo_name\>" and you have the option to open a `Pull request`. Click the button.

Fill out the details with any information you think is necessary. The description is where you can expand on your changes, especially if you have multiple commits ready to be merged.

3. Wait for the owner(s) to respond to the pull request

This is where the collaboration comes in! The original owner(s) can review your changes, comment on them, request changes, and eventually accept/deny your modifications. The best thing about this is that everything is tracked and is reversible, meaning that you could go back to a PR from five years ago and see exactly what happened to it. This is infinitely preferred to making a change on the SCC to code without any documentation regarding what you changed.

### 6. Sync your fork
The original owners have accepted your changes. Congrats! However, you're still not done with the project and want to continue working on it. To do so, you can sync your fork with the upstream repo and "copy" all updated code/files.

1. Navigate to your forked repo on GitHub
2. Click  `Sync fork`

![sync fork screenshot](./readme_images/image_sync_fork.png)

3. Follow the prompts

Nice! Now everything is updated on GitHub. But wait: the folder on your local computer isn't updated with any changes. This is because you haven't pulled down any of the changes from online to your personal copy.

4. On the terminal, navigate to your local copy and type `git pull`

```bash
cd /Desktop/GitHub_training
git pull
```
This will update your local copy with all changes. Now you can restart the process of making changes, creating PRs, and syncing your fork.

[Jump to table of contents](#table-of-contents)

## Interactive tutorial - branching

Below is an interactive tutorial that will show you how to use Git and GitHub via branching on a repository.

### 0. Create a branch in a repository
Forking a repository is for repos where you do not have write access. What if you do have write access to a repo? In this case, forking is not the best option; branching is.

When you click on a repo on GitHub, you will be taken to the `main` branch. This branch has all of the "official" code. However, when you're developing code with collaborators, the last thing you want to do is publish everything to the `main` branch because you don't want unfinished/untested work to be there. Branches can help with this.

Using your forked repository (of which you're the owner!), create a branch.

1. Navigate to your repo on GitHub and click `Branch`.

![branch creation screenshot](./readme_images/image_branch_creation.png)

Here, you will see all current and previous branches.

2. Click `New branch` and fill out the details
3. Navigate to your git repo on the terminal
4. Pull your changes to your local machine via `git pull`
5. Type `git checkout <branch name here>`

The `checkout` command will switch you to the branch specified on your local machine.

```bash
cd /Desktop/GitHub_training
git pull
git checkout tutorial_test_branch
```

Alternatively, you can do all of this through the terminal.

1. Navigate to your git repo on the terminal
2. Type `git checkout -b <branch name here>`

This will create and switch you to the branch specified on your local machine in one line.

```bash
cd /Desktop/GitHub_training
git checkout -b tutorial_test_branch
```
### 1. Work on code
Add whatever folders and files you want.

### 2. Upload your changes to GitHub
Follow the [same steps as before](#4-upload-your-changes-to-github) to upload your changes to GitHub

```bash
git add .
git commit -m "commit message here"
git push
```

*Tip: If you've already notified Git of a file you're working on, use the flag `-a` when committing to automatically stage files that have been modified or deleted and skip the `git add` step entirely*

```bash
git commit -a -m "commit message here"
git push
```
### 3. Merge your branch
Now that you've finished development of whatever you were working on, it's time to merge your work on your branch with the `main` branch. You can do this via the GitHub website by following [opening a PR](#5-open-a-pull-request) with your branch or you can do it via the terminal.

1. Swap to the branch you want to merge the changes to using `git checkout`
2. Merge the branch you were working on

```bash
cd /Desktop/GitHub_training
git checkout main
git merge tutorial_test_branch
# optional: use git merge --squash tutorial_test_branch to combine all commits into one for the main branch
git push origin main
```

### 4. Resolve your branch
You no longer need your branch, so now it's time to delete it. You can delete it on GitHub by going to `Branches` and clicking the trash can icon.

![delete branch screenshot](./readme_images/image_delete_branch.png)

You can also do this in the terminal.

```bash
git branch -d tutorial_test_branch
```

[Jump to table of contents](#table-of-contents)

## Useful Git commands

There are a ton of different Git commands and flags. I've listed a few that I use often, as well as a few that are generally good to know. Do not treat this as a comprehensive list, but rather an idea of where to start. For more information, see the [Git documentation](https://git-scm.com/docs).

**Getting changes from online**
- `fetch`: Only downloads changes into the current branch, does not actively change your working files.
- `merge`: Integrates downloaded changes into the current branch.
- `pull`: Downloads *and* integrates all changes into the current branch. Is a combination of `git fetch` and `git merge`.

**Uploading changes**
- `add`: Stages your work.
- `restore`: Discard uncommitted changes, unstages files, or even restores files from a commit/branch. Has multiple uses, see documentation for more info.
- `commit`: Records all staged changes. Acts as a "snapshot" of your work at a specific point in time.
- `diff`: See staged/unstaged changes.
- `push`: Upload your changes.

**Branches**
- `branch`: Create/delete/list branches
- `status`: See what's staged
- `checkout`: Create and/or switch branches
- `stash`: Save uncommitted changes to work with later

**Other**
- `help`: Help for Git

[Jump to table of contents](#table-of-contents)