###  Delete a git branch remotely.

As of Git v1.7.0, you can delete a remote branch using

```bash
$ git push origin --delete <branchName>
```

Reference: http://stackoverflow.com/questions/2003505/how-to-delete-a-git-branch-both-locally-and-remotely

### Rename a local branch
```bash
$ git branch -m <oldname> <newname>
```

### Remote ssh repository
```
ssh://user@host:1234/srv/git/example
```

### Get git root
```bash
$ git rev-parse --show-toplevel
```

### Only show modified files
```bash
$ git ls-files -m
```

Reference: http://stackoverflow.com/questions/10018533/is-it-possible-to-git-status-only-modified-files