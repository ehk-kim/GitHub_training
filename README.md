# GitHub training

## Table of contents
1. [Intro to GitHub](#introduction)
2. [GitHub overview](#github-overview)
3. [Git overview](#git-overview)
4. [Tutorial](#interactive-tutorial)

## Introduction

GitHub is a very powerful tool that can be used to not only store share code after publication, but also to track and manage changes and even collaboratively code with others. Think of it as a lab notebook for coding projects - you can track every little change that happens to your "experiment", AKA your code.

GitHub is generally managed through Git, which is a "version-control system". Basically, it tracks who makes what changes and provides a way to manage all of these changes no matter who makes them or what is changed.

GitHub provides a great overview of GitHub/Git in [their documentation](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git). I highly recommend looking over these, as they provide a great deal of information and tutorials.

Here, I'm going to provide a brief and interactive overview of GitHub and Git so that you can start documenting your code with this tool.

## GitHub overview

Let's go through some basics! Go to `github.com/your-user-here` to see your profile.

You'll see the following tabs: `Overview`, `Repositories`, `Projects`, `Packages`, and `Stars`. For this training, we will only focus on `Overview` and `Repositories`.

### Overview
This is where you can see your GitHub profile. It has some basic information about you on the left panel. You can also see your GitHub contributions in the grid. The more green it is, the more you've been working on GitHub. You can see detailed activity in the `Contribution activity` section below.

### Repositories
GitHub repositories (repos) are like project folders. Think of the project folders you create on the SCC; this is the same thing. You can navigate within each repo just like you would a folder in the SCC or on your computer. Each one has a different set of privacy settings, contributors, history, etc.

You can create a new repository by following [this tutorial](https://docs.github.com/en/get-started/start-your-journey/hello-world#step-1-create-a-repository).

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

## Interactive tutorial

Below is an interactive tutorial that will show you how to use Git and GitHub.

### 0a. Fork a repository
Depeding on the project, you may be working on a repo that someone else made, but you don't have write permissions for the original repo. This can be the case in open-source projects or projects where the original owner does not want other people making changes without their permission.

In these situations, the first thing you need to do is fork their repo. Forking a repo allows you to create your own copy of the original repo, make changes, and then send a request to the original owner to look over these changes.

Let's practice this! Fork this repo by doing the following:




### Clone a repository
The first thing you want to do is clone a repository.