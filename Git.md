# Git Commands in Workflows

## Preparational step at 42 Vienna Computers:

Install the program `meld` via the 42 Package Manager and link it to git via the following steps:





```
flatpak run --file-forwarding org.gnome.meld mini_05_13_24_01 mini_05_18_24_01\n
```


git status
git ls-files
git difftool
git difftool --staged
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