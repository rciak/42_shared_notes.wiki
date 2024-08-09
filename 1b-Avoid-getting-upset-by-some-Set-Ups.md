# Overview

This page gives some hints for installing the following tools:

* [cflow and dot](#cflow_and_dot): Get overview over C-Code by caller diagrams.
  * [pycflow2dot](#pyclow2dot): Good addition to [cflow and dot](#cflow_and_dot).
* [Meld](#meld): A graphical difftool that combines nicely with git.

# <a name="cflow_and_dot"></a> cflow and dot
*Section updated on: 08.08.2024*  

## Benefits
* Get visual overview of connection between function: Generate and see calling diagrams

## SETUP on 42 Vienna machines

### Preliminary remark

Consider additionally installing [pycflow2dot](#pycflow2dot), if you like cflow and dot and want to put the "icing on the cake".

### Installation steps

1. Install **capt** package manager (something like apt but only for installations of the current user)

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


# <a name="pycflow2dot"></a> pycflow2dot
*Section created on: 08.08.2024*

## Benefits

* Adds nicely on top of [cflow and dot](#cflow_and_dot) for improved diagram generation:
  * Better looking diagrams,
  * Commands line interface seems to be quite convenient.

## SETUP on 42 Vienna machines

### Preliminary remarks
* *Python* is currently installed as *Version 3.10.12*.
* For more *details* and a *use example*
  see the David Zabalas ("davidzr") [fork of pycflow2dot][most_recent_pycflow2dot].  
  (Note that the [original repository][ori_pycflow2dot] by "valbendan" has been set as archieved
  in on Mar 18, 2020, making it read only. Also note that the fork of the later maintainer Ioannis Filippidis ("johnyf")
  seems to be no longer be publicly available, while he still showed some activity in some of the other [forks][forks_pycflow2_dot].)

[most_recent_pycflow2dot]: https://github.com/davidzr/pycflow2dot
[ori_pycflow2dot]: https://github.com/valbendan/pycflow2dotis
[forks_pycflow2_dot]: https://github.com/valbendan/pycflow2dot/network/members

### Installation steps

1. Install first [cflow and dot](#cflow_and_dot)  
2. Install **pycflow2dot** via pip

   ```
   pip install pycflow2dot
   ```

# <a name="meld"></a> Meld

## Benefits
* Shows differences between folders and files
* Can be used as plugin for git:  
  `git difftool` and `git mergetool` are more easy to use:  
  meld provides a nice graphical user interface for e.g.
  * showing differences since the last commit,
  * resolving merge conflicts.

## SETUP on 42 Vienna machines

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