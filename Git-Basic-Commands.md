# Managing Branches

## Comparing Branches

>> git diff <branch name1> <branch name2>

_e.g) git diff master remotes/origin/master_

## Deleting Branches

### Deleting Local Branch

>> git branch -d <branch_name>

The -d option stands for --delete, this would delete the local branch, only if you have already pushed and merged it with your remote branches.

>> git branch -D <branch_name>

The -D option stands for --delete --force, this deletes the branch regardless of its push and merge status, **_so pay caution_**.

### Deleting remote GIT branch

>> git push <remote_name> --delete <branch_name>

or

>> git push <remote_name> :<branch_name>

_**Note: The above option can also be used to delete a tag.**_

### Command to Delete the remote branches from Local that are deleted from the Remote Repository

Below command to view the list of Branches that will get deleted from local remote branch.

>> git remote prune origin --dry-run

Below command to delete the Branches from local remote branch that are deleted from the Remote Repository.

>> git remote prune origin

More details in the URL:
[Click here](https://www.zyxware.com/articles/3541/solved-git-branches-deleted-from-remote-still-appearing-in-local-repositories)

