# Git
## Global configurations
### Set nano as core editor
```bash
git config --global core.editor nano
```
## Commit
### Change commit-message
1. rebase the commit:
```bash
git rebase -i HEAD~2 #change HEAD position for your needs
```
2. Choose commit and change `pick` to `rename`, then save and follow instructions
```bash
pick <commit_hash> Your commit message # before
rename <commit_hash> Your commit message # after
```
