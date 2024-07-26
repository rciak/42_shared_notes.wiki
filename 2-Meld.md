# FEATURES:
* Shows differences between folders and files
* Can be combined with git
      a) Show differences done since the last commit
      b) Helps in resolving merge conflicts

# SETUP:

Meld, can be installed via the *42 Package Manager*, cf. the [installation guide][42_sn_install_meld].  
    
# EXAMPLE OF USAGE - local use (independent of git) :

* Start from console:
        ``` flatpak run --file-forwarding org.gnome.meld ```
* Show diffs between two files: 
        ```flatpak run --file-forwarding org.gnome.meld Makefile ../05_Push_swap/Makefile```
* Show diffs between two folders:
       ```flatpak run --file-forwarding org.gnome.meld 07_fractol tmp_for_diff_07_fractol```

# EXAMPLE OF USAGE - in connection with git :

* Ensure local changes are really like intended before a   git add / git commit  command
  * *Variant A* (recommended): Please ask me which changed files I would like to see
       ```git difftool --prompt```
  * *Variant B*: Show me differerences in all  files that have changes
       ```git difftool```
* Show the differences between two different commits (obtain first with git log the two git commit id or their short version)
      ```git log --oneline --graph --all```
      ```git difftool --prompt 1d86e2f 207a5ef```
* Use meld as mergetool (when a conflict has occured)
      ```git mergetool```



To start the Difftool **Meld** for local (non git use) purposes: 

* Make sure it is installed on the current computer that you are using, cf. the [installation guide][42_sn_install_meld].
* Then run
```
flatpak run --file-forwarding org.gnome.meld 
```


[42_sn_install_meld]: https://github.com/rciak/42_shared_notes/wiki/1b-Avoid-getting-upset-by-some-Set-Ups#setup-on-42-vienna-machines-1