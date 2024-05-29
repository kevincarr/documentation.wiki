# Git Workflow

## Create new branch

1. Run `git pull`
2. Run `git checkout -b feature/NameOfBranch`

## Commit changes to your branch

1. Run `git add -A`
2. Run `git commit -m"COMMENT FOR COMMIT"`

## Submit a merge request

1. Run `git checkout develop`
2. Run `git pull`
3. Run `git checkout feature/NameOfBranch`
4. Run `git merge develop`
5. Fix any conflicts  
&nbsp;&nbsp;a. Run `git add -A`  
&nbsp;&nbsp;b. Run `git commit -m"COMMENT FOR COMMIT"`  
&nbsp;&nbsp;c. Close out long message:  
&nbsp;&nbsp;&nbsp;&nbsp;`Esc` key  
&nbsp;&nbsp;&nbsp;&nbsp;Run `:wq`  
6. Run `git push`
	or: Run `git push --set-upstream origin feature/NameOfBranch`
7. Go to GitHub
8. Select your new branch
9. Click `Compare pull request` button.
10. Fill out next page and click `Send pull request`
11. Click `Create pull request` button.
12. Fix any issues and push up any changes and repeat until branch is good
13. Run `git checkout develop`
14. Run `git pull`

## Merge in GitHub

1. Click `Merge pull request`
2. Click `Confirm merge`
3. Click `Delete branch`
4. Run `git checkout develop`
5. Run `git pull`

## Rebase
Do this after the hotfix is merged into the main:
1. Run `git checkout develop`
2. Run `git rebase main`

# Useful Code

Run `git branch`  
Run `git status`  