Notes on how to sync up with upstream.

## one time setup

```
git remote -v
git remote add upstream https://github.com/lua/lua.git
```

## sync

```
git fetch upstream
git checkout lua53
git rebase upstream/v5.3
git push -f origin lua53
git checkout lua54
git rebase upstream/master
git push -f origin lua54
```