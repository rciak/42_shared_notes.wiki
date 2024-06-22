# Overview

This page gives some hints for installing the following tools:


* [cflow and dot](#cflow_and_dot): Get more overview over C-Code by caller diagrams 
* [Meld](#meld): A graphical difftool that combines nicely with git.

# <a name="cflow_and_dot"></a> cflow and dot
*Section updated on: 22.06.2024*

## SETUP on 42 Vienna machines:
1. Install **capt** package manager (somethinglike apt but only for installations of the current user)
```
wget https://raw.githubusercontent.com/PanoramixDeDruide/Codam_apt/main/INSTALL.sh && chmod +x INSTALL.sh && ./INSTALL.sh
```
2. Install cflow and graphbiz (containing dot program)
```
capt install cflow
capt install graphviz
dot -c
```


# <a name="meld"></a> Meld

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