# What is Git?

Git is an open source distributed version control system. As seen on figure below, there is a remote repository and there are local workspaces of developers. Git allows the original version of the code to be kept on a remote, central repository. Developers can "clone" this code, with its history, and work in isolation. When their work is ready they can merge it to the remote repository and open it to the use of everyone.

A very important feature of Git is the way it allows developers to see repository's history. One can see all the changes made in detail and reach the code at a certain point in history. Its efficiency comes from its approach to data. It does not store all the code, every file, at every point. A snapshot is created instead and a reference to that snapshot is stored. An unchanged file is not stored again and again, only a link to that is preserved. 

> For complete list of commands, always check first: https://git-scm.com/docs/git#_git_commands


![Remote and Local Repositories](https://greenido.files.wordpress.com/2013/07/git-local-remote.png?w=696&h=570)

*(Source: https://greenido.wordpress.com/2014/08/03/git-101-part-2-a-bit-more-advance-commands)*


# Creating A Git Repository

By following the steps, you can create a git repository.

**1.** Inside the folder containing the code execute: `git init`

**2.** Stage your changes (this adds everything in the directory, specific files can be staged by replacing "all" with the file name: `git add --all` 

**3.** Commit changes to the local repository. Here a meaningful commit message should be entered: `git commit -m "first commit"` It is beneficial to make constant commits to the local repository.

**4.** Push all changes on local repository to central/remote repository: `git push`


You can also clone an existing repository to your workspace by `git clone <repository-url>`. Following steps are from 2-4 for the rest of the changes. 

You may use `git pull` to get the latest version of a repository to your workspace. `git fetch` will synchronize local repository with remote repository.



# Branching

The default branch in git is "main" (then "master"). Developers may create feature branched for specific developments. Branching means creating a pointer to the commit the branch is created from (if not specified, the last commit of the original branch).

The basic commands are: 

**Create a branch:** `git branch <branch-name>`

**Switch to the branch:** `git checkout <branch-name>`

**Create and checkout a branch:** `git checkout –b <branch-name>`

**Delete a branch:** `git branch -d <branch-name>`