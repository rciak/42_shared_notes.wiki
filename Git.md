#### Preparational step at 42 Vienna Computers:

Install the program `meld` and link it to git as described [here][install_meld].

[install_meld]: https://github.com/rciak/42_shared_notes/wiki/Avoid-getting-upset-by-some-set-ups#meld


# Git Commands in Workflows

*Remark:* Many of the following commands can be **followed by a list of files** making them more selective ...

### Adding changes more securely and commiting more organized

#### See the changes made after the last `git add`
* `git status`
* `git difftool`

#### Add only selected changes
* `git add -p`

#### Before commiting: See all the changes that have been added so far:
* `git difftool --staged`




```
flatpak run --file-forwarding org.gnome.meld mini_05_13_24_01 mini_05_18_24_01\n
```


git difftool

git difftool 6af5a52fcf7b82e19aa31045729c839b7179fef5 01d80e8a6810aa875d2b73c5afc48e5015a2615a

git log --graph --decorate=short --all --oneline --color | less -R -X | head -17
git branch

git checkout e6561b5
git checkout main


git checkout main
git merge new_main_because_we_messed_something_up_in_the_original_timeline


git revert 6af5a52fcf7b82e19aa31045729c839b7179fef5
git revert --abort

git revert 01d80e8a6810aa875d2b73c5afc48e5015a2615a



git add -p

git difftool
git add -p

git difftool
git add -p

git difftool
git add -p

git difftool --staged
git commit


# Some other useful git commands

* `git status`
* `git ls-files`


| Git Command             | Short Description                                                                          | 
|:------------------------|:-------------------------------------------------------------------------------------------|
| `git status`            | Show usefull information                                                        |
| [strerror](#strerror)   | `MANU` returns a pointer to a string that describes the error code passed in the argument  |
| resize -s $LINES 120    | `TRYD` Changes the size of the (emulated) Terminal Window: Afterwards width: 120 colums    |
