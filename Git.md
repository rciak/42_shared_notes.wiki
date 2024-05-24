#### Preparational step at 42 Vienna Computers:

Install the program `meld` and link it to git as described [here][install_meld].

[install_meld]: https://github.com/rciak/42_shared_notes/wiki/Avoid-getting-upset-by-some-set-ups#meld


# Git Commands in Workflows

*Remark:* Many of the following commands can be **followed by a list of files** making them more selective ...

### Adding changes more securely and commiting more organized

#### See the changes made after the last `git add`
* `git status`
* `git difftool`

#### Preparing more organized or even atomic commits: Add only selected changes
* `git add -p`

#### More secure commiting: See all the changes that have been added so far:
* `git difftool --staged`
* `git commit`


### Branches: listing, creating, switching and merging

git branch
git branch new_branch
git checkout new_branch
: 
git checkout main     (or other branch in which we want to merge)
git merge new_branch

## Using git as time machine to return to state of an old commit
git log --graph --decorate=short --all --oneline --color | less -R -X
git checkout <commit ID>
git checkout main




git difftool 6af5a52fcf7b82e19aa31045729c839b7179fef5 01d80e8a6810aa875d2b73c5afc48e5015a2615a

git log --graph --decorate=short --all --oneline --color | less -R -X | head -17







# Some other useful git commands

* `git ls-files`
* `git revert`  and `git revert --abort`
