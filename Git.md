# What is Git?

Git is an open source distributed version control system. As seen on figure below (from: https://greenido.wordpress.com/2014/08/03/git-101-part-2-a-bit-more-advance-commands/), there is a remote repository and there are local workspaces of developers. Git allows the original version of the code to be kept on a remote, central repository. Developers can "clone" this code, with its history, and work in isolation. When their work is ready they can merge it to the remote repository and open it to the use of everyone.

A very important feature of Git is the way it allows developers to see repository's history. One can see all the changes made in detail and reach the code at a certain point in history. Its efficiency comes from its approach to data. It does not store all the code, every files, at every point. A snapshot is created instead and a reference to that snapshot is stored. An unchanged file is not stored again and again, only a link to that is preserved. 

![Remote and Local Repositories](https://greenido.files.wordpress.com/2013/07/git-local-remote.png?w=696&h=570)


# Basic Commands

