# Overview

This page gives some hints for installing the following tools:


* [cflow and dot](#cflow_and_dot): Get overview over C-Code by caller diagrams 
* [Meld](#meld): A graphical difftool that combines nicely with git.

# <a name="cflow_and_dot"></a> cflow and dot
*Section updated on: 22.06.2024*

## Benefits:
* Get visual overview of connection between function: Generate and see calling diagrams

## SETUP on 42 Vienna machines:
1. Install **capt** package manager (somethinglike apt but only for installations of the current user)

    ```
    wget https://raw.githubusercontent.com/PanoramixDeDruide/Codam_apt/main/INSTALL.sh && chmod +x INSTALL.sh && ./INSTALL.sh
    ```
2. Install **cflow** and **graphviz** (containing dot program)

    ```
    capt install cflow
    capt install graphviz
    dot -c
    ```
When compiling a C-Project with makefiles it is convenient to do also another step:

3. Create a **make diagram** rule
    * Add (if not yet there) a Makefile Variable `SRCS` to your `Makefile` and store in there all project files that contain C-Code.
    * Then add all or some of the following sample Makefile rules:

      ```
      diagram_text:					
      	cflow -i x --omit-arguments -f dot $(SRCS)

      diagram_text2:					
      	cflow --omit-arguments -f dot $(SRCS)
						
      diagram:
      	cflow --main=main --depth=2 --omit-arguments -f dot $(SRCS) | dot -Txlib
      ```
    * Make these rules `.PHONY`
    * run one of the rules, e.g. `make diagram`
      * **Modify** `--main=main` and `--depth=2` to your needs, cf. [Options for cflow][cflow_options].

[cflow_options]: https://www.gnu.org/software/cflow/manual/html_node/Options.html#Options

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
  * Please note that the **42 Package Manager does installations only on the Computer that you are currently using**;
    when switching to another computer you might therefore need to install meld there as well!
2. Connect meld with git:
  * *Download* the provided [configuration file][gitconfig_file] for git
  * *Move the file* to your **home directory**
  * *Rename* it to  -->  `.gitconfig`  <--  (note the dot!) ***unless the filename is already used!***
  * If you wish: *Open* the file and decomment and **adopt user name and Emailaddress** - they will be used by git when you commit something

[gitconfig_file]: https://github.com/rciak/42_shared_notes/blob/main/meld/ADOPT_and_RENAME_ME_gitconfig