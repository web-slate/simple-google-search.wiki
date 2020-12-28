# Git: Squash commits

Follow the below steps to squash commits in a GitHub pull request:

```sh
git remote add upstream https://github.com/web-slate/simple-google-search.git
git fetch upstream main
git checkout <your-branch-name> 
git rebase -i upstream/main
==
- Choose squash for all of your commits, except the first one 
- Edit the commit message to make sense, and describe all your changes >
==
git push origin <your-branch-name>  -f
```
***
