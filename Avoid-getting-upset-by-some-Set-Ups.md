# Overview

This page gives some help in installation of the following usefull tools:

* [Meld](#Meld): A graphical difftool that combines nice with git.
* [cflow and dot](#cflow and dot)

# <\a name > cflow and dot

# Meld

## Benefits:
* Shows differences between folders and files
* Can be used as plugin for git:  
  `git difftool` and `git mergetool` are more easy to use:  
  meld provides a nice graphical user interface for e.g.
  * showing differences since the last commit,
  * resolving merge conflicts.

## SETUP on 42 Vienna machines:

1. Install meld:
  * Go with the mouse to the right bottom corner and click on the *Icon with 9 dots*
  * In listed apps: Find the *42 Package Manager* and start it
  * Go the line  where "*meld*" is written and click there on "Install".
2. Connect meld with git:
  * *Download* the provided [configuration file][gitconfig_file] for git
  * *Move the file* to your **home directory**
  * *Rename* it to  -->  `.gitconfig`  <--  (note the dot!) ***unless the filename is already used!***
  * *Open* the file and **adopt user name and Emailaddress** - they will be used by git when you commit something

[gitconfig_file]: https://github.com/rciak/42_shared_notes/blob/main/meld/ADOPT_and_RENAME_ME_gitconfig